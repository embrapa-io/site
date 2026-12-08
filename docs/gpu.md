---
layout: page
title: GPU Servers
subtitle: Usando os modelos de IA dos servidores de inferência da Embrapa nas aplicações
---

Um **GPU Server** é um servidor de inferência mantido pela Embrapa que serve um modelo de linguagem (LLM) e vários modelos de _embedding_ às aplicações da plataforma. Ele é acessível pela rede interna a partir de determinados [_clusters_]({{ site.baseurl }}/resources/clusters), e nenhum dado enviado a ele sai da infraestrutura da Empresa.

> **Catálogo:** a lista dos GPU Servers disponíveis, com o modelo servido, a arquitetura, os modelos de _embedding_ e os _clusters_ que alcançam cada um, está em [Recursos → GPU Servers]({{ site.baseurl }}/resources/gpus) ([www.embrapa.io/resources/gpus](https://www.embrapa.io/resources/gpus/)). Consulte-o antes de configurar a aplicação: é ele que diz qual servidor está ao alcance do _cluster_ da sua _build_.

Esta página explica como consumir os modelos: os endereços, o **modelo virtual `latest`**, o controle do raciocínio (_thinking_) e a configuração no [n8n](https://n8n.io) e em código.

## Para que servem {#usage}

Os GPU Servers são um recurso **compartilhado e limitado**: poucas placas atendem todas as equipes. Por isso, cada servidor roda **um único modelo**, escolhido para tirar o melhor do _hardware_ dentro de alguns critérios: bom desempenho em português, visão, _tool calling_ e janela de contexto grande.

Use-os para **desenvolvimento, testes, provas de conceito, protótipos e, eventualmente, MVPs**. Não há garantia de disponibilidade nem de desempenho sob carga, e o servidor fica alguns minutos fora do ar sempre que o modelo é trocado ou atualizado.

> **Atenção!** Para aplicações em **produção**, use APIs comerciais pelo GCP da Embrapa. Com uma conta no GCP e algum orçamento, é fácil gerar uma chave de API para os modelos do Gemini pelo [Google AI Studio](https://aistudio.google.com) ou acessar qualquer grande modelo comercial ou aberto pelo [Vertex AI](https://cloud.google.com/vertex-ai) (a família Qwen, por exemplo, está lá).

## Endereços {#endpoints}

Cada servidor responde num **endereço único** (`http://<servidor>`, na porta 80), sem chave de API. O endereço completo de cada um é exibido na [_dashboard_](https://dashboard.embrapa.io) ao [configurar a _build_]({{ site.baseurl }}/docs/build#cluster) num _cluster_ que enxerga o servidor; o [catálogo]({{ site.baseurl }}/resources/gpus) mostra quais servidores cada _cluster_ alcança. Nos exemplos abaixo, troque `<servidor>` por esse endereço.

| Rota | Para quê | Formato |
| --- | --- | --- |
| `/v1/models` | Lista os modelos de inferência | OpenAI |
| `/v1/chat/completions` | Chat, visão e _tool calling_ | OpenAI |
| `/v1/responses` | Responses API (usada pelo nó do n8n) | OpenAI |
| `/v1/embeddings` | _Embeddings_ | OpenAI |
| `/api/embed` | _Embeddings_ | Ollama |
| `/api/tags` | Lista os modelos de _embedding_ | Ollama |

Qualquer cliente compatível com a API da OpenAI funciona: basta trocar a URL base para `http://<servidor>/v1`. Os clientes que exigem uma chave de API aceitam qualquer valor, porque o servidor não a confere.

> **Atenção!** Os GPU Servers não são acessíveis pela Internet: só respondem a requisições originadas nos _clusters_ indicados no catálogo. Uma aplicação em outro _cluster_ não os alcança.

## O modelo virtual `latest` {#latest}

Quando o modelo de um servidor é trocado (por exemplo, quando saiu o Qwen3.8 27B e entrou o Qwen4 35B A3B), o nome antigo deixa de existir na API. Vários clientes, como o n8n, guardam o nome do modelo escolhido no nó ou na configuração, e a troca quebrava tudo o que estava em uso.

Para evitar isso, os servidores listam em `/v1/models` um **modelo virtual chamado `latest`**, ao lado do nome real:

```json
{
  "object": "list",
  "data": [
    { "id": "latest", "object": "model", "root": "qwen4-35b-a3b" },
    { "id": "qwen4-35b-a3b", "object": "model", "root": "qwen4-35b-a3b" }
  ]
}
```

O `latest` é só um apelido: a chamada vai sempre ao modelo que estiver rodando no servidor naquele momento. O campo `root` diz qual é.

Confira em `/v1/models` se o servidor que você usa já lista o `latest`.

### Qual nome escolher {#latest-choice}

| Escolha | O que acontece quando o modelo do servidor é trocado | Indicado para |
| --- | --- | --- |
| `latest` | A aplicação continua funcionando, agora com o modelo novo, sem nenhuma alteração | Assistentes, _chatbots_ e automações em geral |
| Nome real (ex.: `qwen4-35b-a3b`) | A chamada falha com erro, em vez de ser atendida por outro modelo | Avaliações, comparações de resultados ao longo do tempo, pesquisas que precisam ser reproduzidas, _prompts_ calibrados |

Modelos diferentes podem responder de forma diferente, com outro formato de saída, outro comportamento no _tool calling_ e outros parâmetros ideais. O `latest` prioriza a **continuidade**; o nome real, a **previsibilidade**. Se um _pipeline_ já calibrado não pode correr o risco de mudar de comportamento sem aviso, use o nome real.

Um nome que o servidor não serve recebe **404**, no formato de erro da OpenAI:

```json
{
  "error": {
    "message": "The model `qwen3.8-27b` does not exist on this server. Available: latest, qwen4-35b-a3b.",
    "type": "invalid_request_error",
    "param": "model",
    "code": "model_not_found"
  }
}
```

### A resposta traz o nome real {#latest-response}

Mesmo com `latest` no pedido, o campo `model` da resposta traz o **nome real** do modelo que respondeu. No n8n, por exemplo, o _log_ do nó mostra «Answered by qwen4-35b-a3b». Assim os registros da aplicação dizem qual modelo gerou cada resposta, e a troca de modelo fica visível neles.

![Log do n8n: pedido com latest, resposta «Answered by qwen4-35b-a3b»]({{ site.baseurl }}/assets/img/gpu/04-answered.png)

### _Embeddings_ não têm `latest` {#latest-embeddings}

Os modelos de _embedding_ são chamados **sempre pelo nome real** (`bge-m3`, `nomic-embed-text` etc.). Vetores gerados por modelos diferentes não são comparáveis entre si: trocar o modelo de _embedding_ exige reindexar toda a base. Por isso esses modelos não têm apelido e não são trocados sem aviso.

## Raciocínio (_thinking_) {#thinking}

O modelo atual raciocina antes de responder: gera um texto de raciocínio (o campo `reasoning_content` no chat, ou um item do tipo `reasoning` na Responses API) e só depois a resposta. Isso melhora tarefas complexas, mas custa tempo. Em classificações, extrações e respostas curtas, desligar o raciocínio deixa as chamadas muito mais rápidas.

O controle vai **no corpo JSON da requisição**, no campo `chat_template_kwargs`:

```json
{ "chat_template_kwargs": { "enable_thinking": false } }
```

Ele funciona tanto em `/v1/chat/completions` quanto em `/v1/responses`. Na Responses API, `"reasoning": { "effort": "none" }` tem o mesmo efeito.

> **Atenção!** Os valores `low` e `minimal` do `reasoning_effort` **não** reduzem o raciocínio deste modelo: só `none` (ou o `chat_template_kwargs` acima) o desliga. O parâmetro é próprio da família de modelos em uso; se o modelo do servidor for trocado, confira se ele continua valendo. Com `latest`, um parâmetro que o modelo novo não reconheça pode ser ignorado ou recusado.

### No n8n {#thinking-n8n}

No nó **OpenAI Chat Model**, em _Options_ → _Add Option_ → **Extra Body**, informe:

```json
{ "chat_template_kwargs": { "enable_thinking": false } }
```

Deixe **Model Supports Reasoning** desligado. A opção _Reasoning Effort_ do nó só oferece `low`, `medium` e `high`, e nenhuma delas desliga o raciocínio deste modelo.

![Opção Extra Body do nó OpenAI Chat Model, com enable_thinking desligado]({{ site.baseurl }}/assets/img/gpu/03-extra-body.png)

No exemplo acima, a mesma pergunta caiu de algumas centenas de _tokens_ (com o raciocínio) para 45, respondida em menos de 1 segundo.

### Em código {#thinking-code}

Com `curl`:

```bash
curl http://<servidor>/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "latest",
    "messages": [{ "role": "user", "content": "Qual a capital de Mato Grosso do Sul?" }],
    "chat_template_kwargs": { "enable_thinking": false }
  }'
```

Em Python, com o SDK oficial da OpenAI (o parâmetro `extra_body` acrescenta campos ao corpo):

```python
from openai import OpenAI

client = OpenAI(base_url="http://<servidor>/v1", api_key="nao-usada")

answer = client.chat.completions.create(
    model="latest",
    messages=[{"role": "user", "content": "Qual a capital de Mato Grosso do Sul?"}],
    extra_body={"chat_template_kwargs": {"enable_thinking": False}},
)
print(answer.model, answer.choices[0].message.content)  # answer.model traz o nome real
```

Em JavaScript, com o SDK oficial da OpenAI (campos fora do tipo entram direto no objeto do pedido):

```js
import OpenAI from 'openai'

const client = new OpenAI({ baseURL: 'http://<servidor>/v1', apiKey: 'nao-usada' })

const answer = await client.chat.completions.create({
  model: 'latest',
  messages: [{ role: 'user', content: 'Qual a capital de Mato Grosso do Sul?' }],
  // @ts-expect-error: campo do servidor, fora do tipo da OpenAI
  chat_template_kwargs: { enable_thinking: false }
})
console.log(answer.model, answer.choices[0].message.content)
```

Em outras bibliotecas e _frameworks_ (LangChain, LlamaIndex, Vercel AI SDK etc.), procure a opção de corpo extra da requisição, normalmente chamada `extra_body` ou `model_kwargs`.

## Configurando o n8n {#n8n}

1. Em **Credentials**, crie uma credencial **OpenAI** com:
   - **API Key:** qualquer valor (o servidor não confere);
   - **Base URL:** `http://<servidor>/v1`, com o endereço do servidor (veja [Endereços](#endpoints)).

   ![Credencial OpenAI do n8n apontando para o GPU Server]({{ site.baseurl }}/assets/img/gpu/01-credential.png)

2. No nó **OpenAI Chat Model**, escolha a credencial e selecione o modelo **`latest`** na lista (ou o nome real, conforme a [seção acima](#latest-choice)).

   ![Lista de modelos do nó com latest e o nome real]({{ site.baseurl }}/assets/img/gpu/02-model.png)

3. Mantenha **Use Responses API** ligado (é o padrão): o servidor atende as duas APIs.
4. Para desligar o raciocínio, use o **Extra Body** descrito em [Raciocínio no n8n](#thinking-n8n).

Para _embeddings_ (nós de _vector store_), use o nó **Embeddings OpenAI** com a mesma credencial e o nome real do modelo de _embedding_, ou o nó **Embeddings Ollama** com a URL base `http://<servidor>` (sem `/v1`).

## _Embeddings_ {#embeddings}

No formato da OpenAI:

```bash
curl http://<servidor>/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{ "model": "bge-m3", "input": "Manejo de pastagens no Cerrado" }'
```

No formato do Ollama:

```bash
curl http://<servidor>/api/embed \
  -H "Content-Type: application/json" \
  -d '{ "model": "bge-m3", "input": "Manejo de pastagens no Cerrado" }'
```

Os modelos disponíveis em cada servidor estão no [catálogo]({{ site.baseurl }}/resources/gpus) e em `/api/tags`. O `bge-m3` (multilíngue, 1024 dimensões) é o mais usado e uma boa escolha inicial para textos em português.
