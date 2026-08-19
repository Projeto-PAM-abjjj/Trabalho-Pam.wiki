**RESUMO**

Este trabalho mostra os principais conceitos relacionados à arquitetura de sistemas para aplicativos mobile, destacando a importância da organização dos componentes de software para o funcionamento, manutenção e evolução das aplicações. São apresentados o modelo cliente-servidor, a comunicação em rede, as APIs REST e os Web Services, além dos formatos de dados JSON e XML. Também são apresentados os conceitos de persistência de dados e as diferenças entre bancos de dados locais e bancos em nuvem. Por fim, o trabalho aborda a importância da escalabilidade e do desempenho, demonstrando como uma arquitetura bem planejada pode contribuir para aplicações mais rápidas, organizadas, seguras e preparadas para atender um alto número de usuários.

**Palavras-chave:** Aplicativos mobile. Arquitetura de software. APIs REST. Banco de dados. Escalabilidade.



**SUMÁRIO**

[INTRODUÇÃO.. 5](#_Toc238045587)

[1. ARQUITETURA DE SOFTWARE EM APLICATIVOS  MOBILE.. 6](#_Toc238045588)

[1.1. Principais padrões arquiteturais. 7](#_Toc238045589)

[1.1.1.         MVC.. 7](#_Toc238045590)

[1.1.2. MVP.. 8](#_Toc238045591)

[1.1.3.  MVVM... 8](#_Toc238045592)

[1.1.4.  Clean Architecture. 8](#_Toc238045593)

[1.2. Necessidade de uma boa arquitetura. 9](#_Toc238045594)

[1.3.  Exemplo prático. 9](#_Toc238045595)

[2. MODELO CLIENTE-SERVIDOR.. 11](#_Toc238045596)

[2.1.  Funcionamento. 11](#_Toc238045597)

[2.2.  Cliente e servidor 11](#_Toc238045598)

[2.3.  Exemplos de utilização. 11](#_Toc238045599)

[2.4.  Vantagens e desvantagens. 12](#_Toc238045600)

[3. APIS REST E WEB SERVICES.. 13](#_Toc238045601)

[3.1.  API REST. 13](#_Toc238045602)

[3.1.1.  O que é uma API. 13](#_Toc238045603)

[3.1.2.  Conceitos do Padrão REST.. 13](#_Toc238045604)

[3.1.3.  Requisição e Resposta (Request/Response). 13](#_Toc238045605)

[3.2.  Web Services. 13](#_Toc238045606)

[3.2.1.  O que são Web Services. 13](#_Toc238045607)

[3.2.2. Diferença entre Web Service e API. 13](#_Toc238045608)

[3.3.  Formatos de Dados. 13](#_Toc238045609)

[3.3.1.  JSON (JavaScript Object Notation). 13](#_Toc238045610)

[3.3.2.  Estrutura e Características do JSON.. 14](#_Toc238045611)

[3.3.3.  XML e Outros Formatos. 14](#_Toc238045612)

[4. PERSISTÊNCIA DE DADOS.. 15](#_Toc238045613)

[4.1. Banco local   vs banco em nuvem.. 16](#_Toc238045614)

[5. BANCO DE DADOS LOCAL E BANCO EM NUVEM.. 17](#_Toc238045615)

[5.1.  Banco de dados local 17](#_Toc238045616)

[5.2.  Banco de dados em nuvem.. 17](#_Toc238045617)

[6. IMPORTÂNCIA DE UMA BOA ARQUITETURA.. 18](#_Toc238045618)

[6.1. Importância para a escalabilidade. 18](#_Toc238045619)

[6.2. Importância   para o desempenho. 18](#_Toc238045620)

[CONCLUSÃO.. 19](#_Toc238045621)

[REFERÊNCIAS.. 20](#_Toc238045622)



# INTRODUÇÃO

O desenvolvimento de aplicativos para dispositivos móveis tornou-se uma área importante da tecnologia devido à grande utilização de smartphones e tablets no cotidiano. Aplicativos são utilizados para comunicação, entretenimento, educação, transporte, comércio, bancos, saúde e diversas outras atividades.

Por trás de um aplicativo mobile existe uma estrutura formada por diferentes componentes. Além da interface que o usuário visualiza, existem elementos responsáveis pelo processamento de informações, comunicação com servidores, armazenamento de dados e integração com outros sistemas.

Nesse contexto, a arquitetura de software possui uma função fundamental. Ela define como os diferentes componentes de uma aplicação são organizados e como eles se comunicam.

Uma arquitetura bem planejada pode facilitar a manutenção do sistema, melhorar seu desempenho, aumentar a segurança e permitir que o aplicativo cresça para atender uma quantidade maior de usuários.

Este trabalho apresenta os principais conceitos relacionados à arquitetura de sistemas para aplicativos mobile, abordando o modelo cliente-servidor, APIs REST, Web Services, formatos de dados como JSON e XML, persistência de dados, bancos locais, bancos em nuvem, escalabilidade e desempenho.



# 1. ARQUITETURA DE SOFTWARE EM APLICATIVOS MOBILE

Arquitetura de software é o conjunto de decisões estruturais que define como um sistema é organizado, quais são seus componentes, como eles se comunicam, como os dados fluem entre eles e como a tecnologia deve se comportar à medida que o sistema cresce.

Segundo a norma ISO/IEC/IEEE 42010:2022, a arquitetura está relacionada aos elementos de um sistema, às relações entre eles e aos princípios utilizados em seu desenvolvimento e evolução (ISO; IEC; IEEE, 2022).

Se o código é o que determina aquilo que o sistema faz, a arquitetura define como ele está preparado para continuar realizando suas funções com qualidade, organização e possibilidade de evolução, sem precisar ser completamente reescrito. Na prática, ela responde a questões importantes: quando um componente falha, todo o sistema para ou somente determinada parte? Adicionar uma nova funcionalidade exige modificar grande parte do código ou ela pode ser implementada de forma isolada? É possível integrar uma nova tecnologia sem reconstruir toda a aplicação?

Nos dispositivos móveis, esses princípios continuam sendo aplicados, porém a arquitetura precisa considerar características específicas de smartphones e tablets. Diferentemente de computadores tradicionais, esses aparelhos possuem limitações de bateria, memória RAM e capacidade de processamento. Por isso, um aplicativo deve utilizar os recursos disponíveis de maneira eficiente, evitando lentidão, consumo excessivo de energia, travamentos ou encerramentos inesperados.

Outro fator importante é a conexão com a internet, que pode variar constantemente durante o uso de um dispositivo móvel. O usuário pode utilizar o aplicativo com uma conexão lenta, instável ou até mesmo ficar temporariamente sem acesso à rede. A arquitetura deve estar preparada para lidar com essas situações e, quando necessário, permitir que determinadas informações sejam armazenadas localmente e sincronizadas posteriormente.

Também devem ser considerados os diferentes tamanhos e resoluções de tela. Um mesmo aplicativo pode funcionar em diversos modelos de celulares e tablets, exigindo uma interface responsiva e adaptável que mantenha sua organização e usabilidade independentemente do aparelho utilizado.

Além disso, aplicativos móveis possuem um ciclo de vida próprio. Durante a utilização, o usuário pode trocar de aplicativo, bloquear a tela, atender uma ligação ou realizar outras ações. O próprio sistema operacional pode interromper ou encerrar processos para liberar memória. Por esse motivo, a arquitetura precisa permitir que informações e estados importantes sejam preservados e posteriormente recuperados, evitando perda de dados e prejudicando o mínimo possível a experiência do usuário.

A segurança e o armazenamento local também fazem parte dessas preocupações. Aplicativos móveis utilizam mecanismos de isolamento, como o sandboxing, para restringir o acesso aos dados e recursos do aparelho. Ao mesmo tempo, determinadas informações podem ser armazenadas localmente para permitir que algumas funcionalidades continuem disponíveis mesmo sem conexão com a internet.

Portanto, a arquitetura de software em dispositivos móveis organiza as responsabilidades e a comunicação entre as diferentes partes do aplicativo, assim como ocorre em outros sistemas, mas também precisa considerar as condições particulares do ambiente móvel. Limitações de hardware, conectividade variável, diversidade de telas, ciclo de vida dos aplicativos, segurança e armazenamento local influenciam diretamente a forma como uma aplicação móvel deve ser estruturada.

## 1.1. Principais padrões arquiteturais

### 1.1.1.   MVC

O MVC, sigla para Model-View-Controller, divide a aplicação em três partes. O Model representa os dados e algumas regras do sistema; a View representa a interface; e o Controller recebe as ações do usuário e coordena a comunicação entre a View e o Model. É um padrão conhecido e relativamente simples, mas, em aplicações maiores, o Controller pode acumular muitas responsabilidades.







### 1.1.2. MVP

O MVP, sigla para Model-View-Presenter, também separa os dados da interface. Nesse padrão, o Model representa os dados, a View apresenta as informações e o Presenter funciona como intermediário. O Presenter recebe as ações realizadas na View, consulta o Model e determina o que deve ser apresentado. Essa separação facilita a realização de testes, mas pode gerar Presenters muito grandes em sistemas mais complexos.

### 1.1.3. MVVM

O MVVM, sigla para Model-View-ViewModel, divide o sistema em Model, View e ViewModel. O Model representa os dados, a View corresponde à interface e o ViewModel prepara as informações e os estados que serão apresentados ao usuário. Esse padrão separa a lógica de apresentação da interface, tornando o aplicativo mais fácil de testar, manter e desenvolver (MICROSOFT, 2024).

### 1.1.4. Clean Architecture

A Clean Architecture, ou Arquitetura Limpa, organiza o sistema em camadas e busca manter as principais regras do aplicativo independentes de tecnologias externas. Dessa forma, mudanças na interface, no banco de dados ou em outros serviços causam menos impacto sobre a lógica principal. Ela pode ser utilizada em conjunto com outros padrões, como o MVVM, para aumentar a separação de responsabilidades.





## 1.2.  Necessidade de uma boa arquitetura

Uma boa arquitetura mantém o código organizado, pois divide o sistema em componentes e camadas com responsabilidades definidas. Isso evita que diferentes funções fiquem misturadas e ajuda os desenvolvedores a compreenderem o funcionamento do aplicativo.

Essa organização também facilita a manutenção. Quando ocorre um erro ou surge a necessidade de adicionar uma funcionalidade, o desenvolvedor consegue identificar com mais facilidade qual parte precisa ser modificada.

A redução de custos acontece a longo prazo. Um projeto bem estruturado evita o acúmulo de código confuso e difícil de alterar, conhecido como débito técnico. Dessa forma, a equipe gasta menos tempo e dinheiro corrigindo erros ou refazendo partes do sistema.

A separação entre as camadas também facilita a realização de testes. As regras do aplicativo podem ser verificadas de maneira isolada, sem a necessidade de testar toda a interface ao mesmo tempo.

Além disso, uma boa arquitetura contribui para a escalabilidade. O aplicativo pode receber novas funcionalidades, tecnologias e usuários sem precisar ter toda a sua estrutura reescrita.

Por fim, ela melhora o trabalho em equipe. Como cada parte possui uma responsabilidade definida, diferentes desenvolvedores podem trabalhar ao mesmo tempo em áreas separadas do aplicativo sem causar tantos conflitos no código.

## 1.3. Exemplo prático

Como exemplo, pode-se considerar um aplicativo móvel de pedidos de uma lanchonete. Na camada de Apresentação ficam as telas do cardápio, do carrinho e da finalização do pedido. É nessa parte que o usuário visualiza os produtos, escolhe os itens e confirma sua compra.

Na camada de Domínio ficam as regras do aplicativo, como calcular o valor total, verificar a quantidade dos produtos, aplicar descontos e calcular a taxa de entrega.

Na camada de Dados ficam as informações dos produtos, preços, clientes e pedidos. Esses dados podem ser armazenados no aparelho ou recebidos de um servidor.

Quando o usuário adiciona um produto ao carrinho, a interface recebe essa ação. A camada de Domínio calcula o novo valor do pedido, enquanto a camada de Dados registra a alteração. Depois disso, a camada de Apresentação mostra o carrinho atualizado.

Nesse exemplo, se a aparência da tela do carrinho for modificada, as regras de cálculo não precisam ser totalmente reescritas. Da mesma maneira, o local de armazenamento dos dados pode ser alterado sem comprometer toda a interface. Isso demonstra como a arquitetura separa as responsabilidades e permite que as diferentes partes do aplicativo trabalhem em conjunto.























# 2. MODELO CLIENTE-SERVIDOR

O modelo cliente-servidor é uma arquitetura utilizada em redes de computadores para organizar a comunicação entre diferentes dispositivos. Nesse modelo, o cliente solicita informações ou serviços, enquanto o servidor recebe essas solicitações, realiza o processamento e fornece uma resposta. Esse tipo de organização é muito utilizado em sites, aplicativos, sistemas empresariais e bancos de dados.

## 2.1. Funcionamento

O funcionamento do modelo ocorre por meio da comunicação entre o cliente e o servidor. Primeiro, o cliente envia uma solicitação. Em seguida, o servidor recebe e processa essa solicitação. Por fim, o servidor envia uma resposta ao cliente. Por exemplo quando um navegador acessa um site: o navegador solicita uma página ao servidor, e o servidor retorna os dados necessários para que ela seja mostrada.

## 2.2. Cliente e servidor

O cliente pode ser um computador, celular, navegador ou aplicativo que solicita um serviço. Já o servidor é o computador ou sistema responsável por fornecer os recursos solicitados, como páginas, arquivos ou informações armazenadas em um banco de dados.

## 2.3. Exemplos de utilização

O modelo cliente-servidor está presente em diversas aplicações do dia a dia. Sites, aplicativos, sistemas bancários, serviços de e-mail e sistemas que utilizam bancos de dados são alguns exemplos. Na internet, o navegador funciona como cliente e se comunica com servidores para receber as informações solicitadas.



## 2.4. Vantagens e desvantagens

Entre as vantagens do modelo cliente-servidor estão a centralização dos recursos, a facilidade de gerenciamento e a possibilidade de atender vários clientes. Por outro lado, existe uma dependência do servidor, pois problemas nele podem afetar os clientes que utilizam seus serviços.



# 3. APIS REST E WEB SERVICES

## 3.1. API REST

### 3.1.1. O que é uma API

Uma API (Application Programming Interface, ou Interface de Programação de Aplicações) é um conjunto de regras e padrões que permite que diferentes programas conversem entre si de maneira organizada.

Para compreender de forma simples, pode-se utilizar a analogia de um restaurante: o cliente faz o pedido ao garçom, o garçom leva o pedido para a cozinha (que representa o servidor ou banco de dados) e, quando o prato está pronto, o garçom busca o pedido e o retorna ao cliente. No desenvolvimento mobile, a API desempenha esse papel fundamental, atuando como uma ponte responsável por conectar o aplicativo a um servidor externo.

A comunicação entre o aplicativo e o servidor ocorre por meio de uma arquitetura cliente-servidor, na qual o aplicativo envia uma requisição via internet, e o servidor processa o pedido e devolve a resposta utilizando protocolos de rede específicos.

### 3.1.2. Conceitos do Padrão REST

REST (Representational State Transfer) é um conjunto de regras de arquitetura utilizado para a criação de APIs. Ele utiliza comandos comuns da web por meio do protocolo HTTP (Hypertext Transfer Protocol), trocando informações em formatos leves e estruturados, como JSON ou XML.

A comunicação via HTTP ocorre no modelo cliente-servidor: o cliente envia uma requisição contendo o método, cabeçalhos e dados necessários, e o servidor processa o pedido e retorna uma mensagem de resposta acompanhada de um código de status.



O fluxo de requisição em uma aplicação móvel pode ser demonstrado através de um exemplo prático de consulta de produtos:



### 3.1.3. Requisição e Resposta (Request/Response)

A Request (requisição) é a mensagem que o aplicativo envia para o servidor pedindo a realização de uma determinada ação (Aplicativo → Request → Servidor). A Response (resposta) é o retorno emitido pelo servidor após processar o pedido recebido (Servidor → Response → Aplicativo).

A identificação do recurso a ser acessado é feita por meio de uma URL (Uniform Resource Locator). Por exemplo, em 'https\://api.loja.com/produtos', o endpoint é '/produtos'. Para consultar um item específico, adiciona-se o identificador ao final do caminho, como 'https\://api.loja.com/produtos/10', executando o comando 'GET /produtos/10'.

As requisições e respostas possuem elementos fundamentais:

• Headers: Informações adicionais que acompanham a mensagem. O 'Content-Type: application/json' indica que os dados estão formatados em JSON, enquanto o 'Authorization: Bearer TOKEN' envia a chave de autenticação do usuário.
             • Body: O corpo da mensagem contendo as informações principais a serem cadastradas ou alteradas. Em uma requisição 'POST /usuarios', o Body pode conter dados estruturados como nome, e-mail e idade em formato JSON.

Após o processamento, o servidor retorna um código de status HTTP informando o resultado da operação. O

## 3.2. Web Services

### 3.2.1. O que são Web Services

Um Web Service é uma solução de software desenvolvida para permitir a comunicação e a troca de dados entre sistemas heterogêneos por meio de uma rede de computadores ou da internet. Ele funciona como um tradutor universal, permitindo que aplicações construídas em diferentes linguagens e plataformas troquem dados utilizando o protocolo HTTP.

Os principais padrões de Web Services utilizados no mercado são:

• REST (Representational State Transfer): Padrão flexível que utiliza comandos padrão HTTP e trafega dados em formatos leves como JSON ou XML.
• SOAP (Simple Object Access Protocol): Padrão rigoroso baseado em XML, com especificações estritas de contrato de serviço e mecanismos de segurança avançados.

### 3.2.2. Diferença entre Web Service e API

É importante ressaltar a relação conceitual entre ambos: todo Web Service é uma API, mas nem toda API é um Web Service. Uma API é um conceito amplo que define qualquer conjunto de regras de comunicação entre softwares (mesmo locais), enquanto um Web Service é um tipo específico de API que necessita obrigatoriamente de uma rede para funcionar e realizar a troca de mensagens.

## 3.3. Formatos de Dados

### 3.3.1. JSON (JavaScript Object Notation)

O JSON (JavaScript Object Notation) é um formato de texto leve utilizado para estruturar, armazenar e transferir dados entre sistemas. Atualmente, representa o padrão mais utilizado em APIs REST para comunicação com aplicativos móveis e aplicações web.

Embora contenha 'JavaScript' em seu nome, o JSON é totalmente independente de linguagem. Linguagens modernas como Kotlin, Java, Swift, Python, C# e PHP possuem suporte nativo para interpretar textos em JSON e convertê-los em objetos na memória do dispositivo.

### 3.3.2. Estrutura e Características do JSON

O JSON organiza os dados por meio de pares de chave e valor ("chave": valor). Ele suporta tipos de dados fundamentais como números inteiros e decimais, textos (strings), booleanos (true/false), vetores (arrays), objetos e valores nulos (null).

Sua popularidade no desenvolvimento mobile se deve aos seguintes motivos:

• Legibilidade: Possui uma estrutura limpa e intuitiva de fácil leitura e compreensão para os desenvolvedores;
 • Leveza e Desempenho: Comparado a formatos verbosos como o XML, o JSON representa as mesmas informações com uma quantidade menor de caracteres, reduzindo o consumo de dados móveis e acelerando o tempo de resposta;
 • Independência de Linguagem: Permite a interoperabilidade entre um servidor desenvolvido em C# ou Java e um aplicativo criado em Kotlin ou Swift.

### 3.3.3. XML e Outros Formatos

Além do JSON, existem outros formatos utilizados na troca de dados, como o XML (eXtensible Markup Language), o CSV (Comma-Separated Values) e o YAML. O XML utiliza marcações baseadas em tags (\<usuario>\<nome>Arthur\</nome>\</usuario>), sendo amplamente utilizado em sistemas legados e integrações corporativas que exigem validações rígidas de esquemas.



# 4. PERSISTÊNCIA DE DADOS

Persistência de dados é o processo de armazenar informações para que elas continuem disponíveis mesmo depois que um aplicativo seja fechado ou uma sessão seja encerrada. Em aplicativos mobile, esses dados podem ser armazenados localmente no dispositivo ou em servidores externos, dependendo das necessidades da aplicação.

Ao criar aplicativos de negócios, é possível ativar a persistência de dados em variáveis de objetos de dados. Com isso, as informações são armazenadas no servidor e não são perdidas entre as sessões.

A persistência pode ser configurada em dois níveis:

Nível de usuário: os dados são armazenados individualmente para cada usuário dentro de um aplicativo. Por exemplo, em um formulário de cadastro com vários campos, as informações preenchidas podem ser salvas. Assim, se o usuário sair do aplicativo antes de terminar, poderá continuar o preenchimento posteriormente.

Nível de aplicativo: os dados são compartilhados entre todos os usuários do aplicativo. Por exemplo, em uma caixa de comentários, os comentários enviados podem ser armazenados e visualizados pelos demais usuários.

A persistência de dados no nível de usuário é diferente da persistência no perfil do usuário. A persistência de perfil é aplicada a todos os aplicativos e é configurada fora do designer de baixo código, enquanto a persistência de nível de usuário é específica de cada aplicativo e configurada dentro do designer.

A escolha da forma de armazenamento depende da finalidade dos dados. Informações que precisam estar disponíveis sem internet, como anotações, podem ser armazenadas localmente no dispositivo. Já dados que precisam ser compartilhados entre diferentes dispositivos ou usuários podem ser armazenados em servidores.

Dessa forma, a persistência de dados é importante para manter informações como configurações, contas, preferências, mensagens e registros disponíveis mesmo após o encerramento do aplicativo.

## 4.1. Banco local  vs banco em nuvem

A escolha entre a persistência de dados local e em nuvem depende das necessidades de conectividade, custos e sincronização do projeto.

Banco local (ex.: SQLite): armazena as informações no próprio dispositivo do usuário, garantindo resposta rápida e funcionamento offline, sem custos de infraestrutura. Entretanto, o armazenamento é limitado pelo espaço disponível no aparelho e não há sincronização nativa entre diferentes dispositivos.

Banco em nuvem tradicional (ex.: PostgreSQL/MySQL na nuvem): é hospedado em servidores remotos, oferecendo grande capacidade de armazenamento, suporte a grandes volumes de dados e recursos de segurança. Porém, depende de conexão com a internet e pode gerar custos de manutenção.

Modelo híbrido/BaaS (ex.: Firebase): mantém os dados sincronizados em tempo real na nuvem e oferece armazenamento local temporário para utilização offline, sendo uma alternativa intermediária.

Assim, o banco local é mais adequado para aplicações individuais que precisam funcionar offline; a nuvem tradicional atende sistemas corporativos que necessitam de maior capacidade e estrutura; e soluções como o Firebase são úteis em aplicativos móveis que exigem sincronização rápida entre usuários.
 

# 5. BANCO DE DADOS LOCAL E BANCO EM NUVEM

Os bancos de dados utilizados em aplicações mobile podem ser divididos, de maneira geral, entre armazenamento local e armazenamento remoto ou em nuvem.

## 5.1. Banco de dados local

O banco local fica armazenado no próprio dispositivo. Um exemplo é o SQLite, um banco de dados leve que pode ser utilizado em aplicativos mobile.

Entre as principais vantagens do banco de dados local estão:
 • Acesso rápido aos dados;
 • Possibilidade de funcionamento offline;
 • Menor dependência de conexão com a internet;
 • Armazenamento diretamente no dispositivo.

Entretanto, como os dados ficam associados ao dispositivo, pode haver dificuldades para realizar a sincronização entre diferentes aparelhos.

## 5.2. Banco de dados em nuvem

No armazenamento em nuvem, os dados ficam em servidores acessíveis pela internet. Serviços como o Firebase oferecem recursos para armazenamento e sincronização de dados utilizados por aplicações.

Entre as principais vantagens estão:
 • Sincronização entre dispositivos;
 • Possibilidade de acesso remoto;
 • Facilidade para trabalhar com múltiplos usuários;
 • Possibilidade de escalabilidade.

Por outro lado, aplicações que dependem exclusivamente de servidores podem apresentar limitações quando o usuário está sem internet. Por isso, muitos aplicativos utilizam uma combinação entre armazenamento local e armazenamento em nuvem.



# 6. IMPORTÂNCIA DE UMA BOA ARQUITETURA

            Uma boa arquitetura é um dos principais fatores para garantir escalabilidade, desempenho, manutenção e evolução de uma aplicação mobile. Ela define como os componentes do aplicativo são organizados, como os dados circulam e como as diferentes partes do sistema se comunicam.

## 6.1. Importância para a escalabilidade

            À medida que um aplicativo cresce, aumentam também a quantidade de funcionalidades, usuários, dados e desenvolvedores envolvidos no projeto. Uma arquitetura bem estruturada permite dividir o sistema em componentes ou camadas com responsabilidades bem definidas. Isso reduz o acoplamento e facilita a inclusão de novas funcionalidades sem comprometer as existentes.

O Android Developers, por exemplo, destaca que uma arquitetura adequada contribui para criar aplicativos robustos, testáveis e fáceis de manter, além de oferecer práticas para que o projeto possa evoluir conforme suas necessidades.

## 6.2. Importância  para o desempenho

            A arquitetura também influencia diretamente o desempenho de um aplicativo mobile. Uma estrutura inadequada pode fazer com que operações pesadas sejam executadas na interface, provocar processamento desnecessário, aumentar o consumo de memória e bateria ou causar travamentos e atrasos na interação.

No Flutter, por exemplo, a documentação recomenda evitar operações custosas durante a construção da interface e realizar processamento pesado de forma assíncrona. Para uma experiência fluida a 60 Hz, o aplicativo precisa trabalhar com aproximadamente 16 ms por frame; em dispositivos de 120 Hz, esse intervalo cai para cerca de 8 ms.
 

# CONCLUSÃO

A arquitetura de sistemas é uma parte fundamental do desenvolvimento de aplicativos mobile. Durante este trabalho, foram apresentados conceitos relacionados à organização de sistemas, ao modelo cliente-servidor, às APIs REST, aos Web Services e aos formatos JSON e XML.

Também foi apresentada a importância da persistência de dados, comparando bancos de dados locais e bancos armazenados em nuvem. Por fim, foi possível compreender a importância da escalabilidade e do desempenho para aplicações que precisam atender uma quantidade crescente de usuários.

Portanto, desenvolver um aplicativo mobile não significa apenas criar telas e funcionalidades. É necessário planejar toda a estrutura responsável pela comunicação, processamento e armazenamento das informações. Uma arquitetura bem planejada torna o aplicativo mais organizado, facilita sua manutenção e permite que ele seja adaptado e ampliado conforme as necessidades dos usuários.



# REFERÊNCIAS

ANDROID DEVELOPER. Guia para a arquitetura do app. Android Developers, 2024. Disponível em: https\://developer.android.com/topic/architecture?hl=pt-br. Acesso em: 12 ago. 2026.

BITHOWL. Mobile architecture: a comprehensive guide. Medium, 2023. Disponível em: https\://medium.com/@bithowl/mobile-architecture-a-comprehensive-guide-1449c7184ee1. Acesso em: 12 ago. 2026.

ECMA INTERNATIONAL. ECMA-404: The JSON Data Interchange Syntax. [S. l.]: Ecma International, [s. d.]. Disponível em: https\://ecma-international.org/publications-and-standards/standards/ecma-404/. Acesso em: 18 ago. 2026.

FIELDING, Roy Thomas. Representational State Transfer (REST). In: FIELDING, Roy Thomas. *Architectural styles and the design of network-based software architectures*. Irvine: University of California, 2000. Disponível em: https\://ics.uci.edu/\~fielding/pubs/dissertation/rest\_arch\_style.htm. Acesso em: 18 ago. 2026.

FLUTTER. Flutter architectural overview. Google, 2026. Disponível em: https\://docs.flutter.dev/resources/architectural-overview. Acesso em: 19 ago. 2026.

FLUTTER. Glossary. Google, 2026. Disponível em: https\://docs.flutter.dev/resources/glossary. Acesso em: 19 ago. 2026.

FLUTTER. Performance best practices. Google, 2026. Disponível em: https\://docs.flutter.dev/perf/best-practices. Acesso em: 19 ago. 2026.

IBM. O modelo cliente/servidor. IBM Documentation. Disponível em: https\://www\.ibm.com/docs/pt-br/cics-ts/5.5.0?topic=programs-clientserver-model. Acesso em: 12 ago. 2026.

IBM. O que são sistemas distribuídos? IBM. Disponível em: https\://www\.ibm.com/br-pt/think/topics/distributed-systems. Acesso em: 12 ago. 2026.

IBM. Persistência de dados. IBM Documentation, [s. d.]. Disponível em: https\://www\.ibm.com/docs/pt-br/dbaoc?topic=reference-data-persistence. Acesso em: 19 ago. 2026.

ISO; IEC; IEEE. ISO/IEC/IEEE 42010:2022: Software, systems and enterprise — Architecture description. Geneva: ISO, 2022.

MOZILLA DEVELOPER NETWORK. HTTP: uma visão geral. [S. l.]: Mozilla, [s. d.]. Disponível em: https\://developer.mozilla.org/pt-BR/docs/Web/HTTP/Guides/Overview. Acesso em: 18 ago. 2026.

MOZILLA DEVELOPER NETWORK. HTTP messages. [S. l.]: Mozilla, [s. d.]. Disponível em: https\://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages. Acesso em: 18 ago. 2026.

MOZILLA DEVELOPER NETWORK. Visão geral do cliente-servidor. MDN Web Docs. Disponível em: https\://developer.mozilla.org/pt-BR/docs/Learn\_web\_development/Extensions/Server-side/First\_steps/Client-Server\_overview. Acesso em: 12 ago. 2026.

TECHTITUTE. Arquitetura de aplicativos para dispositivos móveis. TECH Institute, 2024. Disponível em: https\://www\.techtitute.com/br-sy/informatica/programa-avancado/arquitetura-de-aplicativos-para-dispositivos-moveis. Acesso em: 12 ago. 2026.