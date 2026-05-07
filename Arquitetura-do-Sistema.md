# Arquitetura: Visão Geral

## 1. Visão Geral da Arquitetura

A arquitetura do Focus foi organizada em camadas, seguindo uma visão top-down da aplicação. Essa organização parte da interface usada pelo estudante e vai até os mecanismos responsáveis por armazenar, buscar e sincronizar os dados do sistema.

O objetivo dessa divisão é separar responsabilidades. Assim, a interface não fica misturada com regras de negócio, e as regras do sistema não dependem diretamente de detalhes técnicos como banco de dados, API ou serviços externos.

```mermaid
flowchart TB
    A[Camada de Apresentação]
    B[Camada de Aplicação]
    C[Camada de Domínio]
    D[Camada de Dados]
    E[Camada de Infraestrutura]

    A <--> B
    B <--> C
    C <--> D
    D <--> E
```

O Focus é um aplicativo de planejamento e acompanhamento de estudos voltado a melhorar a rotina e a performance do estudante. Dentro dessa arquitetura, cada camada possui uma função específica para permitir que o sistema organize tarefas, sessões de estudo, metas, desempenho e grupos de forma estruturada.

Essa separação também facilita a evolução do sistema. Por exemplo, o armazenamento pode começar com cache local e depois se integrar a um backend remoto sem que a interface precise ser completamente reescrita.

O padrão arquitetural adotado é a **arquitetura em camadas**. Esse padrão foi adaptado ao contexto do Focus para separar interface, controle de fluxo, regras de negócio, acesso a dados e infraestrutura técnica.

## 2. Camada de Apresentação

A camada de apresentação representa a parte visual do aplicativo, ou seja, tudo aquilo com que o estudante interage diretamente. Nessa camada ficam as telas, botões, formulários, listas, cards, gráficos e demais componentes visuais do Focus.

É por meio dessa camada que o estudante acessa funcionalidades como visualizar tarefas, iniciar sessões de estudo, acompanhar metas, consultar desempenho e participar de grupos. A camada de apresentação deve apenas exibir informações e capturar ações do usuário, sem conter regras de negócio complexas.

No Focus, essa camada será implementada com Flutter. As telas enviam eventos para a camada de aplicação, como “iniciar sessão”, “salvar tarefa”, “abrir grupo” ou “visualizar desempenho”. A partir disso, a camada de aplicação assume o controle do fluxo.

Essa separação evita que a interface acesse diretamente banco de dados ou serviços externos. Com isso, as telas ficam mais simples, reutilizáveis e fáceis de manter.

## 3. Camada de Aplicação

A camada de aplicação é responsável por coordenar as ações do usuário dentro do sistema. Ela recebe os eventos vindos da interface, controla o estado da aplicação e decide quais regras ou operações precisam ser executadas.

No Focus, essa camada atua como intermediária entre a interface e o domínio. Por exemplo, quando o estudante finaliza uma sessão de estudo, a aplicação recebe essa ação, aciona as regras necessárias, solicita o salvamento dos dados e atualiza as informações exibidas na tela.

Essa camada também é responsável por manter a interface sincronizada com o estado atual do sistema. Para isso, pode ser utilizado o Provider, que permite notificar a interface quando uma informação muda, como uma meta atualizada ou uma sessão concluída.

A camada de aplicação não deve conter toda a regra de negócio do sistema. Seu papel principal é orquestrar o fluxo: receber ações, chamar o domínio, acessar repositórios quando necessário e atualizar a apresentação.

## 4. Camada de Domínio

A camada de domínio concentra as principais regras de negócio do Focus. Ela representa o comportamento central do sistema, independentemente da interface, do banco de dados ou da tecnologia usada para comunicação externa.

Nessa camada ficam regras relacionadas a tarefas acadêmicas, provas, sessões de estudo, metas, desempenho, grupos de estudo, ranking e lembretes. Por exemplo, é no domínio que se define quando uma tarefa está atrasada, quando uma sessão foi concluída ou como o progresso de uma meta deve ser calculado.

O domínio também ajuda a manter o sistema mais consistente. Em vez de espalhar regras pelas telas ou pelos repositórios, as decisões importantes ficam concentradas em uma camada própria, facilitando manutenção e testes.

No Focus, essa camada é essencial porque o sistema não deve ser apenas um cadastro de tarefas. As regras de desempenho, metas, sessões de estudo e grupos são o que tornam a aplicação mais ligada ao acompanhamento real da rotina do estudante.

## 5. Camada de Dados

A camada de dados é responsável por intermediar o acesso às informações utilizadas pelo sistema. Ela não representa o banco de dados em si, mas sim os componentes que fazem a ponte entre o domínio e os mecanismos de armazenamento.

No Focus, essa camada pode ser representada por repositórios, como repositórios de sessões, tarefas, metas, grupos e lembretes. Esses repositórios escondem das camadas superiores se a informação vem de um banco local, de uma API remota ou de um cache.

Essa abordagem evita que o domínio dependa diretamente de detalhes técnicos. Por exemplo, uma regra de desempenho não precisa saber se as sessões estudadas foram carregadas do SQLite ou do backend remoto; ela apenas solicita os dados necessários por meio do repositório.

A camada de dados também facilita mudanças futuras. Se o sistema trocar a forma de armazenamento ou adicionar sincronização com servidor, as alterações ficam concentradas nessa camada e na infraestrutura, sem afetar diretamente a interface ou as regras principais.

## 6. Camada de Infraestrutura

A camada de infraestrutura contém os recursos técnicos que dão suporte ao funcionamento do sistema. Ela implementa detalhes como banco de dados local, comunicação com backend, autenticação, banco remoto e notificações.

No Focus, essa camada pode incluir SQLite para cache local ou suporte offline parcial, uma API REST para comunicação com o servidor, um banco remoto para dados sincronizados e serviços de notificação para alertas de tarefas, provas e sessões planejadas.

Essa camada é a mais próxima das tecnologias externas. Por isso, ela deve ficar isolada das regras principais do sistema. O domínio não deve depender diretamente de comandos SQL, chamadas HTTP ou APIs de notificação.

A existência dessa camada também permite justificar melhor a evolução do Focus. Como o sistema possui conta real, grupos de estudo, metas coletivas, ranking e sincronização entre dispositivos, parte da infraestrutura precisa existir fora do celular, em um backend remoto.

## 7. Visão Geral dos Módulos e Subsistemas

Além da divisão em camadas, o Focus também é organizado em módulos funcionais. Esses módulos representam agrupamentos de responsabilidades do sistema, não classes individuais.

Os módulos ajudam a dividir o sistema por áreas de funcionamento. Dessa forma, a arquitetura fica mais clara e cada parte do sistema possui uma responsabilidade bem definida.

| Módulo / Subsistema | Responsabilidade geral |
|---|---|
| Acesso e Perfil | Gerencia conta, autenticação e dados básicos do estudante |
| Acadêmico | Organiza matérias, tarefas acadêmicas e provas |
| Planejamento de Estudos | Permite planejar sessões e visualizar a rotina de estudos |
| Sessões de Estudo | Controla execução, registro e conclusão das sessões |
| Desempenho | Calcula métricas, metas e evolução do estudante |
| Grupos de Estudo | Gerencia grupos, sessões coletivas, metas coletivas e ranking |
| Notificações | Envia lembretes sobre sessões, provas, tarefas e grupos |
| Persistência e Sincronização | Controla cache local, backend, banco remoto e sincronização |

O detalhamento de cada módulo será apresentado em uma página própria da Wiki. Nesta página, eles aparecem apenas como uma visão geral dos subsistemas que compõem o Focus.

## 8. Comunicação entre Camadas e Módulos

A comunicação entre as camadas segue uma ordem definida. A camada de apresentação envia ações para a camada de aplicação, que coordena o fluxo e chama a camada de domínio. O domínio aplica as regras necessárias e utiliza a camada de dados para buscar ou salvar informações.

A camada de dados, por sua vez, acessa a infraestrutura adequada, como SQLite local, API REST, banco remoto ou serviço de notificações. Depois que a operação é concluída, o resultado retorna pelas camadas até chegar novamente à interface.

```mermaid
flowchart LR
    UI[Apresentação]
    APP[Aplicação]
    DOM[Domínio]
    DATA[Dados]
    INFRA[Infraestrutura]

    UI --> APP
    APP --> DOM
    DOM --> DATA
    DATA --> INFRA

    INFRA --> DATA
    DATA --> DOM
    DOM --> APP
    APP --> UI
```

A comunicação entre os módulos também deve respeitar essa arquitetura. Um módulo não deve acessar diretamente a infraestrutura de outro módulo. Quando uma funcionalidade precisa de dados ou regras de outra parte do sistema, essa comunicação deve passar pelas camadas adequadas, principalmente pela aplicação, domínio e repositórios.

Por exemplo, o módulo de Desempenho pode usar informações de sessões de estudo concluídas para calcular métricas do estudante. Porém, ele não deve acessar diretamente o banco de dados. Esse acesso deve ser feito por meio da camada de dados.

Exemplo de fluxo:

```text
O estudante conclui uma sessão de estudo.
A interface envia essa ação para a aplicação.
A aplicação chama as regras de domínio da sessão.
O domínio atualiza o status e a duração da sessão.
A camada de dados salva a informação.
O desempenho é atualizado com base nos dados da sessão.
A interface exibe o novo progresso do estudante.
```

## 9. Bibliotecas, Serviços e Sistemas Externos

A arquitetura do Focus utiliza bibliotecas e serviços de apoio para implementar as funcionalidades do sistema.

No aplicativo mobile, o Flutter é usado para construção da interface, Dart como linguagem principal e Provider para gerenciamento de estado. Para armazenamento local, pode ser utilizado SQLite com a biblioteca sqflite, permitindo cache e suporte offline parcial.

Na comunicação remota, o sistema utiliza uma API REST para conectar o aplicativo ao backend. O backend é responsável por operações como autenticação, sincronização de dados, grupos de estudo, metas coletivas e ranking.

O sistema também pode utilizar um serviço externo de notificações push. Esse serviço permite enviar lembretes diretamente ao celular do estudante, mesmo quando o aplicativo não está aberto.

Esses recursos externos não fazem parte das regras centrais do domínio. Eles são tratados como detalhes de infraestrutura e devem ser acessados somente pelas camadas adequadas.

## 10. Padrão Arquitetural Adotado

O padrão arquitetural adotado no Focus é a **arquitetura em camadas**.

Esse padrão separa a aplicação em partes com responsabilidades diferentes: apresentação, aplicação, domínio, dados e infraestrutura. Com isso, a interface não acessa diretamente o banco de dados, o domínio não depende de detalhes técnicos e a infraestrutura fica isolada das regras principais do sistema.

No Focus, essa arquitetura foi adaptada para permitir tanto funcionamento local quanto integração com backend remoto. O aplicativo pode utilizar cache local para melhorar desempenho, enquanto o backend remoto atende funcionalidades que dependem de conta, sincronização, grupos de estudo, metas coletivas e ranking.

Essa escolha também facilita a manutenção e evolução do sistema. Caso uma tecnologia seja trocada, como o banco remoto ou o serviço de notificações, a alteração tende a ficar concentrada na camada de infraestrutura e nos repositórios, reduzindo impacto nas telas e nas regras de domínio.