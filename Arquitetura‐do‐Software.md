# Arquitetura do Software - Focus

## 1. Visão Geral

O Focus surge a partir de um problema bem comum na vida acadêmica: cada informação acaba ficando em um lugar diferente. Tarefas, horários, lembretes e planejamento acabam dispersos em vários aplicativos.

A proposta do sistema é centralizar tudo em um único app mobile, ajudando o estudante a se organizar melhor, manter o foco e acompanhar o próprio desempenho.

### 1.1 Arquitetura em camadas

A estrutura do app foi separada em camadas para deixar o código mais organizado:

Padrão arquitetural adotado: arquitetura em camadas.

Adaptação feita no Focus: como o MVP é local, todas as camadas rodam no próprio app mobile. Mesmo assim, cada uma tem um papel bem definido para não misturar responsabilidades.

Visão top-down adotada: Focus App -> camadas -> módulos de domínio (Usuário, Tarefas, Cronograma, Sessões, Lembretes, Desempenho e Disciplinas).

- Apresentação (UI): telas Flutter, componentes visuais e interação com o usuário.
- Aplicação (estado e controle): organiza o fluxo da interface, controla estado com Provider e coordena as ações da tela.
- Domínio (regras de negócio): concentra regras do sistema, como lógica de tarefas, cronograma, pomodoro, lembretes e progresso.
- Dados (repositórios): fornece acesso aos dados de forma padronizada, sem expor detalhes do banco para as camadas de cima.
- Infraestrutura (SQLite): implementa a persistência local usando sqflite sobre o banco SQLite.

Essa separação deixa o código mais previsível, facilita manutenção e prepara o projeto para evoluir depois (ex.: backend remoto).

### 1.2 Como os módulos se comunicam

Fluxo básico:

1. A tela recebe ação do usuário
2. A camada de aplicação (Provider e controle) atualiza estado e decide qual ação executar
3. A camada de domínio aplica as regras de negócio
4. A camada de dados (repositórios) faz leitura e escrita
5. A infraestrutura persiste no SQLite e o resultado retorna até a UI

Esse fluxo ajuda a manter o código mais organizado e facilita futuras alterações no sistema.

Regras de comunicação entre módulos (visão top-down):

- A UI não chama banco diretamente; toda ação passa pela camada de aplicação.
- A camada de aplicação orquestra os módulos de domínio (Tarefas, Cronograma, Sessões, Lembretes, Desempenho e Disciplinas).
- Comunicação entre módulos de domínio acontece por regra de negócio, sem dependência direta da infraestrutura.
- Cada módulo usa seu repositório para persistência, mantendo isolamento de responsabilidades.
- Comunicação com sistema externo fica desacoplada e opcional (sincronização futura com backend).
- Quando houver integração externa, ela é acionada pela camada de aplicação, e não diretamente pela UI ou pelo banco.

### 1.3 Bibliotecas de terceiros e comunicação externa

Bibliotecas principais usadas no app:

- Flutter e Dart para interface e lógica do app mobile
- Provider para gerenciamento de estado e notificação de mudanças na UI
- sqflite para persistência local em SQLite
- intl para formatação de datas/horários

Comunicação com outros sistemas:

- No MVP atual, o app funciona sem comunicação obrigatória com sistemas externos
- A arquitetura já deixa previsto um backend REST futuro para sincronização entre dispositivos

## 2. Organização dos Módulos

| Módulo | Papel no sistema |
|---|---|
| Usuário | Guarda dados básicos do estudante e preferências |
| Tarefas | Cria, edita, prioriza e acompanha tarefas acadêmicas |
| Cronograma | Monta agenda de estudo e ajusta planejamento |
| Sessões de Estudo (Pomodoro) | Controla tempo de foco, pausas e ciclos |
| Lembretes | Dispara alertas de tarefas, provas e revisões |
| Desempenho | Mostra histórico de estudo e indicadores |
| Disciplinas | Organiza matérias, pré-requisitos e revisões |

## 3. Detalhamento dos Módulos

### 3.1 Tarefas

O módulo de tarefas é o centro da organização diária.

Funcionalidades principais:

- Cadastro de tarefas com título, prazo e prioridade
- Mudança de status (pendente, em andamento, concluída)
- Filtro por disciplina e prazo
- Base para alertas e para o cronograma

### 3.2 Cronograma

O cronograma transforma as tarefas em um plano de estudo real.

Funcionalidades principais:

- Distribuição de tarefas por dia/semana
- Ajuste quando aparece nova tarefa ou muda prazo
- Visualização da agenda de atividades
- Apoio para ciclos de revisão

### 3.3 Sessões de Estudo (Pomodoro)

Esse módulo cuida da parte de foco.

Funcionalidades principais:

- Temporizador pomodoro (foco + pausa)
- Registro de sessões concluídas
- Associação da sessão com disciplina
- Envio de dados para desempenho

### 3.4 Usuário

Esse módulo concentra os dados do estudante e suas preferências de uso.

Funcionalidades principais:

- Cadastro/edição de informações básicas (nome, curso, semestre)
- Configurações de rotina de estudo (duração de ciclo, metas)
- Preferências de notificação

### 3.5 Lembretes

Esse módulo garante que prazos importantes não passem batidos.

Funcionalidades principais:

- Alertas de tarefas próximas do vencimento
- Lembretes de prova e revisão
- Agendamento de notificações com base no cronograma

### 3.6 Desempenho

Aqui fica a parte de acompanhamento da evolução do estudante.

Funcionalidades principais:

- Histórico de sessões de estudo
- Consolidação de minutos estudados por disciplina
- Indicadores de progresso por período

### 3.7 Disciplinas

Esse módulo organiza a estrutura acadêmica para apoiar o planejamento.

Funcionalidades principais:

- Cadastro e organização das matérias
- Visualização de pré-requisitos e fluxo de disciplinas
- Suporte aos ciclos de revisão por matéria

## 4. Diagramas

### 4.1 Diagrama top-down (módulos, camadas e comunicação)

```mermaid
flowchart TD
  APP[Focus App]

  subgraph S1[Apresentacao]
    UI[UI Flutter]
  end

  subgraph S2[Aplicacao]
    ORQ[Orquestracao e Estado Provider]
  end

  subgraph S3[Dominio]
    M1[Usuario]
    M2[Tarefas]
    M3[Cronograma]
    M4[Sessoes de Estudo]
    M5[Lembretes]
    M6[Desempenho]
    M7[Disciplinas]
  end

  subgraph S4[Dados]
    R1[Repositorio Usuario]
    R2[Repositorio Tarefas]
    R3[Repositorio Cronograma]
    R4[Repositorio Sessoes]
    R5[Repositorio Lembretes]
    R6[Repositorio Desempenho]
    R7[Repositorio Disciplinas]
  end

  subgraph S5[Infraestrutura]
    SQF[sqflite]
    DB[(SQLite)]
    INTL[intl]
  end

  subgraph S6[Externo Futuro]
    API[Backend REST]
  end

  APP --> UI
  UI --> ORQ

  ORQ --> M1
  ORQ --> M2
  ORQ --> M3
  ORQ --> M4
  ORQ --> M5
  ORQ --> M6
  ORQ --> M7

  M2 --> M3
  M2 --> M5
  M4 --> M6
  M7 --> M3
  M7 --> M5

  M1 --> R1
  M2 --> R2
  M3 --> R3
  M4 --> R4
  M5 --> R5
  M6 --> R6
  M7 --> R7

  R1 --> SQF
  R2 --> SQF
  R3 --> SQF
  R4 --> SQF
  R5 --> SQF
  R6 --> SQF
  R7 --> SQF

  SQF --> DB
  INTL -. formatacao de datas .-> ORQ
  ORQ -. sincronizacao opcional .-> API
```

### 4.2 Diagrama de classes (entidades principais)

```mermaid
classDiagram
    class Usuario {
      +int id
      +String nome
      +String curso
      +int semestreAtual
    }

    class Disciplina {
      +int id
      +String nome
      +String codigo
      +int periodo
    }

    class Tarefa {
      +int id
      +String titulo
      +DateTime prazo
      +String status
      +int prioridade
      +int disciplinaId
    }

    class CronogramaItem {
      +int id
      +DateTime inicio
      +DateTime fim
      +String tipo
      +int disciplinaId
    }

    class SessaoEstudo {
      +int id
      +int disciplinaId
      +int duracaoMin
      +int ciclos
      +DateTime data
    }

    class Lembrete {
      +int id
      +String mensagem
      +DateTime dataHora
      +String tipo
      +bool ativo
    }

    class Progresso {
      +int id
      +int disciplinaId
      +int minutosEstudo
      +int tarefasConcluidas
      +DateTime data
    }

    Usuario "1" --> "*" Tarefa
    Disciplina "1" --> "*" Tarefa
    Disciplina "1" --> "*" SessaoEstudo
    Disciplina "1" --> "*" Progresso
    Tarefa --> Lembrete
    CronogramaItem --> Disciplina
```

### 4.3 Diagrama de sequência (sessão de estudo)

```mermaid
sequenceDiagram
    actor Estudante
    participant Tela as TelaSessao
    participant Provider as SessaoProvider
    participant Servico as PomodoroService
    participant RepoSessao as SessaoRepository
    participant RepoProg as DesempenhoRepository

    Estudante->>Tela: Iniciar sessão
    Tela->>Provider: startSession(disciplina)
    Provider->>Servico: iniciarPomodoro()

    loop A cada ciclo concluído
        Servico-->>Provider: cicloConcluido(minutos)
        Provider->>RepoSessao: salvarSessao(...)
        Provider->>RepoProg: salvarProgresso(...)
    end

    Provider-->>Tela: atualizar histórico e métricas
```

## 5. Padrões de Projeto

### 5.1 Singleton (banco de dados)

A conexão com SQLite fica em uma única instância (ex: DatabaseSingleton). Isso evita abrir várias conexões sem necessidade e deixa o acesso mais seguro no app inteiro.

Cenário no Focus: quando qualquer módulo (tarefas, cronograma, desempenho) precisa salvar ou ler dados, todos passam pela mesma instância de banco.

### 5.2 Factory (criação de entidades)

A criação de objetos como Tarefa, Disciplina e Sessão pode ficar em uma fábrica (EntityFactory). Isso ajuda a manter um padrão na criação dos objetos e evita repetir a mesma lógica em vários pontos do código.

Cenário no Focus: ao criar uma nova tarefa ou sessão de estudo, a factory aplica valores padrão (status inicial, timestamps, campos obrigatórios) antes de persistir.

### 5.3 Repository (acesso a dados)

Os repositórios fazem a ponte entre regra de negócio e banco. Assim, a UI não precisa saber como o dado foi salvo. Isso facilita mudanças futuras, como trocar a persistência local por uma integração com backend.

Cenário no Focus: o Provider de tarefas chama o TarefaRepository para listar, salvar e atualizar tarefas, sem conhecer detalhes de SQLite.

## 6. Diagrama de Implantação

### 6.1 Estrutura atual (MVP) e evolução futura

```mermaid
flowchart LR
    subgraph Celular[Dispositivo Mobile]
        APP[App Focus - Flutter]
        DB[(SQLite local)]
    end

    APP --> DB

    subgraph Futuro[Possível evolução]
        API[Backend API]
        CLOUD[(Banco em nuvem)]
    end

    APP -. sincronização futura .-> API
    API --> CLOUD
```

### 6.2 Explicação

Hoje o app funciona 100% local no celular, o que atende bem ao MVP. Com isso, mesmo sem internet o estudante continua usando tarefas, cronograma, pomodoro e histórico.

No futuro, dá para acoplar backend para sincronizar dados entre dispositivos, sem precisar reescrever toda a estrutura.

Relação com requisitos não funcionais:

- disponibilidade: uso offline no dia a dia acadêmico
- desempenho: leitura e escrita local com baixa latência
- simplicidade de implantação: sem dependência de infraestrutura externa no MVP
- evolutividade: arquitetura preparada para incluir API e banco em nuvem depois

## 7. Definição Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| UI | Flutter | Interface mobile única para Android/iOS |
| Linguagem | Dart | Linguagem nativa do Flutter, boa produtividade |
| Estado/serviços | Provider | Simples de usar e suficiente para o MVP |
| Persistência | SQLite | Banco local leve e funcional para offline |
| Acesso ao banco | sqflite | Biblioteca consolidada para SQLite no Flutter |
| Datas e formatação | intl | Facilita formatação de data/hora e localização |

## 8. Conclusão

A arquitetura proposta atende bem ao objetivo do Focus, pois organiza o sistema em partes bem definidas e facilita a manutenção.

Além disso, mesmo sendo um MVP local, o sistema já foi pensado para evoluir no futuro, permitindo integração com um backend sem grandes mudanças na estrutura atual.

## 9. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito

## 10. Link final

https://github.com/ES2-UFPI/Focus/wiki/Arquitetura-do-Software
