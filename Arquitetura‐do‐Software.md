# Arquitetura do Software - Focus

## 1. Visão Geral

O Focus é um aplicativo de planejamento e acompanhamento de estudos voltado a melhorar a rotina e a performance do estudante. Ele permite organizar tarefas, planejar sessões de estudo, registrar tempo estudado e acompanhar resultados individuais ou em grupos de estudo.

A proposta do sistema não é apenas funcionar como uma agenda de tarefas. O objetivo é apoiar o estudante em três pontos principais:

- planejamento da rotina de estudos;
- execução e registro das sessões de estudo;
- acompanhamento da performance individual e coletiva.

O estudante pode utilizar o Focus de forma individual ou participar de grupos de estudo vinculados a matérias. Dessa forma, o sistema atende tanto quem deseja organizar a própria rotina quanto quem estuda de forma colaborativa.

### 1.1 Funcionalidades principais

As principais funcionalidades consideradas na arquitetura proposta são:

- organização de matérias estudadas pelo usuário;
- registro de tarefas acadêmicas, como trabalhos, listas, seminários e entregas;
- registro de provas vinculadas às matérias;
- planejamento manual de sessões de estudo;
- cronometragem e registro de sessões realizadas;
- preenchimento de objetivos, observações ou checklist dentro de uma sessão de estudo;
- definição de metas individuais gerais ou por matéria;
- acompanhamento de indicadores de performance, como tempo estudado, frequência, sessões concluídas e tarefas entregues no prazo;
- participação em grupos de estudo vinculados a matérias;
- metas coletivas e ranking gamificado dentro dos grupos;
- lembretes manuais ou automáticos para tarefas, provas e sessões planejadas;
- sincronização de dados entre dispositivos e participantes dos grupos.

### 1.2 Organização top-down

A arquitetura do Focus foi organizada de forma top-down, partindo da aplicação como um todo até seus módulos principais.

```mermaid
flowchart TD
    A[Focus App] --> B[Módulo de Acesso e Perfil]
    A --> C[Módulo Acadêmico]
    A --> D[Módulo de Planejamento]
    A --> E[Módulo de Sessões de Estudo]
    A --> F[Módulo de Desempenho]
    A --> G[Módulo de Grupos de Estudo]
    A --> H[Módulo de Notificações]
    A --> I[Módulo de Persistência e Sincronização]
```

### 1.3 Módulos principais

| Módulo | Responsabilidade |
|---|---|
| Acesso e Perfil | Gerencia conta, autenticação e dados básicos do estudante |
| Acadêmico | Organiza matérias, tarefas acadêmicas e provas |
| Planejamento | Permite planejar sessões de estudo e visualizar a rotina por dia ou semana |
| Sessões de Estudo | Controla sessões cronometradas, registros e checklists de estudo |
| Desempenho | Calcula indicadores individuais de estudo e progresso |
| Grupos de Estudo | Gerencia grupos por matéria, metas coletivas e ranking |
| Notificações | Controla lembretes manuais e automáticos |
| Persistência e Sincronização | Gerencia backend, banco remoto, cache local e sincronização |

### 1.4 Regras de comunicação entre módulos

A comunicação entre os módulos segue uma arquitetura em camadas. A interface não acessa diretamente o banco de dados. As ações do usuário passam pela aplicação, seguem para as regras de domínio e chegam aos repositórios, que cuidam da comunicação com o armazenamento local e remoto.

```mermaid
flowchart TB
    UI[Interface Flutter]
    APP[Aplicação / Provider]
    DOM[Domínio]
    REPO[Repositórios]
    LOCAL[(SQLite Local)]
    API[Backend REST]
    CLOUD[(Banco Remoto)]

    UI --> APP
    APP --> DOM
    DOM --> REPO
    REPO --> LOCAL
    REPO --> API
    API --> CLOUD
```

Regras principais:

- a interface não acessa diretamente o banco de dados;
- a camada de aplicação controla o estado e coordena as ações do usuário;
- o domínio concentra as regras principais do sistema;
- os repositórios isolam o acesso aos dados;
- o SQLite é usado como cache ou armazenamento local;
- o backend remoto é usado para autenticação, sincronização, grupos, metas coletivas e ranking;
- os dados de grupo precisam ser sincronizados entre os participantes.

### 1.5 Bibliotecas e comunicação externa

As principais tecnologias consideradas são:

| Tecnologia | Papel no projeto |
|---|---|
| Flutter | Construção da interface mobile |
| Dart | Linguagem de programação usada no app |
| Provider | Gerenciamento de estado e atualização da interface |
| SQLite | Cache ou armazenamento local no dispositivo |
| sqflite | Biblioteca para acesso ao SQLite no Flutter |
| intl | Formatação de datas e horários |
| Backend REST | Comunicação entre app, usuários e banco remoto |
| Banco remoto | Armazenamento de contas, grupos, metas, ranking e dados sincronizados |

O backend remoto é justificado por requisitos como conta real, uso em múltiplos dispositivos, grupos de estudo, metas coletivas e ranking. Esses dados não podem depender apenas de um banco local no celular, pois precisam ser compartilhados e sincronizados entre diferentes usuários.

## 2. Detalhamento dos Módulos

### 2.1 Módulo de Acesso e Perfil

Esse módulo gerencia a identificação do estudante no sistema.

Principais responsabilidades:

- criar e autenticar a conta do estudante;
- manter dados básicos do perfil;
- permitir acesso aos dados em diferentes dispositivos;
- associar o estudante às suas matérias, grupos e registros de estudo.

Esse módulo é importante porque o Focus possui funcionalidades colaborativas e sincronização. Sem conta real, não seria possível identificar corretamente os participantes de grupos nem recuperar dados em outro dispositivo.

### 2.2 Módulo Acadêmico

Esse módulo organiza a base acadêmica do estudante.

Principais responsabilidades:

- organizar matérias estudadas;
- registrar tarefas acadêmicas vinculadas a uma matéria;
- registrar provas e datas importantes;
- permitir que tarefas, provas e sessões sejam relacionadas ao contexto acadêmico correto.

Neste módulo, tarefa acadêmica representa uma demanda da escola ou universidade, como trabalho, lista, seminário ou entrega. Já prova representa um evento avaliativo com data definida.

### 2.3 Módulo de Planejamento

Esse módulo permite que o estudante organize sua rotina de estudos.

Principais responsabilidades:

- planejar sessões de estudo manualmente;
- associar sessões a matérias;
- opcionalmente relacionar sessões a tarefas acadêmicas;
- visualizar sessões, tarefas e provas por dia ou semana;
- permitir reagendamento de sessões planejadas.

O cronograma, nesse contexto, não é tratado como uma classe central do domínio. Ele funciona como uma visualização do planejamento, exibindo sessões planejadas, provas e tarefas próximas do prazo.

### 2.4 Módulo de Sessões de Estudo

Esse módulo controla a execução dos períodos de estudo.

Principais responsabilidades:

- iniciar, pausar e finalizar sessões de estudo;
- registrar duração real da sessão;
- registrar o status da sessão, como planejada, em andamento, concluída ou cancelada;
- permitir anotações, objetivos ou checklist dentro da sessão;
- associar a sessão a uma matéria;
- permitir sessões individuais ou coletivas.

A sessão de estudo é um conceito central do Focus, pois ela representa tanto o planejamento quanto a execução real do estudo.

### 2.5 Módulo de Desempenho

Esse módulo acompanha a performance do estudante.

Principais responsabilidades:

- calcular tempo total estudado;
- calcular frequência de estudo;
- contar sessões concluídas;
- acompanhar tarefas concluídas e tarefas concluídas no prazo;
- comparar metas planejadas com resultados obtidos;
- exibir evolução individual por período.

As métricas de desempenho permitem que o estudante acompanhe se está mantendo uma rotina consistente de estudo.

### 2.6 Módulo de Grupos de Estudo

Esse módulo permite o uso coletivo do Focus.

Principais responsabilidades:

- criar grupos de estudo vinculados a matérias;
- permitir entrada em grupos por convite ou código;
- registrar sessões coletivas;
- acompanhar metas coletivas;
- gerar ranking gamificado dos participantes;
- sincronizar dados entre membros do grupo.

O grupo de estudo é vinculado a uma matéria para manter o contexto acadêmico claro. Por exemplo, um grupo pode ser criado para Banco de Dados, Cálculo ou Estrutura de Dados.

### 2.7 Módulo de Notificações

Esse módulo controla os lembretes do sistema.

Principais responsabilidades:

- criar lembretes manuais definidos pelo estudante;
- gerar lembretes automáticos com base em regras internas;
- alertar sobre tarefas próximas do prazo;
- alertar sobre provas;
- alertar sobre sessões de estudo planejadas;
- alertar sobre metas individuais ou coletivas.

Exemplos de lembretes automáticos:

- lembrar uma sessão de estudo 30 minutos antes;
- lembrar uma prova alguns dias antes;
- lembrar uma tarefa próxima do prazo.

### 2.8 Módulo de Persistência e Sincronização

Esse módulo gerencia o armazenamento dos dados.

Principais responsabilidades:

- salvar dados locais no dispositivo;
- sincronizar dados com o backend;
- recuperar dados do estudante em outro dispositivo;
- armazenar informações compartilhadas de grupos;
- manter dados de metas, ranking e sessões coletivas atualizados.

O SQLite pode ser usado como cache local ou armazenamento offline parcial. O backend remoto é necessário para funcionalidades que envolvem múltiplos usuários, como grupos, metas coletivas e ranking.

## 3. Modelo de Domínio

O modelo de domínio representa as principais classes do sistema. Diferente dos módulos, que agrupam responsabilidades funcionais, as classes representam conceitos importantes do domínio do Focus.

### 3.1 Diagrama de classes

```mermaid
classDiagram
    class Estudante {
      +int id
      +String nome
      +String email
      +String curso
      +criarSessaoEstudo()
      +acompanharDesempenho()
      +participarGrupo()
    }

    class Materia {
      +int id
      +String nome
      +String descricao
      +String cor
      +listarTarefas()
      +listarSessoes()
      +listarProvas()
    }

    class TarefaAcademica {
      +int id
      +String titulo
      +String descricao
      +DateTime prazo
      +String prioridade
      +String status
      +marcarComoConcluida()
      +alterarPrazo()
      +verificarAtraso()
    }

    class Prova {
      +int id
      +String titulo
      +DateTime data
      +String conteudo
      +adicionarLembrete()
      +alterarData()
    }

    class SessaoEstudo {
      +int id
      +DateTime inicioPrevisto
      +DateTime fimPrevisto
      +DateTime inicioReal
      +DateTime fimReal
      +String status
      +String tipo
      +String observacoes
      +iniciar()
      +finalizar()
      +reagendar()
      +calcularDuracao()
    }

    class MetaEstudo {
      +int id
      +String tipo
      +String periodo
      +int valorAlvo
      +int valorAtual
      +verificarProgresso()
      +marcarComoAtingida()
    }

    class GrupoEstudo {
      +int id
      +String nome
      +String codigoConvite
      +criarSessaoColetiva()
      +definirMetaColetiva()
      +gerarRanking()
    }

    class MetaGrupo {
      +int id
      +String tipo
      +String periodo
      +int valorAlvo
      +int valorAtual
      +verificarProgresso()
    }

    class ParticipacaoSessao {
      +int id
      +int tempoParticipacaoMin
      +bool confirmada
      +registrarParticipacao()
    }

    class RankingGrupo {
      +int id
      +String periodo
      +calcularPontuacao()
      +listarParticipantes()
    }

    class Lembrete {
      +int id
      +String mensagem
      +DateTime dataHora
      +String tipo
      +bool automatico
      +bool ativo
      +ativar()
      +desativar()
      +reagendar()
    }

    Estudante "1" --> "*" Materia
    Materia "1" --> "*" TarefaAcademica
    Materia "1" --> "*" Prova
    Materia "1" --> "*" SessaoEstudo

    Estudante "1" --> "*" SessaoEstudo
    Estudante "1" --> "*" MetaEstudo

    GrupoEstudo "*" --> "1" Materia
    GrupoEstudo "1" --> "*" SessaoEstudo
    GrupoEstudo "1" --> "*" MetaGrupo
    GrupoEstudo "1" --> "1" RankingGrupo

    SessaoEstudo "1" --> "*" ParticipacaoSessao
    Estudante "1" --> "*" ParticipacaoSessao

    TarefaAcademica "1" --> "*" Lembrete
    Prova "1" --> "*" Lembrete
    SessaoEstudo "1" --> "*" Lembrete
```

### 3.2 Explicação das principais classes

- **Estudante** representa o usuário do sistema.
- **Materia** organiza o contexto acadêmico das tarefas, provas e sessões.
- **TarefaAcademica** representa demandas com prazo, como trabalhos e listas.
- **Prova** representa avaliações com data definida.
- **SessaoEstudo** representa um período planejado ou realizado de estudo.
- **MetaEstudo** representa metas individuais, gerais ou por matéria.
- **GrupoEstudo** representa grupos vinculados a matérias.
- **MetaGrupo** representa metas coletivas do grupo.
- **ParticipacaoSessao** registra a participação de estudantes em sessões coletivas.
- **RankingGrupo** calcula a classificação dos membros do grupo.
- **Lembrete** representa alertas manuais ou automáticos.

## 4. Fluxos Principais

### 4.1 Fluxo de estudo individual

```mermaid
flowchart TD
    A([Início]) --> B[Selecionar matéria]
    B --> C[Planejar sessão de estudo]
    C --> D[Definir data, horário e objetivo]
    D --> E{Deseja lembrete?}
    E -- Sim --> F[Criar lembrete]
    E -- Não --> G[Salvar sessão]
    F --> G
    G --> H[Iniciar sessão no horário planejado]
    H --> I[Registrar tempo e observações]
    I --> J[Atualizar desempenho]
    J --> K([Fim])
```

### 4.2 Fluxo de acompanhamento de desempenho

```mermaid
flowchart TD
    A([Início]) --> B[Registrar sessão concluída]
    B --> C[Atualizar tempo estudado]
    C --> D[Atualizar frequência]
    D --> E[Comparar com metas]
    E --> F{Meta atingida?}
    F -- Sim --> G[Marcar progresso positivo]
    F -- Não --> H[Exibir pendência]
    G --> I[Atualizar painel de desempenho]
    H --> I
    I --> J([Fim])
```

### 4.3 Fluxo de grupo de estudo

```mermaid
flowchart TD
    A([Início]) --> B[Entrar em grupo por matéria]
    B --> C[Visualizar sessões coletivas]
    C --> D[Participar de sessão]
    D --> E[Registrar participação]
    E --> F[Atualizar meta coletiva]
    F --> G[Atualizar ranking]
    G --> H([Fim])
```

## 5. Diagrama de Implantação

O diagrama de implantação mostra onde cada parte do sistema roda fisicamente.

```mermaid
flowchart LR
    subgraph Celular[Dispositivo do Estudante]
        UI[Interface Flutter]
        APP[Aplicação / Provider]
        DOMAIN[Domínio local]
        REPO[Repositórios]
        CACHE[(SQLite Local / Cache)]
    end

    subgraph Servidor[Servidor Remoto]
        API[Backend REST]
        AUTH[Serviço de Autenticação]
        SERVICES[Serviços de Domínio]
        REMOTEDB[(Banco Remoto)]
    end

    subgraph Externo[Serviços Externos]
        PUSH[Serviço de Notificações Push]
    end

    UI --> APP
    APP --> DOMAIN
    DOMAIN --> REPO
    REPO --> CACHE
    REPO <--> API

    API --> AUTH
    API --> SERVICES
    SERVICES --> REMOTEDB
    SERVICES --> PUSH
    PUSH --> UI
```

### 5.1 Mapeamento físico das camadas

| Parte | Onde roda | Responsabilidade |
|---|---|---|
| Interface Flutter | Celular do estudante | Exibir telas e receber ações do usuário |
| Provider / Aplicação | Celular do estudante | Controlar estado e coordenar ações da interface |
| Domínio local | Celular do estudante | Executar regras simples de validação e manipulação local |
| Repositórios | Celular do estudante | Decidir se busca/salva dados localmente ou no backend |
| SQLite local | Celular do estudante | Cache, armazenamento temporário e suporte offline parcial |
| Backend REST | Servidor remoto | Expor serviços para autenticação, sincronização e grupos |
| Serviços de domínio | Servidor remoto | Processar regras de grupo, metas coletivas e ranking |
| Banco remoto | Servidor remoto | Armazenar contas, grupos, sessões sincronizadas, metas e ranking |
| Notificações push | Serviço externo | Enviar alertas para o estudante |

### 5.2 Justificativa da implantação

O uso de backend remoto é necessário porque o Focus possui funcionalidades que dependem de dados compartilhados entre usuários, como grupos de estudo, metas coletivas e ranking. Além disso, a conta real permite sincronização entre dispositivos e recuperação dos dados do estudante.

O SQLite local pode ser usado para cache e suporte offline parcial, permitindo que algumas informações sejam consultadas ou registradas temporariamente mesmo sem conexão. Quando houver conexão, os dados são sincronizados com o backend.

## 6. Definição Tecnológica

| Tecnologia | Justificativa |
|---|---|
| Flutter | Permite criar a interface mobile do aplicativo com uma única base de código |
| Dart | Linguagem usada pelo Flutter para implementar a lógica do app |
| Provider | Gerencia estado da aplicação e atualização da interface |
| SQLite | Armazena dados locais e cache no dispositivo |
| sqflite | Permite o acesso ao SQLite dentro do Flutter |
| intl | Facilita formatação de datas e horários |
| Backend REST | Permite comunicação entre app, banco remoto e usuários |
| Banco remoto | Armazena dados sincronizados, grupos, metas e ranking |
| Serviço de notificações push | Permite envio de lembretes e alertas ao estudante |

## 7. Padrões Arquiteturais e de Projeto

### 7.1 Arquitetura em camadas

O sistema utiliza arquitetura em camadas para separar interface, aplicação, domínio, dados e infraestrutura. Essa separação evita que regras de negócio, telas e persistência fiquem misturadas.

### 7.2 Repository

O padrão Repository é utilizado para isolar o acesso aos dados. Assim, a aplicação não precisa saber se os dados vêm do SQLite local ou do backend remoto.

### 7.3 Observer / Provider

O Provider atua como mecanismo de gerenciamento de estado. Quando uma informação muda, como uma sessão concluída ou uma meta atualizada, a interface é notificada e atualizada.

## 8. Conclusão

A arquitetura proposta para o Focus busca atender a um sistema de planejamento e acompanhamento de estudos com uso individual e colaborativo.

A separação em módulos evita misturar responsabilidades. A arquitetura em camadas organiza o código e facilita manutenção. O backend remoto é justificado pelas funcionalidades de conta, sincronização, grupos de estudo, metas coletivas e ranking. O SQLite local permanece útil como cache e apoio ao uso offline parcial.

## 9. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito