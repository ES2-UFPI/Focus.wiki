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

#### Diagrama de camadas (visão básica)

```mermaid
flowchart TB
  VIEW[Camada de Apresentacao]
  APP[Camada de Aplicacao]
  BIZ[Camada de Dominio]
  DATA[Camada de Dados]
  INFRA[Camada de Infraestrutura SQLite]

  VIEW <--> APP
  APP <--> BIZ
  BIZ <--> DATA
  DATA <--> INFRA
```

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

As tecnologias escolhidas para o Focus foram pensadas para um MVP mobile simples, funcional e com persistência local. Como o objetivo inicial é que o aplicativo funcione no próprio celular, sem depender obrigatoriamente de internet ou servidor externo, foram escolhidas ferramentas adequadas ao desenvolvimento mobile com armazenamento local.

Bibliotecas principais usadas no app:

- **Flutter**: framework usado para construir a interface do aplicativo. Ele permite criar telas, botões, listas, formulários e componentes visuais para Android e iOS a partir de uma única base de código.

- **Dart**: linguagem de programação usada pelo Flutter. No Focus, ela é utilizada para implementar as classes, regras de negócio e fluxos do aplicativo, como criação de tarefas, controle de sessões de estudo e manipulação dos dados.

- **Provider**: biblioteca usada para gerenciamento de estado. Ela permite controlar informações que mudam durante o uso do app, como lista de tarefas, sessão de estudo em andamento, lembretes ativos e atividades do cronograma. Quando algum dado muda, o Provider notifica a interface para que a tela seja atualizada.

- **SQLite**: banco de dados local usado para armazenar as informações do aplicativo diretamente no celular, como tarefas, matérias, cronograma, lembretes e sessões de estudo.

- **sqflite**: biblioteca que permite ao Flutter acessar e manipular o banco SQLite. Ela funciona como uma ponte entre o código Dart e o banco de dados local.

- **intl**: biblioteca usada para formatação de datas e horários. No Focus, ela ajuda a exibir prazos, horários de estudo e lembretes em formatos mais amigáveis para o usuário, como `dd/MM/yyyy` e `HH:mm`.

Comunicação com outros sistemas:

- No MVP atual, o app funciona sem comunicação obrigatória com sistemas externos.
- Os dados são armazenados localmente no dispositivo usando SQLite.
- A arquitetura já deixa previsto um backend REST futuro para sincronização entre dispositivos.

## 2. Organização dos Módulos

| Módulo | Papel no sistema |
|---|---|
| Estudante | Guarda dados básicos do usuário e preferências simples de estudo |
| Matérias | Organiza tarefas e sessões de estudo por assunto ou disciplina |
| Tarefas | Cria, edita, prioriza e acompanha tarefas acadêmicas |
| Cronograma | Organiza tarefas, estudos e outras atividades em uma agenda |
| Atividades do Cronograma | Representa cada item planejado dentro do cronograma |
| Sessões de Estudo | Controla períodos de foco, duração e ciclos de estudo |
| Lembretes | Dispara alertas relacionados a tarefas e atividades planejadas |

### 2.1 Diagrama de classes (entidades principais)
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
      +cadastrarTarefa(tarefa)
      +iniciarSessaoEstudo()
      +visualizarCronograma()
    }

    class Materia {
      +int id
      +String nome
      +String professor
      +String cor
      +int cargaHorariaSemanal
      +listarTarefas()
      +listarSessoesEstudo()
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
      +alterarPrazo(novoPrazo)
      +verificarAtraso()
    }

    class Cronograma {
      +int id
      +DateTime dataInicio
      +DateTime dataFim
      +String tipoVisualizacao
      +adicionarAtividade(atividade)
      +removerAtividade(atividade)
      +listarAtividadesDoDia(data)
      +reorganizarCronograma()
    }

    class AtividadeCronograma {
      +int id
      +String titulo
      +DateTime inicio
      +DateTime fim
      +String tipo
      +String status
      +reagendar(novoInicio, novoFim)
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
      +reagendar(novaDataHora)
    }

    Estudante "1" --> "*" Materia
    Estudante "1" --> "*" Tarefa
    Estudante "1" --> "1" Cronograma

    Materia "1" --> "*" Tarefa
    Materia "1" --> "*" SessaoEstudo

    Cronograma "1" --> "*" AtividadeCronograma
    AtividadeCronograma "0..1" --> "1" Tarefa
    AtividadeCronograma "0..1" --> "1" Materia
    AtividadeCronograma "0..1" --> "1" SessaoEstudo

    Tarefa "1" --> "0..*" Lembrete
```

## 3. Detalhamento dos Módulos

### 3.1 Estudante

O módulo de estudante representa o usuário principal do aplicativo. Ele concentra as informações básicas necessárias para personalizar a rotina de estudo dentro do Focus.

Funcionalidades principais:

- Cadastro e edição de dados básicos, como nome, e-mail, curso e semestre atual
- Definição de preferências simples de estudo, como meta diária e turno preferido
- Acesso às principais funcionalidades do app, como tarefas, cronograma e sessões de estudo
- Associação do estudante às matérias, tarefas e cronograma

### 3.2 Matérias

O módulo de matérias organiza as atividades acadêmicas por assunto ou disciplina. Ele evita que tarefas e sessões de estudo fiquem soltas no sistema, permitindo que o estudante acompanhe sua rotina por matéria.

Funcionalidades principais:

- Cadastro de matérias estudadas pelo estudante
- Associação de tarefas a uma matéria
- Associação de sessões de estudo a uma matéria
- Consulta de tarefas e sessões relacionadas a cada matéria
- Apoio à organização visual por cor ou identificação da matéria

### 3.3 Tarefas

O módulo de tarefas é responsável pelo controle das atividades acadêmicas que o estudante precisa realizar.

Funcionalidades principais:

- Cadastro de tarefas com título, descrição, prazo e prioridade
- Mudança de status da tarefa, como pendente, em andamento ou concluída
- Verificação de atraso com base no prazo definido
- Associação da tarefa a uma matéria
- Criação de lembretes relacionados a prazos importantes
- Possibilidade de adicionar tarefas ao cronograma

### 3.4 Cronograma

O módulo de cronograma organiza as atividades do estudante em uma agenda. Ele permite planejar quando cada tarefa, estudo ou sessão será realizada.

Funcionalidades principais:

- Criação de um planejamento por dia, semana ou período
- Organização de atividades em horários definidos
- Listagem das atividades planejadas para um dia específico
- Reorganização do cronograma quando houver mudança de prazo ou horário
- Associação com tarefas, matérias e sessões de estudo

### 3.5 AtividadeCronograma

A classe AtividadeCronograma representa cada item planejado dentro do cronograma. Ela foi separada de Cronograma porque um cronograma pode conter várias atividades diferentes.

Funcionalidades principais:

- Representar uma atividade planejada com título, início, fim, tipo e status
- Permitir o reagendamento de uma atividade
- Marcar uma atividade como concluída
- Calcular a duração da atividade
- Relacionar uma atividade planejada a uma tarefa, matéria ou sessão de estudo

Exemplos de atividades no cronograma:

- Estudar Banco de Dados das 14h às 15h
- Fazer tarefa de Engenharia de Software às 19h
- Realizar sessão de estudo de Cálculo pela manhã
- Revisar conteúdo antes de uma prova

### 3.6 Sessões de Estudo

O módulo de sessões de estudo representa os períodos de foco realizados pelo estudante. Ele pode ser usado para controlar ciclos de estudo, como Pomodoro, e registrar o tempo dedicado a uma matéria.

Funcionalidades principais:

- Iniciar uma sessão de estudo
- Finalizar uma sessão de estudo
- Registrar ciclos concluídos
- Armazenar duração da sessão e quantidade de ciclos
- Associar a sessão a uma matéria
- Permitir que o estudante acompanhe quanto tempo dedicou aos estudos

### 3.7 Lembretes

O módulo de lembretes ajuda o estudante a não esquecer tarefas, prazos e atividades planejadas.

Funcionalidades principais:

- Criação de lembretes com mensagem, data e horário
- Ativação e desativação de lembretes
- Reagendamento de lembretes
- Associação de lembretes a tarefas
- Apoio ao cronograma, avisando o estudante sobre atividades importantes

#### Diagrama de sequência (sessão de estudo)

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

## 4. Padrões de Projeto

### 4.1 Singleton (banco de dados)

A conexão com SQLite fica em uma única instância (ex: DatabaseSingleton). Isso evita abrir várias conexões sem necessidade e deixa o acesso mais seguro no app inteiro.

Cenário no Focus: quando qualquer módulo (tarefas, cronograma, desempenho) precisa salvar ou ler dados, todos passam pela mesma instância de banco.

### 4.2 Factory (criação de entidades)

A criação de objetos como Tarefa, Disciplina e Sessão pode ficar em uma fábrica (EntityFactory). Isso ajuda a manter um padrão na criação dos objetos e evita repetir a mesma lógica em vários pontos do código.

Cenário no Focus: ao criar uma nova tarefa ou sessão de estudo, a factory aplica valores padrão (status inicial, timestamps, campos obrigatórios) antes de persistir.

## 5. Diagrama de Implantação

### 5.1 Estrutura atual (MVP) e evolução futura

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

### 5.2 Explicação

Hoje o app funciona 100% local no celular, o que atende bem ao MVP. Com isso, mesmo sem internet o estudante continua usando tarefas, cronograma, pomodoro e histórico.

No futuro, dá para acoplar backend para sincronizar dados entre dispositivos, sem precisar reescrever toda a estrutura.

Relação com requisitos não funcionais:

- disponibilidade: uso offline no dia a dia acadêmico
- desempenho: leitura e escrita local com baixa latência
- simplicidade de implantação: sem dependência de infraestrutura externa no MVP
- evolutividade: arquitetura preparada para incluir API e banco em nuvem depois

## 6. Definição Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| UI | Flutter | Interface mobile única para Android/iOS |
| Linguagem | Dart | Linguagem nativa do Flutter, boa produtividade |
| Estado/serviços | Provider | Simples de usar e suficiente para o MVP |
| Persistência | SQLite | Banco local leve e funcional para offline |
| Acesso ao banco | sqflite | Biblioteca consolidada para SQLite no Flutter |
| Datas e formatação | intl | Facilita formatação de data/hora e localização |

## 7. Conclusão

A arquitetura proposta atende bem ao objetivo do Focus, pois organiza o sistema em partes bem definidas e facilita a manutenção.

Além disso, mesmo sendo um MVP local, o sistema já foi pensado para evoluir no futuro, permitindo integração com um backend sem grandes mudanças na estrutura atual.

## 8. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito

## 9. Link final

https://github.com/ES2-UFPI/Focus/wiki/Arquitetura%E2%80%90do%E2%80%90Software
