# Arquitetura do Software - Focus

## 1. Visão Geral

O Focus surge a partir de um problema comum na vida acadêmica: tarefas, horários, lembretes e planejamento muitas vezes ficam espalhados em vários aplicativos ou anotações.

A proposta do sistema é centralizar essas informações em um único app mobile, ajudando o estudante a organizar matérias, tarefas, sessões de estudo, lembretes e cronograma.

### 1.1 Funcionalidades do MVP

Para o MVP, o Focus foi pensado como um aplicativo simples e funcional, voltado para organização acadêmica e foco nos estudos.

Funcionalidades principais:

- **Cadastro do estudante**: registro de dados básicos, como nome, e-mail, curso, semestre atual, meta diária de estudo e turno preferido.
- **Cadastro de matérias**: organização das tarefas e sessões de estudo por matéria ou assunto.
- **Gerenciamento de tarefas**: criação, edição, priorização, alteração de prazo e conclusão de tarefas.
- **Sessões de estudo**: controle de períodos de foco, duração e ciclos de estudo.
- **Cronograma**: visualização global das tarefas e sessões planejadas, com filtros e alterações pontuais.
- **Lembretes**: alertas relacionados a tarefas e atividades importantes.

Funcionalidades previstas para evolução futura:

- Sincronização com backend remoto
- Uso da mesma conta em mais de um dispositivo
- Relatórios mais detalhados de estudo
- Notificações mais avançadas

### 1.2 Fluxos básicos de uso do app

Os fluxos abaixo representam situações comuns de uso do Focus pelo estudante. A ideia é mostrar, de forma simples, como o usuário interage com as principais funcionalidades do aplicativo.

#### Fluxo básico: organização inicial

```mermaid
flowchart TD
    A([Início]) --> B[Abrir o app]
    B --> C{Possui cadastro?}

    C -- Não --> D[Cadastrar estudante]
    D --> E[Informar dados básicos]
    E --> F[Definir meta e turno preferido]

    C -- Sim --> G[Acessar tela inicial]
    F --> G

    G --> H{Deseja cadastrar matéria?}
    H -- Sim --> I[Cadastrar matéria]
    H -- Não --> J[Usar app]

    I --> J
    J --> K([Fim])
```

#### Fluxo básico: criação de tarefa dentro de uma matéria

```mermaid
flowchart TD
    A([Início]) --> B[Acessar matérias]
    B --> C{Matéria cadastrada?}

    C -- Não --> D[Cadastrar matéria]
    D --> E[Selecionar matéria]

    C -- Sim --> E[Selecionar matéria]

    E --> F[Criar tarefa]
    F --> G[Informar título, prazo e prioridade]
    G --> H[Salvar tarefa na matéria]

    H --> I{Adicionar lembrete?}
    I -- Sim --> J[Definir data e horário]
    J --> K[Salvar lembrete]

    I -- Não --> L{Adicionar ao cronograma?}
    K --> L

    L -- Sim --> M[Definir data e horário]
    M --> N[Exibir no cronograma]

    L -- Não --> O[Manter apenas na matéria]
    N --> P([Fim])
    O --> P
```

#### Fluxo básico: visualização global no cronograma

```mermaid
flowchart TD
    A([Início]) --> B[Acessar cronograma]
    B --> C[Visualizar tarefas e sessões]
    C --> D{Aplicar filtro?}

    D -- Tarefas --> E[Mostrar tarefas]
    D -- Sessões --> F[Mostrar sessões]
    D -- Ambos --> G[Mostrar tudo]
    D -- Não --> G

    E --> H{Alterar atividade?}
    F --> H
    G --> H

    H -- Não --> I([Fim])
    H -- Sim --> J[Selecionar atividade]

    J --> K{Ação}
    K -- Reagendar --> L[Alterar data ou horário]
    K -- Concluir --> M[Marcar como concluída]
    K -- Remover --> N[Remover do cronograma]

    L --> O[Atualizar cronograma]
    M --> O
    N --> O
    O --> I
```

#### Fluxo básico: sessão de estudo

```mermaid
flowchart TD
    A([Início]) --> B[Acessar sessão de estudo]
    B --> C{Associar a uma matéria?}

    C -- Sim --> D[Selecionar matéria]
    C -- Não --> E[Iniciar sessão livre]

    D --> F[Iniciar sessão]
    E --> F

    F --> G[Contador em andamento]
    G --> H{Ciclo concluído?}

    H -- Não --> G
    H -- Sim --> I[Registrar ciclo]

    I --> J{Continuar estudando?}
    J -- Sim --> G
    J -- Não --> K[Finalizar sessão]

    K --> L[Salvar duração e ciclos]
    L --> M([Fim])
```

Esses fluxos representam a usabilidade básica do Focus. A organização principal parte das matérias, pois é dentro delas que o estudante acompanha tarefas e sessões de estudo. O cronograma funciona como uma visão global do planejamento, permitindo visualizar tarefas e sessões em um calendário, aplicar filtros e realizar alterações pontuais.

### 1.3 Arquitetura em camadas

O Focus utiliza uma arquitetura em camadas para separar responsabilidades e deixar o código mais organizado.

Como o MVP funciona localmente, todas as camadas rodam dentro do próprio app mobile. Mesmo assim, cada uma possui um papel específico.

Visão top-down adotada:

Focus App -> camadas -> módulos de domínio  
(Estudante, Matérias, Tarefas, Cronograma, Atividades do Cronograma, Sessões de Estudo e Lembretes)

Camadas principais:

- **Apresentação (UI)**: telas Flutter, componentes visuais e interação com o usuário.
- **Aplicação (estado e controle)**: coordena as ações da interface e controla estado com Provider.
- **Domínio (regras de negócio)**: concentra as regras de tarefas, matérias, cronograma, sessões de estudo e lembretes.
- **Dados (repositórios)**: fornece acesso aos dados sem expor detalhes do banco para as camadas superiores.
- **Infraestrutura (SQLite)**: implementa a persistência local usando SQLite por meio da biblioteca sqflite.

#### Diagrama de camadas

```mermaid
flowchart TB
  VIEW[Apresentação - UI]
  APP[Aplicação - Provider]
  BIZ[Domínio - Regras de negócio]
  DATA[Dados - Repositórios]
  INFRA[Infraestrutura - SQLite]

  VIEW --> APP
  APP --> BIZ
  BIZ --> DATA
  DATA --> INFRA
  INFRA --> DATA
  DATA --> BIZ
  BIZ --> APP
  APP --> VIEW
```

Fluxo básico entre as camadas:

1. O estudante realiza uma ação na interface
2. A camada de aplicação recebe a ação e atualiza o estado
3. A camada de domínio aplica as regras necessárias
4. A camada de dados acessa ou salva informações
5. O SQLite armazena os dados localmente
6. A interface é atualizada para o usuário

Regras de comunicação:

- A interface não acessa o banco diretamente.
- As ações passam pela camada de aplicação.
- As regras principais ficam na camada de domínio.
- Os repositórios fazem a ponte com o banco de dados.
- A integração com backend fica prevista apenas como evolução futura.

### 1.4 Tecnologias utilizadas

As tecnologias escolhidas foram pensadas para um MVP mobile simples, funcional e com armazenamento local.

| Tecnologia | Papel no projeto |
|---|---|
| Flutter | Framework usado para criar a interface mobile do app |
| Dart | Linguagem usada para implementar a lógica do aplicativo |
| Provider | Gerenciamento de estado e atualização da interface |
| SQLite | Banco de dados local usado para salvar as informações no celular |
| sqflite | Biblioteca que permite o Flutter acessar o SQLite |
| intl | Biblioteca usada para formatar datas e horários |

No MVP atual, o Focus não depende de comunicação obrigatória com sistemas externos. Os dados são armazenados localmente no dispositivo. A arquitetura, porém, permite uma futura integração com backend REST para sincronização entre dispositivos.

## 2. Organização dos Módulos

| Módulo | Papel no sistema |
|---|---|
| Estudante | Guarda dados básicos e preferências simples de estudo |
| Matérias | Organiza tarefas e sessões de estudo por assunto |
| Tarefas | Controla atividades acadêmicas com prazo e prioridade |
| Cronograma | Exibe tarefas e sessões em uma visão global |
| Atividades do Cronograma | Representa cada item exibido no cronograma |
| Sessões de Estudo | Registra períodos de foco e ciclos de estudo |
| Lembretes | Alerta o estudante sobre tarefas e atividades importantes |

### 2.1 Diagrama de classes

```mermaid
classDiagram
    class Estudante {
      +int id
      +String nome
      +String email
      +String curso
      +int semestreAtual
      +int metaDiariaEstudoMin
      +String turnoPreferido
      +cadastrarMateria()
      +iniciarSessaoEstudo()
      +visualizarCronograma()
    }

    class Materia {
      +int id
      +String nome
      +String professor
      +String cor
      +int cargaHorariaSemanal
      +adicionarTarefa()
      +listarTarefas()
      +calcularTempoEstudado()
    }

    class Tarefa {
      +int id
      +String titulo
      +String descricao
      +DateTime prazo
      +String status
      +int prioridade
      +marcarComoConcluida()
      +alterarPrazo()
      +verificarAtraso()
    }

    class Cronograma {
      +int id
      +DateTime dataInicio
      +DateTime dataFim
      +String tipoVisualizacao
      +listarAtividades()
      +filtrarAtividades()
      +atualizarAtividade()
    }

    class AtividadeCronograma {
      +int id
      +String titulo
      +DateTime inicio
      +DateTime fim
      +String tipo
      +String status
      +reagendar()
      +marcarComoConcluida()
      +calcularDuracao()
    }

    class SessaoEstudo {
      +int id
      +DateTime data
      +int duracaoMin
      +int ciclos
      +String status
      +iniciarSessao()
      +finalizarSessao()
      +registrarCiclo()
    }

    class Lembrete {
      +int id
      +String mensagem
      +DateTime dataHora
      +String tipo
      +bool ativo
      +ativar()
      +desativar()
      +reagendar()
    }

    Estudante "1" --> "*" Materia
    Estudante "1" --> "1" Cronograma

    Materia "1" --> "*" Tarefa
    Materia "1" --> "*" SessaoEstudo

    Cronograma "1" --> "*" AtividadeCronograma

    AtividadeCronograma "0..1" --> "1" Tarefa
    AtividadeCronograma "0..1" --> "1" Materia
    AtividadeCronograma "0..1" --> "1" SessaoEstudo

    Tarefa "1" --> "0..*" Lembrete
```

O diagrama representa as principais entidades do Focus. O estudante organiza sua rotina por matérias. Dentro de cada matéria, podem existir tarefas e sessões de estudo. O cronograma reúne essas informações em uma visão global, permitindo visualizar e alterar atividades planejadas. Os lembretes ficam associados principalmente às tarefas.

## 3. Detalhamento dos Módulos

### 3.1 Estudante

Representa o usuário principal do aplicativo.

Principais responsabilidades:

- Armazenar dados básicos, como nome, e-mail, curso e semestre
- Guardar preferências simples, como meta diária e turno preferido
- Acessar matérias, sessões de estudo e cronograma

### 3.2 Matérias

Organiza as atividades acadêmicas por assunto ou disciplina.

Principais responsabilidades:

- Cadastrar matérias estudadas pelo estudante
- Agrupar tarefas relacionadas a cada matéria
- Associar sessões de estudo a uma matéria

### 3.3 Tarefas

Controla as atividades acadêmicas que o estudante precisa realizar.

Principais responsabilidades:

- Criar tarefas com título, descrição, prazo e prioridade
- Alterar status, prazo e prioridade
- Vincular tarefas a lembretes e ao cronograma

### 3.4 Cronograma

Funciona como uma visão global do planejamento do estudante.

Principais responsabilidades:

- Exibir tarefas e sessões planejadas
- Permitir filtros por tipo de atividade
- Permitir alterações pontuais, como reagendar, concluir ou remover uma atividade

### 3.5 Atividades do Cronograma

Representa cada item exibido dentro do cronograma.

Principais responsabilidades:

- Representar uma tarefa, sessão ou estudo planejado
- Guardar data, horário, tipo e status da atividade
- Permitir reagendamento ou conclusão da atividade

### 3.6 Sessões de Estudo

Representa os períodos de foco realizados pelo estudante.

Principais responsabilidades:

- Iniciar e finalizar sessões de estudo
- Registrar duração e ciclos concluídos
- Associar a sessão a uma matéria

### 3.7 Lembretes

Ajuda o estudante a não esquecer tarefas e atividades importantes.

Principais responsabilidades:

- Criar alertas com mensagem, data e horário
- Ativar, desativar ou reagendar lembretes
- Associar lembretes a tarefas

## 4. Diagrama de Implantação

### 4.1 Estrutura atual e evolução futura

```mermaid
flowchart LR
    subgraph Celular[Dispositivo Mobile]
        APP[App Focus - Flutter]
        DB[(SQLite local)]
    end

    APP --> DB

    subgraph Futuro[Evolução futura]
        API[Backend REST]
        CLOUD[(Banco em nuvem)]
    end

    APP -. sincronização futura .-> API
    API --> CLOUD
```

### 4.2 Explicação

No MVP, o Focus funciona localmente no celular. Isso permite que o estudante use tarefas, matérias, cronograma, sessões de estudo e lembretes mesmo sem internet.

A persistência local com SQLite favorece baixa latência, simplicidade de implantação e funcionamento offline.

No futuro, a arquitetura permite adicionar um backend REST para sincronizar os dados entre dispositivos, sem mudar completamente a estrutura do aplicativo.

## 5. Conclusão

A arquitetura proposta atende ao objetivo do Focus por organizar o sistema em partes simples e bem definidas.

A separação em camadas facilita a manutenção do código, enquanto o uso de armazenamento local torna o MVP mais simples e funcional. Além disso, a estrutura permite evolução futura, como sincronização com backend e recursos mais avançados de acompanhamento.

## 6. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito