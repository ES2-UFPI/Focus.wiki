# Arquitetura do Software - Focus

## 1. Visao Geral

O Focus foi pensado para resolver um problema bem comum da vida academica: cada coisa fica em um lugar diferente. A tarefa fica num app, o horario em outro, lembrete no bloco de notas e o estudo vai ficando sem planejamento.

A ideia aqui e centralizar tudo em um unico app mobile, rodando localmente no celular, com foco em organizacao, produtividade e acompanhamento de resultado.

### 1.1 Arquitetura em camadas

A estrutura do app foi separada em camadas para deixar o codigo mais organizado:

- UI: telas e componentes Flutter
- Servicos e estado: regras de negocio e controle com Provider
- Dados: repositories e acesso aos dados
- Banco: SQLite local com sqflite

### 1.2 Como os modulos se comunicam

Fluxo basico:

1. A tela recebe acao do usuario
2. O Provider atualiza estado e chama regra de negocio
3. O servico usa repository para ler/gravar dados
4. O repository acessa o SQLite
5. Resultado volta para a tela

Esse fluxo evita acoplamento forte e facilita manutencao.

## 2. Organizacao dos Modulos

| Modulo | Papel no sistema |
|---|---|
| Usuario | Guarda dados basicos do estudante e preferencias |
| Tarefas | Cria, edita, prioriza e acompanha tarefas academicas |
| Cronograma | Monta agenda de estudo e ajusta planejamento |
| Sessoes de Estudo (Pomodoro) | Controla tempo de foco, pausas e ciclos |
| Lembretes | Dispara alertas de tarefas, provas e revisoes |
| Desempenho | Mostra historico de estudo e indicadores |
| Disciplinas | Organiza materias, pre-requisitos e revisoes |

## 3. Detalhamento dos Modulos Principais

### 3.1 Tarefas

O modulo de tarefas e o centro da organizacao diaria.

Funcionalidades principais:

- cadastro de tarefas com titulo, prazo e prioridade
- mudanca de status (pendente, em andamento, concluida)
- filtro por disciplina e prazo
- base para alertas e para o cronograma

### 3.2 Cronograma

O cronograma transforma as tarefas em um plano de estudo real.

Funcionalidades principais:

- distribuicao de tarefas por dia/semana
- ajuste quando aparece nova tarefa ou muda prazo
- visualizacao da agenda de atividades
- apoio para ciclos de revisao

### 3.3 Sessoes de Estudo (Pomodoro)

Esse modulo cuida da parte de foco.

Funcionalidades principais:

- timer de pomodoro (foco + pausa)
- registro de sessoes concluidas
- associacao da sessao com disciplina
- envio de dados para desempenho

## 4. Diagramas

### 4.1 Diagrama de camadas

```mermaid
flowchart LR
    UI[Telas Flutter] --> STATE[Provider e Servicos]
    STATE --> DATA[Repositories]
    DATA --> DB[(SQLite - sqflite)]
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

### 4.3 Diagrama de sequencia (sessao de estudo)

```mermaid
sequenceDiagram
    actor Estudante
    participant Tela as TelaSessao
    participant Provider as SessaoProvider
    participant Servico as PomodoroService
    participant RepoSessao as SessaoRepository
    participant RepoProg as DesempenhoRepository

    Estudante->>Tela: Iniciar sessao
    Tela->>Provider: startSession(disciplina)
    Provider->>Servico: iniciarPomodoro()

    loop A cada ciclo concluido
        Servico-->>Provider: cicloConcluido(minutos)
        Provider->>RepoSessao: salvarSessao(...)
        Provider->>RepoProg: salvarProgresso(...)
    end

    Provider-->>Tela: atualizar historico e metricas
```

## 5. Padroes de Projeto

### 5.1 Singleton (banco de dados)

A conexao com SQLite fica em uma unica instancia (ex: DatabaseSingleton). Isso evita abrir varias conexoes sem necessidade e deixa o acesso mais seguro no app inteiro.

### 5.2 Factory (criacao de entidades)

A criacao de objetos como Tarefa, Disciplina e Sessao pode ficar em uma fabrica (EntityFactory). Isso ajuda a manter padrao na criacao e evita repetir regra de inicializacao em varios pontos.

### 5.3 Repository (acesso a dados)

Os repositories fazem a ponte entre regra de negocio e banco. Assim, a UI nao precisa saber como o dado foi salvo. Fica mais facil trocar implementacao no futuro (por exemplo, sair de local para remoto).

## 6. Diagrama de Implantacao

### 6.1 Estrutura atual (MVP) e evolucao futura

```mermaid
flowchart LR
    subgraph Celular[Dispositivo Mobile]
        APP[App Focus - Flutter]
        DB[(SQLite local)]
    end

    APP --> DB

    subgraph Futuro[Possivel evolucao]
        API[Backend API]
        CLOUD[(Banco em nuvem)]
    end

    APP -. sincronizacao futura .-> API
    API --> CLOUD
```

### 6.2 Explicacao

Hoje o app funciona 100% local no celular, o que atende bem ao MVP. Com isso, mesmo sem internet o estudante continua usando tarefas, cronograma, pomodoro e historico.

No futuro, da para acoplar backend para sincronizar dados entre dispositivos, sem precisar reescrever toda a estrutura.

## 7. Definicao Tecnologica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| UI | Flutter | Interface mobile unica para Android/iOS |
| Linguagem | Dart | Linguagem nativa do Flutter, boa produtividade |
| Estado/servicos | Provider | Simples de usar e suficiente para o MVP |
| Persistencia | SQLite | Banco local leve e funcional para offline |
| Acesso ao banco | sqflite | Biblioteca consolidada para SQLite no Flutter |
| Datas e formatacao | intl | Facilita formatacao de data/hora e localizacao |

## 8. Conclusao

Essa arquitetura atende bem o objetivo do Focus porque separa as responsabilidades, facilita crescimento do projeto e cobre tudo que o app precisa no MVP local. Ao mesmo tempo, ja deixa um caminho aberto para evoluir para backend depois.

## 9. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito

## 10. Link final

https://github.com/SEU_USUARIO/Focus/wiki/Arquitetura-do-Software
