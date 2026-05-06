# Arquitetura do Software - Focus

## 1. Visão Geral

O Focus surge a partir de um problema comum na vida acadêmica: cada informação acaba ficando em um lugar diferente. Tarefas, horários, lembretes e planejamento muitas vezes ficam dispersos em vários aplicativos ou anotações.

A proposta do sistema é centralizar essas informações em um único app mobile, ajudando o estudante a organizar tarefas, planejar horários, receber lembretes e manter sessões de foco nos estudos.

### 1.1 Funcionalidades previstas para o MVP

Para o MVP do Focus, o sistema foi pensado com um conjunto simples de funcionalidades, priorizando organização acadêmica, planejamento e foco nos estudos. A ideia não é criar uma plataforma completa de gestão educacional, mas sim um aplicativo mobile funcional para ajudar o estudante a organizar sua rotina.

Funcionalidades principais previstas:

- **Cadastro do estudante**: permite registrar informações básicas, como nome, e-mail, curso, semestre atual, meta diária de estudo e turno preferido.

- **Cadastro de matérias**: permite organizar tarefas e sessões de estudo por matéria ou assunto acadêmico, evitando que as atividades fiquem soltas no aplicativo.

- **Gerenciamento de tarefas**: permite criar, editar, priorizar, alterar prazo e marcar tarefas como concluídas.

- **Cronograma de estudos**: permite organizar tarefas, estudos e sessões em uma agenda, com data e horário definidos.

- **Atividades do cronograma**: representa cada item planejado dentro do cronograma, como estudar uma matéria, fazer uma tarefa ou realizar uma sessão de estudo.

- **Sessões de estudo**: permite iniciar, finalizar e registrar sessões de foco, incluindo duração e ciclos de estudo.

- **Lembretes**: permite criar alertas relacionados a tarefas e atividades planejadas, ajudando o estudante a lembrar de prazos e compromissos.

Funcionalidades previstas para evolução futura:

- Sincronização com backend remoto
- Uso da mesma conta em mais de um dispositivo
- Relatórios mais detalhados de estudo
- Notificações mais avançadas

### 1.2 Fluxos básicos de uso do app

Os fluxos abaixo representam formas comuns de uso do Focus pelo estudante. Eles mostram a interação entre o usuário, a interface, a camada de aplicação, as regras de domínio e o banco local.

#### Fluxo geral de criação de tarefa

```mermaid
sequenceDiagram
  actor Estudante
  participant UI as Interface do App
  participant Provider as Provider
  participant Dominio as Regra de Tarefa
  participant Repo as TarefaRepository
  participant DB as SQLite

  Estudante->>UI: Preenche dados da tarefa
  UI->>Provider: Solicita criação da tarefa
  Provider->>Dominio: Valida prazo, prioridade e matéria
  Dominio-->>Provider: Retorna tarefa válida
  Provider->>Repo: Salvar tarefa
  Repo->>DB: Inserir dados no SQLite
  DB-->>Repo: Confirma gravação
  Repo-->>Provider: Retorna tarefa salva
  Provider-->>UI: Atualiza lista de tarefas
```

#### Fluxo geral de organização no cronograma

```mermaid
sequenceDiagram
  actor Estudante
  participant UI as Interface do App
  participant Provider as Provider
  participant Cronograma as Regra de Cronograma
  participant Repo as CronogramaRepository
  participant DB as SQLite

  Estudante->>UI: Escolhe uma tarefa ou estudo para agendar
  UI->>Provider: Envia dados da atividade
  Provider->>Cronograma: Cria atividade no cronograma
  Cronograma-->>Provider: Retorna atividade planejada
  Provider->>Repo: Salvar atividade
  Repo->>DB: Gravar no SQLite
  DB-->>Repo: Confirma gravação
  Repo-->>Provider: Retorna cronograma atualizado
  Provider-->>UI: Exibe atividade na agenda
```

#### Fluxo geral de sessão de estudo

```mermaid
sequenceDiagram
  actor Estudante
  participant UI as Interface do App
  participant Provider as Provider
  participant Sessao as Regra de Sessão de Estudo
  participant Repo as SessaoRepository
  participant DB as SQLite

  Estudante->>UI: Inicia uma sessão de estudo
  UI->>Provider: Solicita início da sessão
  Provider->>Sessao: Iniciar contagem de tempo
  Sessao-->>Provider: Sessão em andamento

  Estudante->>UI: Finaliza a sessão
  UI->>Provider: Solicita finalização
  Provider->>Sessao: Calcula duração e ciclos
  Sessao-->>Provider: Retorna sessão finalizada
  Provider->>Repo: Salvar sessão
  Repo->>DB: Gravar sessão no SQLite
  DB-->>Repo: Confirma gravação
  Repo-->>Provider: Retorna sessão salva
  Provider-->>UI: Atualiza histórico da matéria
```

Esses fluxos seguem a lógica da arquitetura em camadas: a interface recebe a ação do estudante, o Provider coordena o estado da aplicação, as regras de domínio validam ou processam a ação, os repositórios acessam os dados e o SQLite armazena as informações localmente.

### 1.3 Arquitetura em camadas

A estrutura do app foi separada em camadas para deixar o código mais organizado.

Padrão arquitetural adotado: arquitetura em camadas.

Adaptação feita no Focus: como o MVP é local, todas as camadas rodam no próprio app mobile. Mesmo assim, cada uma tem um papel bem definido para não misturar responsabilidades.

Visão top-down adotada: Focus App -> camadas -> módulos de domínio (Estudante, Matérias, Tarefas, Cronograma, Atividades do Cronograma, Sessões de Estudo e Lembretes).

- **Apresentação (UI)**: telas Flutter, componentes visuais e interação com o usuário.
- **Aplicação (estado e controle)**: organiza o fluxo da interface, controla estado com Provider e coordena as ações da tela.
- **Domínio (regras de negócio)**: concentra regras do sistema, como lógica de tarefas, cronograma, sessões de estudo, lembretes e matérias.
- **Dados (repositórios)**: fornece acesso aos dados de forma padronizada, sem expor detalhes do banco para as camadas de cima.
- **Infraestrutura (SQLite)**: implementa a persistência local usando sqflite sobre o banco SQLite.

#### Diagrama de camadas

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

Essa separação deixa o código mais previsível, facilita manutenção e prepara o projeto para evoluir depois, por exemplo, com a adição de um backend remoto.

### 1.4 Como os módulos se comunicam

Fluxo básico de comunicação entre as camadas:

1. A tela recebe uma ação do usuário
2. A camada de aplicação, usando Provider, atualiza o estado e decide qual ação executar
3. A camada de domínio aplica as regras de negócio necessárias
4. A camada de dados, por meio dos repositórios, faz leitura e escrita
5. A infraestrutura persiste os dados no SQLite
6. O resultado retorna até a interface, que é atualizada para o usuário

Esse fluxo ajuda a manter o código mais organizado e facilita futuras alterações no sistema.

Regras de comunicação entre módulos:

- A UI não chama o banco de dados diretamente; toda ação passa pela camada de aplicação.
- A camada de aplicação orquestra os módulos de domínio, como Estudante, Matérias, Tarefas, Cronograma, Atividades do Cronograma, Sessões de Estudo e Lembretes.
- Comunicação entre módulos de domínio acontece por regra de negócio, sem dependência direta da infraestrutura.
- Cada módulo usa seu repositório para persistência, mantendo isolamento de responsabilidades.
- Comunicação com sistema externo fica desacoplada e opcional, pensando em uma possível sincronização futura com backend.
- Quando houver integração externa, ela será acionada pela camada de aplicação, e não diretamente pela UI ou pelo banco.

### 1.5 Bibliotecas de terceiros e comunicação externa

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


## 4. Diagrama de Implantação

### 4.1 Estrutura atual (MVP) e evolução futura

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

### 4.2 Explicação

Hoje o app funciona 100% local no celular, o que atende bem ao MVP. Com isso, mesmo sem internet o estudante continua usando tarefas, cronograma, pomodoro e histórico.

No futuro, dá para acoplar backend para sincronizar dados entre dispositivos, sem precisar reescrever toda a estrutura.

Relação com requisitos não funcionais:

- disponibilidade: uso offline no dia a dia acadêmico
- desempenho: leitura e escrita local com baixa latência
- simplicidade de implantação: sem dependência de infraestrutura externa no MVP
- evolutividade: arquitetura preparada para incluir API e banco em nuvem depois

## 5. Definição Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| UI | Flutter | Interface mobile única para Android/iOS |
| Linguagem | Dart | Linguagem nativa do Flutter, boa produtividade |
| Estado/serviços | Provider | Simples de usar e suficiente para o MVP |
| Persistência | SQLite | Banco local leve e funcional para offline |
| Acesso ao banco | sqflite | Biblioteca consolidada para SQLite no Flutter |
| Datas e formatação | intl | Facilita formatação de data/hora e localização |

## 6. Conclusão

A arquitetura proposta atende bem ao objetivo do Focus, pois organiza o sistema em partes bem definidas e facilita a manutenção.

Além disso, mesmo sendo um MVP local, o sistema já foi pensado para evoluir no futuro, permitindo integração com um backend sem grandes mudanças na estrutura atual.

## 7. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito