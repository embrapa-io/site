---
layout: page
title: Build
subtitle: Preparando um estágio da aplicação para deploy
---

<iframe width="730" height="410" src="https://www.youtube.com/embed/xg819nDYAT0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Conforme [detalhado anteriormente]({{ site.baseurl }}/docs/kanban), a plataforma **Embrapa I/O** adota uma metodologia de desenvolvimento baseada na entrega de melhorias contínuas e graduais. Desta forma, uma vez que o [processo de codificação das aplicações]({{ site.baseurl }}/docs/app) se inicie, já é possível configurar os ambientes de estágio para entrega da aplicação para **testadores internos** (_alpha testers_), **testadores externos** (_beta testers_) e para os **usuários finais** em produção (_release users_).

Quando uma **aplicação** é disponibilizada em um determinado **ambiente de estágio**, denominamos esta combinação como uma ***build*** da aplicação. Seu nome será dado pela junção do nome _unix_ do projeto (_namespace_), o nome _unix_ da aplicação e o estágio (_alpha_, _beta_ ou _release_):

> project / app @ stage

Falamos mais sobre os [estágios de maturidade e a definição de _build_ no capítulo de introdução]({{ site.baseurl }}/docs/introduction#stage).

Uma vez que a **aplicação** tenha sido criada, já será possível configurar as _builds_ para cada **estágio**. Para isso, será necessário a um **mantenedor do projeto** informar, por meio de um _wizard_, dados essenciais para o _deploy_ da _build_. Inicialmente, o usuário precisará clicar no ícone em forma de "engrenagem" ao lado do estágio (_alpha_, _beta_ ou _release_) que deseja configurar para gerar a _build_.

![Iniciar a configuração de uma build]({{ site.baseurl }}/assets/img/build/01.png)

### Passo 1: _Disclaimer_ {#disclaimer}

O _wizard_ de configuração da _build_ tem 6 (seis) passos nos quais o usuário deverá preencher informações requeridas. O primeiro é o _disclaimer_, o qual o mantenedor do projeto deverá estar ciente.

![Disclaimer de configuração da build]({{ site.baseurl }}/assets/img/build/02.png)

Repare que no **canto superior direito** do _dialog_ do _wizard_ é indicado o nome da _build_ que está sendo configurada.

### Passo 2: _Cluster_ {#cluster}

No segundo passo o usuário deverá informa o _cluster_ onde será realizado o _deploy_ desta _build_ da aplicação.

> Atenção! Uma vez que tenha sido realizado o _deploy_ no _cluster_ escolhido, ele **não poderá mais ser alterado**.

Os _clusters_ de _deploy_ de _builds_ podem estar em qualquer local (em Unidades da Embrapa, instituições e empresas parceiras ou serviços de _cloud_ terceirizados) e podem utilizar diversas tecnologias de orquestração de _containers_ homologadas para a plataforma. Falamos mais sobre _clusters_ no [capítulo de introdução]({{ site.baseurl }}/docs/introduction#cluster) e no tutorial sobre [como configurar e disponibilizar um _cluster_]({{ site.baseurl }}/docs/cluster).

> **Atenção!** A escolha do _cluster_ depende do estágio da _build_ e do nível de serviço da infraestrutura: use o catálogo de _clusters_ compartilhados para _alpha_ e _beta_ e uma máquina dedicada, operada pelo Releaser, para _release_. Os critérios estão no capítulo sobre [hospedagem de aplicações]({{ site.baseurl }}/docs/delivery).

Se a aplicação usa modelos de IA dos [GPU Servers]({{ site.baseurl }}/resources/gpus) da Embrapa, escolha um _cluster_ que alcance o servidor desejado: eles só respondem a requisições dos _clusters_ indicados no catálogo. Como consumir os modelos está em [GPU Servers]({{ site.baseurl }}/docs/gpu).

![Escolha do cluster de deploy da build]({{ site.baseurl }}/assets/img/build/03.png)

### Passo 3: _Volumes_ {#volumes}

Um _volume_ é uma **área de armazenamento independente** utilizada pelas aplicações para persistir dados criados em tempo de execução. Um exemplo comum são arquivos de _upload_ enviados para uma aplicação web. Nos _clusters_ estas áreas serão criadas em servidores do tipo _storage_, específicos para armazenar grandes quantidades de dados.

Ao acessar pela primeira vez este passo na configuração da _build_, a plataforma carrega _volumes_ que foram pré-configurados no [_boilerplate_ utilizado para instanciar a aplicação]({{ site.baseurl }}/docs/app). A [equipe mantenedora do _boilerplate_]({{ site.baseurl }}/docs/boilerplate) é responsável por "propor" uma configuração inicial que garanta a conteinerização da aplicação derivada. Neste passo, o usuário mantenedor do projeto pode alterar esta proposta inicial apagando _volumes_ que não queira utilizar e criando outros. É necessário, no entanto, se atentar ao _volume_ denominado ```backup```, pois este é um _volume_ coringa utilizado no [processo de _backup_ de _builds_]({{ site.baseurl }}/docs/backup).

![Configuração dos volumes da build]({{ site.baseurl }}/assets/img/build/04.png)

### Passo 4: _Environment Variables_ {#variables}

Neste passo o usuário irá configurar as **variáveis de ambiente** da _build_. Da mesma forma que ocorre em _volumes_, aqui serão pré-carregadas "variáveis iniciais", proposta pela [equipe mantenedora do _boilerplate_]({{ site.baseurl }}/docs/boilerplate). O usuário poderá então remover, alterar e criar novas variáveis.

![Lista de variáveis de ambiente da build]({{ site.baseurl }}/assets/img/build/05.png)

As variáveis de ambiente podem ser de 6 (seis) tipos:

- **SERVER:** São variáveis injetadas pelo autômato de _deploy_ e não podem ser alteradas. Contém informações relevantes que podem ser utilizadas pela _build_ em tempo de execução, tal como o **estágio**, o **número da versão** e o **usuário que executou o _deploy_**.
- **TEXT:** São variáveis de texto livre (_plain text_), cujo o conteúdo pode ser inserido pelo usuário. Não são aceitos, no entanto, nenhum tipo de caracter de espaço (o próprio espaço, tabulação, quebra de linha, etc).
- **SECRET:** São utilizadas para o registro de _private keys_, necessárias para sistemas de autenticação. Na configuração inicial da _build_ a plataforma gera uma sequência randômica alfanumérica de 256 caracteres, mas o usuário pode alterar este valor. Se a variável vier do _boilerplate_ com `"mask": "empty"` (segredo que vem de fora, como uma chave de API), nada é gerado: ela aparece vazia, como "a preencher", e o usuário informa o valor ([veja o atributo `mask`]({{ site.baseurl }}/docs/boilerplate#mask)).
- **PASSWORD:** Utilizadas para armazenar senhas, tal como as senhas de _root_ e do _user_ do banco de dados da aplicação. Inicialmente a plataforma gera uma sequência randômica alfanumérica de 32 caracteres, mas o usuário pode alterar este valor. Também aqui, com `"mask": "empty"` no _boilerplate_, a senha não é gerada e fica a preencher.
- **PORT:** Utilizada para informar ao autômato de _deploy_ quais portas deverão ser expostas para a aplicação. Visando eliminar conflitos, a plataforma **Embrapa I/O** faz a gestão das portas atribuídas em cada _cluster_. Assim, ao selecionar uma variável deste tipo para a _build_ será atribuído um valor entre 49152 e 65535, que é a faixa de portas válidas utilizada pela plataforma.
- **VOLUME:** Aqui o usuário poderá vincular um _volume_, configurado no passo anterior, a uma variável de ambiente.

![Configurando uma porta da aplicação como variável de ambiente]({{ site.baseurl }}/assets/img/build/06.png)

### Passo 5: _URLs_ {#urls}

Quando é realizado o _deploy_ da _build_, o autômato de _deploy_ checa as portas válidas e as "expõe" publicamente no _cluster_. Assim, todas as variáveis do tipo ```PORT``` configuradas no passo anterior estarão acessíveis pelo domínio do _cluster_. Por exemplo, se o _cluster_ escolhido for ```cluster.cnpgc.embrapa.br``` e no passo anterior o usuário tiver configurado as portas ```55123``` para uma aplicação Web e ```55789``` para conexão com o banco de dados MySQL, a aplicação na _build_ estará disponível publicamente em ```http://cluster.cnpgc.embrapa.br:55123``` e os usuários poderão acessar diretamente o banco de dados MySQL da aplicação por meio do _host_ ```cluster.cnpgc.embrapa.br``` na porta ```55789```.

> **Atenção!** Apesar de possível, não é indicado expor portas de serviços internos ao _container_, pois isto pode trazer riscos à segurança da aplicação.

Neste passo é possível atribuir à aplicação URLs mais "amigáveis", com certificado SSL e semanticamente aderentes à sua finalidade. Há duas formas de fazer isso:

- **Subdomínio Auto-Gerado:** Todo _cluster_ na plataforma **Embrapa I/O** possui, para cada estágio, uma coleção de domínios pré-configurados. Estes domínios têm por finalidade agregar valor semântico às URLs em que as aplicações são expostas. Por exemplo, no _cluster_ `cluster.cnpgc.embrapa.br` poderíamos ter o subdomínio `api.cnpgc.embrapa.br` pré-configurado. Caso esteja fazendo a configuração de uma aplicação denominada, por exemplo, "**pasto-certo/backend**", que é a API do aplicativo Pasto Certo, o usuário poderia configurar uma URL `https://pasto-certo.api.cnpgc.embrapa.br` associada à porta exposta na aplicação. É importante ressaltar que os subdomínios são configurados em cada _cluster_ para cada estágio, então um subdomínio disponível para as _builds_ em estágio de _release_ não estará disponível para os demais estágios (_alpha_ e _beta_). Os subdomínios são [configurados pela equipe mantenedora do _cluster_]({{ site.baseurl }}/docs/cluster).

- **URL Externa (_alias_):** Adicionalmente, é possível aos usuários configurarem seus próprios subdomínios em domínios de sua propriedade e apontá-los para as portas expostas da _build_. Para isso, basta ao usuário configurar um ```CNAME``` no DNS do domínio apontando para o host ```router.embrapa.io```. A plataforma irá então gerar os certificados SSL necessários e realizar as configurações para o roteamento do tráfego. Esta configuração é particularmente útil para vincular subdomínios da instituição, empresa ou Unidade da Embrapa em que atua aos apps criados na plataforma **Embrapa I/O**. Por exemplo, caso esteja na Embrapa Rondônia, poderia configurar no DNS um _wildcard subdomain_ (registro do tipo `A`) com nome `*.app.cpafro.embrapa.br` apontando para o IP do servidor de roteamento (`200.202.148.38`). Agora, basta declarar neste campo um subdomínio com qualquer prefixo (p.e., `arbopasto.app.cpafro.embrapa.br`) que a plataforma irá atribuir os certificados e realizar a configuraçãom de roteamento de tráfego de forma automática.

> **Atenção!** A **Subpasta Auto-Gerada** (_subpath_), que mapeava a porta da aplicação numa pasta de um subdomínio do _cluster_ (p.e., `https://api.cnpgc.embrapa.br/pasto-certo`), foi **descontinuada** em novembro de 2026 e não pode mais ser criada. As que já existiam continuam funcionando e aparecem neste passo apenas para serem mantidas ou desligadas. Se a sua aplicação ainda usa uma, troque-a por um subdomínio assim que possível: nesse tipo de URL a aplicação precisa de um `BASE_URL` para achar seus próprios recursos, e os parâmetros depois do `?` não chegam a ela.

![Configurando as URLs da build]({{ site.baseurl }}/assets/img/build/07.png)

No exemplo acima, a aplicação que está implantada no _cluster_ `cluster.embrapa.io` e exposta na porta `49153` estará disponível para acesso nas URLs:

- https://pasto-certo.sandbox.embrapa.io;
- https://sandbox.pastocerto.com; e
- https://sandbox.embrapa.io/pasto-certo (uma subpasta, de quando o recurso ainda podia ser criado).

#### Limites do roteador {#router-limits}

As URLs configuradas neste passo são atendidas pelo roteador da plataforma, que aplica os mesmos limites a todas as aplicações:

- **Tamanho da requisição:** até **100 MB** por requisição (envio de arquivos, importações, chamadas de API). Acima disso o roteador responde `413 Request Entity Too Large` e a requisição não chega à aplicação. Se a aplicação tiver um limite próprio menor, é ele que vale.

- **Tempo de resposta:** se a aplicação passar **5 minutos** sem enviar nenhum dado da resposta, o roteador encerra a requisição com `504 Gateway Time-out`.

- **Respostas em fluxo** (_Server-Sent Events_, MCP por _Streamable HTTP_, texto gerado por LLM): para que cada trecho chegue ao cliente assim que é produzido, a aplicação deve incluir na resposta o cabeçalho `X-Accel-Buffering: no`. Sem ele, clientes em HTTP/1.1 só recebem a resposta em blocos grandes (de cerca de 16 KB) ou quando ela termina, e um fluxo que fica aberto à espera de eventos, como o do MCP por SSE, pode não entregar nada. Se houver um _proxy_ **nginx** dentro da própria aplicação, é ele quem deve acrescentar o cabeçalho (`add_header X-Accel-Buffering no always;`), pois o nginx não repassa o que recebe do serviço de trás.

O acesso direto pela porta do _cluster_ não passa pelo roteador e, portanto, não está sujeito a esses limites.

### Passo 6: _Validate_ {#validate}

No último passo o usuário deverá submeter as configurações da _build_ para validação.

![Validando a build]({{ site.baseurl }}/assets/img/build/08.png)

O processo de validação é realizado em duas etapas:

1. Uma validação inicial é realizada no momento em que as configurações da _build_ são enviadas, onde serão checados se todos os campos requeridos estão devidamente preenchidos; e
2. Uma vez que a checagem inicial tenha sido bem sucedida, a _build_ entra em uma fila para validação pelo autômato de _deployer_. Esta validação irá testar as configurações finais da _build_ diretamente no orquestrador do _cluster_ em que ela será instanciada. Caso tenha interesse, [veja mais detalhes sobre os autômatos que compõem a plataforma no capítulo de arquitetura]({{ site.baseurl }}/docs/arch).

![Build validada pelo autômato de deployer]({{ site.baseurl }}/assets/img/build/09.png)

Quando o processo de validação da _build_ for executado, será enviado um e-mail para a equipe do projeto com o _log_ de execução:

![e-Mail com o log da execução do processo de validação]({{ site.baseurl }}/assets/img/build/10.png)

Uma vez que as configurações da _build_ estejam plenamente validadas, [já é possível realizar o seu _deploy_]({{ site.baseurl }}/docs/deploy).
