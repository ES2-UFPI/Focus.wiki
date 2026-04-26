# Arquitetura do Software - Focus

## 0. Fontes obrigatorias e escopo

Esta arquitetura foi elaborada com base no contexto funcional do slide do projeto (organizacao academica, planejamento de estudos e produtividade) e na tentativa de leitura das issues do repositorio.

### 0.1 Coleta de issues do projeto

No ambiente atual, a coleta automatica de issues exigiu autenticacao no GitHub CLI e nao retornou JSON publico.

Comando executado:

```bash
"/c/Program Files/GitHub CLI/gh.exe" issue list -R ES2-UFPI/Focus --limit 100 --json number,title,state,labels,assignees,createdAt,updatedAt,url,body
```

Resposta do ambiente:

```text
To get started with GitHub CLI, please run: gh auth login
```

Bloco pronto para substituicao com o JSON real das issues:

```json
[]
```

### 0.2 Contexto funcional (slide)

Problemas resolvidos pelo Focus:

- Desorganizacao de prazos e horarios
- Uso de multiplas ferramentas separadas
- Falta de planejamento de estudos

Objetivo central:

- Unificar planejamento de estudos, organizacao academica e controle de produtividade em um unico app mobile local (MVP)

## 1. Visao geral da arquitetura

O Focus adota arquitetura em camadas para manter separacao de responsabilidades e facilitar evolucao futura para sincronizacao com backend.

### 1.1 Camadas

- Apresentacao: telas Flutter, componentes visuais e navegacao
- Estado e orquestracao: Providers para controlar estado, regras de fluxo e reatividade
- Dominio: entidades e servicos de regra de negocio (cronograma adaptavel, pomodoro, revisao)
- Dados: repositories e DAOs para persistencia local
- Infraestrutura local: SQLite via sqflite e formatacoes de data/hora via intl

### 1.2 Regras de comunicacao

- A UI nao acessa SQLite diretamente
- A UI conversa com Providers
- Providers dependem de interfaces de Repository
- Repositories usam DAOs locais
- DAOs dependem de uma unica instancia de banco
- Modulos nao devem acessar tabelas de outros modulos diretamente; integracao ocorre por entidades compartilhadas e repositories

### 1.3 Diagrama de camadas

```mermaid
flowchart TB
	UI[Telas Flutter]
	P[Providers]
	S[Servicos de Dominio]
	R[Repositories]
	D[DAOs]
	DB[(SQLite - sqflite)]

	UI --> P
	P --> S
	P --> R
	R --> D
	D --> DB
```

## 2. Organizacao dos modulos

Os modulos abaixo refletem diretamente as funcionalidades obrigatorias do sistema.

| Modulo | Responsabilidade principal | Funcionalidades cobertas |
|---|---|---|
| Usuario | Preferencias academicas e perfil de uso | Curso, semestre atual, configuracoes de estudo |
| Tarefas | Ciclo de vida de atividades academicas | Criacao, edicao, prioridade, status, prazo |
| Cronograma | Planejamento inteligente adaptavel | Agenda de atividades, redistribuicao por prazo e carga |
| Sessoes de Estudo | Execucao de foco e pomodoro | Ciclos pomodoro, tempo focado, sessoes concluidas |
| Lembretes | Alertas locais de eventos academicos | Provas, tarefas, revisoes e janelas de estudo |
| Desempenho e Estatisticas | Medicao de progresso academico | Graficos, historico de estudos, produtividade |
| Disciplinas | Estrutura academica por materia | Fluxograma, pre-requisitos, organizacao por materias, ciclos de revisao |

## 3. Detalhamento dos modulos principais

### 3.1 Modulo Tarefas

Responsabilidades:

- Gerenciar backlog academico por disciplina
- Priorizar por prazo, importancia e estado
- Entregar dados para cronograma e lembretes

Funcionalidades:

- Cadastro e edicao de tarefas
- Status (pendente, em andamento, concluida)
- Alertas por vencimento

### 3.2 Modulo Cronograma

Responsabilidades:

- Montar agenda semanal de estudo e atividades
- Adaptar o plano conforme tarefas atrasadas, novas provas e disponibilidade

Funcionalidades:

- Cronograma inteligente adaptavel
- Agenda de atividades por dia e por materia
- Replanejamento quando houver conflito de prazos

### 3.3 Modulo Sessoes de Estudo (Pomodoro)

Responsabilidades:

- Executar ciclos de foco e pausa
- Registrar duracao e consistencia das sessoes

Funcionalidades:

- Temporizador pomodoro integrado
- Sessao por disciplina
- Registro de tempo focado e ciclos concluidos

### 3.4 Modulo Lembretes

Responsabilidades:

- Centralizar alertas academicos com base em tarefas, provas e revisoes

Funcionalidades:

- Notificacoes de prova
- Alertas de tarefas
- Alertas de estudo/revisao

### 3.5 Modulo Desempenho e Estatisticas

Responsabilidades:

- Consolidar historico de estudo e entrega de atividades
- Gerar insumos para acompanhamento visual

Funcionalidades:

- Graficos de progresso
- Historico de estudos
- Indicadores por disciplina e por periodo

### 3.6 Modulo Disciplinas

Responsabilidades:

- Organizar materias e relacoes curriculares
- Planejar revisao automatica por ciclos

Funcionalidades:

- Fluxograma de disciplinas
- Relacao de pre-requisitos
- Ciclos de revisao automatica

### 3.7 Diagrama de classes (dominio e dados)

```mermaid
classDiagram
		class User {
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
			+String descricao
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
			+int pomodoros
			+DateTime data
		}

		class Lembrete {
			+int id
			+String tipo
			+String mensagem
			+DateTime dataHora
			+bool ativo
		}

		class ProgressoEstudo {
			+int id
			+int disciplinaId
			+DateTime data
			+int minutosEstudo
			+int tarefasConcluidas
		}

		class CicloRevisao {
			+int id
			+int disciplinaId
			+DateTime ultimaRevisao
			+DateTime proximaRevisao
			+int intervaloDias
		}

		class DatabaseSingleton {
			-DatabaseSingleton _instance
			-Database _db
			+getInstance()
			+database()
		}

		class EntityFactory {
			+createTarefa(...)
			+createDisciplina(...)
			+createSessao(...)
			+createLembrete(...)
		}

		class TarefaRepository {
			<<interface>>
			+salvar(Tarefa tarefa)
			+listarPorPeriodo(...)
			+atualizarStatus(...)
		}

		class CronogramaRepository {
			<<interface>>
			+salvarItem(...)
			+listarSemana(...)
		}

		class SessaoRepository {
			<<interface>>
			+salvarSessao(...)
			+listarHistorico(...)
		}

		class LembreteRepository {
			<<interface>>
			+salvarLembrete(...)
			+listarAtivos(...)
		}

		class DesempenhoRepository {
			<<interface>>
			+salvarProgresso(...)
			+obterMetricas(...)
		}

		class DisciplinaRepository {
			<<interface>>
			+salvarDisciplina(...)
			+listarFluxograma(...)
		}

		class SqliteTarefaRepository
		class SqliteCronogramaRepository
		class SqliteSessaoRepository
		class SqliteLembreteRepository
		class SqliteDesempenhoRepository
		class SqliteDisciplinaRepository

		User "1" --> "*" Tarefa
		Disciplina "1" --> "*" Tarefa
		Disciplina "1" --> "*" SessaoEstudo
		Disciplina "1" --> "*" ProgressoEstudo
		Disciplina "1" --> "*" CicloRevisao
		Tarefa --> Lembrete

		SqliteTarefaRepository ..|> TarefaRepository
		SqliteCronogramaRepository ..|> CronogramaRepository
		SqliteSessaoRepository ..|> SessaoRepository
		SqliteLembreteRepository ..|> LembreteRepository
		SqliteDesempenhoRepository ..|> DesempenhoRepository
		SqliteDisciplinaRepository ..|> DisciplinaRepository

		SqliteTarefaRepository --> DatabaseSingleton
		SqliteCronogramaRepository --> DatabaseSingleton
		SqliteSessaoRepository --> DatabaseSingleton
		SqliteLembreteRepository --> DatabaseSingleton
		SqliteDesempenhoRepository --> DatabaseSingleton
		SqliteDisciplinaRepository --> DatabaseSingleton

		EntityFactory ..> Tarefa
		EntityFactory ..> Disciplina
		EntityFactory ..> SessaoEstudo
		EntityFactory ..> Lembrete
```

### 3.8 Diagrama de sequencia (sessao pomodoro e registro de desempenho)

```mermaid
sequenceDiagram
		actor Estudante
		participant Tela as TelaSessaoEstudo
		participant Provider as SessaoProvider
		participant Pomodoro as PomodoroService
		participant SessaoRepo as SessaoRepository
		participant DesempenhoRepo as DesempenhoRepository
		participant LembreteProv as LembreteProvider

		Estudante->>Tela: Inicia sessao por disciplina
		Tela->>Provider: startSession(disciplina, objetivo)
		Provider->>Pomodoro: iniciarCiclos(25/5)

		loop A cada ciclo concluido
				Pomodoro-->>Provider: cicloConcluido(minutosFoco)
				Provider->>SessaoRepo: salvarSessao(...)
				Provider->>DesempenhoRepo: salvarProgresso(...)
		end

		Provider->>LembreteProv: agendarRevisao(proximaData)
		Provider-->>Tela: atualiza metricas e historico
```

## 4. Padroes de projeto (obrigatorio)

### 4.1 Singleton para banco de dados

Onde e usado:

- Classe DatabaseSingleton, unica responsavel por abrir e fornecer acesso ao SQLite

Motivo:

- Evita multiplas conexoes locais concorrentes
- Padroniza criacao de schema e versoes

### 4.2 Factory para criacao de entidades

Onde e usado:

- Classe EntityFactory, concentrando criacao de Tarefa, Disciplina, SessaoEstudo e Lembrete

Motivo:

- Garante consistencia de valores padrao
- Facilita regras de inicializacao (status inicial, datas, prioridade)

### 4.3 Repository para acesso a dados

Onde e usado:

- Interfaces por modulo (TarefaRepository, SessaoRepository, etc.) e implementacoes SQLite

Motivo:

- Isola Flutter/Provider da persistencia concreta
- Permite evoluir para backend sem quebrar a camada de apresentacao

## 5. Diagrama de implantacao

### 5.1 Visao de implantacao (MVP local + evolucao)

```mermaid
flowchart LR
		subgraph Mobile[Dispositivo Mobile - Android/iOS]
				App[Focus App - Flutter]
				State[Provider State Layer]
				LocalDB[(SQLite local - sqflite)]
		end

		App --> State
		State --> LocalDB

		subgraph Futuro[Evolucao futura opcional]
				API[Backend API]
				CloudDB[(Banco em nuvem)]
		end

		App -. sincronizacao futura .-> API
		API --> CloudDB
```

### 5.2 Explicacao textual

- No MVP, toda execucao acontece localmente no smartphone
- Dados academicos, sessoes, tarefas e historico ficam em SQLite
- Provider controla estado e atualiza as telas sem dependencia de rede
- A evolucao futura para backend pode reutilizar repositories, substituindo implementacoes SQLite por implementacoes remotas

## 6. Definicao tecnologica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| Apresentacao | Flutter | UI mobile multiplataforma com alto reuso |
| Linguagem | Dart | Integracao nativa com Flutter e produtividade para app stateful |
| Estado e fluxo | Provider | Simples, leve e aderente ao MVP para atualizacao reativa |
| Persistencia local | SQLite | Banco embarcado adequado para app offline-first |
| Driver de banco | sqflite | Integracao padrao Flutter com SQLite local |
| Datas e localizacao | intl | Formatacao de datas/horas para agenda e historico |

## 7. Rastreabilidade funcional (slide -> modulos)

| Requisito funcional | Modulos envolvidos |
|---|---|
| Cronograma inteligente adaptavel | Cronograma, Tarefas, Disciplinas |
| Agenda de atividades | Cronograma, Tarefas |
| Gestao de tarefas | Tarefas |
| Pomodoro integrado | Sessoes de Estudo |
| Sessoes de estudo | Sessoes de Estudo, Desempenho |
| Notificacoes de provas | Lembretes, Disciplinas |
| Alertas de tarefas | Lembretes, Tarefas |
| Alertas de estudo | Lembretes, Cronograma |
| Graficos e historico | Desempenho e Estatisticas |
| Fluxograma de disciplinas | Disciplinas |
| Revisao automatica | Disciplinas, Lembretes, Cronograma |

## 8. Grupo

Caio Victor Ferreira do Nascimento  
Samuel Furtado Fortes  
Vinicius de Jesus Brito Nunes  
Diogo de Oliveira Ribeiro Brito

## 9. Link final

https://github.com/SEU_USUARIO/Focus/wiki/Arquitetura-do-Software