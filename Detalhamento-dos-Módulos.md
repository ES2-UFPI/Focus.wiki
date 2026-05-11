# Detalhamento dos Módulos

## 1. Objetivo

Este documento descreve os módulos do **Focus**, suas funcionalidades principais e as classes mais relevantes de cada módulo.

O detalhamento foi feito de forma objetiva, priorizando os módulos centrais da aplicação e apresentando diagramas de classe com cardinalidade.

---

## 2. Padrões de Projeto Utilizados

Foram escolhidos apenas padrões que ajudam diretamente na organização do sistema.

| Padrão | Onde será aplicado | Justificativa |
|---|---|---|
| Facade | Operações principais de estudo e grupos | Simplifica o acesso da aplicação a funcionalidades que envolvem mais de um módulo ou classe |
| State | Ciclo de vida da sessão de estudo | Organiza os comportamentos da sessão conforme seu estado atual |
| Observer | Gerenciamento de estado da interface | Permite que telas sejam atualizadas automaticamente quando dados importantes forem alterados |

Outros padrões não serão utilizados inicialmente porque não trazem ganho claro para o escopo atual do projeto.

---

## 3. Visão Geral dos Módulos

| Módulo | Responsabilidade geral |
|---|---|
| Acesso e Perfil | Gerencia autenticação, conta e dados básicos do estudante |
| Acadêmico | Organiza matérias, tarefas acadêmicas e provas |
| Planejamento de Estudos | Permite planejar sessões e organizar a rotina de estudos |
| Sessões de Estudo | Controla execução, registro e conclusão das sessões |
| Desempenho | Calcula métricas, progresso e metas individuais |
| Grupos de Estudo | Gerencia grupos, metas coletivas e ranking |
| Notificações | Gerencia lembretes e notificações do estudante |
| Persistência e Sincronização | Controla armazenamento local, comunicação remota e sincronização |
| Estado da Aplicação | Controla atualização de telas a partir das mudanças no estado |

---

## 4. Módulo de Acesso e Perfil

### 4.1 Descrição

O módulo de **Acesso e Perfil** controla a conta do estudante no sistema.

Ele gerencia autenticação, sessão do usuário e dados básicos do perfil, que são utilizados em funcionalidades como desempenho, grupos e ranking.

### 4.2 Funcionalidades

- Cadastrar usuário;
- Realizar login;
- Realizar logout;
- Manter sessão autenticada;
- Consultar dados do usuário logado;
- Atualizar dados do perfil.

### 4.3 Classes principais

`Usuario`, `PerfilEstudante` e `SessaoUsuario`.

### 4.4 Diagrama de classes

```mermaid
classDiagram
    class Usuario {
        +String id
        +String nome
        +String email
        +String senhaHash
    }

    class PerfilEstudante {
        +String id
        +String nomeExibicao
        +String curso
        +String instituicao
        +atualizarDados()
    }

    class SessaoUsuario {
        +String id
        +String token
        +DateTime expiraEm
        +boolean ativa
        +encerrar()
    }

    Usuario "1" --> "1" PerfilEstudante : possui
    Usuario "1" --> "0..*" SessaoUsuario : possui
```

---

## 5. Módulo Acadêmico

### 5.1 Descrição

O módulo **Acadêmico** organiza os elementos acadêmicos do estudante.

Ele gerencia matérias, tarefas e provas. Esses dados são usados no planejamento de estudos, nas notificações e no cálculo de desempenho.

### 5.2 Funcionalidades

- Cadastrar e editar matérias;
- Cadastrar tarefas acadêmicas;
- Atualizar status de tarefas;
- Cadastrar provas;
- Consultar tarefas pendentes;
- Consultar provas próximas.

### 5.3 Classes principais

`Materia`, `TarefaAcademica` e `Prova`.

### 5.4 Diagrama de classes

```mermaid
classDiagram
    class Usuario {
        +String id
        +String nome
    }

    class Materia {
        +String id
        +String nome
        +String descricao
        +boolean ativa
    }

    class TarefaAcademica {
        +String id
        +String titulo
        +DateTime prazo
        +String status
        +concluir()
    }

    class Prova {
        +String id
        +String titulo
        +DateTime data
        +String conteudo
    }

    Usuario "1" --> "0..*" Materia : cadastra
    Materia "1" --> "0..*" TarefaAcademica : possui
    Materia "1" --> "0..*" Prova : possui
```

---

## 6. Módulo de Planejamento de Estudos

### 6.1 Descrição

O módulo de **Planejamento de Estudos** organiza a rotina futura do estudante.

Ele permite criar planos de estudo e sessões planejadas com base em matérias, tarefas, provas e metas.

### 6.2 Funcionalidades

- Criar plano de estudo;
- Criar sessão planejada;
- Associar sessão a matéria, tarefa ou prova;
- Consultar sessões planejadas;
- Reorganizar sessões futuras.

### 6.3 Classes principais

`PlanoEstudo`, `SessaoPlanejada`, `Materia`, `TarefaAcademica` e `Prova`.

### 6.4 Diagrama de classes

```mermaid
classDiagram
    class Usuario {
        +String id
        +String nome
    }

    class PlanoEstudo {
        +String id
        +String titulo
        +DateTime dataInicio
        +DateTime dataFim
        +adicionarSessao()
        +removerSessao()
    }

    class SessaoPlanejada {
        +String id
        +DateTime dataHora
        +int duracaoPrevista
        +String status
        +reagendar()
        +cancelar()
    }

    class Materia
    class TarefaAcademica
    class Prova

    Usuario "1" --> "0..*" PlanoEstudo : possui
    PlanoEstudo "1" --> "1..*" SessaoPlanejada : contém
    SessaoPlanejada "0..*" --> "1" Materia : referencia
    SessaoPlanejada "0..*" --> "0..1" TarefaAcademica : pode atender
    SessaoPlanejada "0..*" --> "0..1" Prova : pode preparar
```

---

## 7. Módulo de Sessões de Estudo

### 7.1 Descrição

O módulo de **Sessões de Estudo** controla as sessões executadas pelo estudante.

Ele registra início, pausa, retomada, conclusão, duração e vínculo da sessão com matérias, tarefas, provas ou sessões planejadas.

### 7.2 Funcionalidades

- Iniciar sessão de estudo;
- Pausar sessão;
- Retomar sessão;
- Concluir sessão;
- Registrar duração;
- Consultar histórico de sessões.

### 7.3 Classes principais

`SessaoEstudo`, `RegistroSessao`, `EstadoSessao` e seus estados concretos.

### 7.4 Padrão aplicado

O padrão **State** será usado neste módulo porque a sessão possui estados bem definidos. Isso evita concentrar várias verificações de status dentro da classe `SessaoEstudo`.

### 7.5 Diagrama de classes

```mermaid
classDiagram
    class SessaoEstudo {
        +String id
        +DateTime inicio
        +DateTime fim
        +int duracaoMinutos
        +iniciar()
        +pausar()
        +retomar()
        +concluir()
    }

    class RegistroSessao {
        +String id
        +int duracaoFinal
        +DateTime dataConclusao
        +String observacao
    }

    class EstadoSessao {
        <<interface>>
        +iniciar()
        +pausar()
        +retomar()
        +concluir()
    }

    class EstadoPlanejada
    class EstadoEmAndamento
    class EstadoPausada
    class EstadoConcluida
    class EstadoCancelada

    class Usuario
    class Materia
    class TarefaAcademica
    class Prova
    class SessaoPlanejada

    Usuario "1" --> "0..*" SessaoEstudo : realiza
    SessaoEstudo "1" --> "1" EstadoSessao : possui
    EstadoSessao <|.. EstadoPlanejada
    EstadoSessao <|.. EstadoEmAndamento
    EstadoSessao <|.. EstadoPausada
    EstadoSessao <|.. EstadoConcluida
    EstadoSessao <|.. EstadoCancelada

    SessaoEstudo "1" --> "0..1" RegistroSessao : gera
    SessaoEstudo "0..*" --> "1" Materia : estuda
    SessaoEstudo "0..*" --> "0..1" TarefaAcademica : pode atender
    SessaoEstudo "0..*" --> "0..1" Prova : pode preparar
    SessaoEstudo "0..1" --> "0..1" SessaoPlanejada : pode originar
```

---

## 8. Módulo de Desempenho

### 8.1 Descrição

O módulo de **Desempenho** calcula a evolução do estudante com base em sessões concluídas, metas e histórico de estudo.

Ele fornece informações para acompanhamento individual e também pode alimentar rankings em grupos de estudo.

### 8.2 Funcionalidades

- Calcular horas estudadas;
- Calcular progresso geral;
- Calcular progresso por matéria;
- Criar meta individual;
- Atualizar progresso de meta;
- Consultar métricas de desempenho.

### 8.3 Classes principais

`Desempenho`, `MetricaEstudo`, `MetaIndividual` e `SessaoEstudo`.

### 8.4 Diagrama de classes

```mermaid
classDiagram
    class Usuario {
        +String id
        +String nome
    }

    class Desempenho {
        +String id
        +int totalMinutos
        +double progressoGeral
        +DateTime atualizadoEm
        +atualizarProgresso()
    }

    class MetricaEstudo {
        +String id
        +String tipo
        +double valor
        +DateTime periodoInicio
        +DateTime periodoFim
    }

    class MetaIndividual {
        +String id
        +String descricao
        +int metaMinutos
        +int minutosConcluidos
        +DateTime prazo
        +calcularProgresso()
    }

    class SessaoEstudo
    class Materia

    Usuario "1" --> "1" Desempenho : possui
    Desempenho "1" --> "0..*" MetricaEstudo : possui
    Desempenho "1" --> "0..*" MetaIndividual : acompanha
    Desempenho "1" --> "0..*" SessaoEstudo : considera
    MetricaEstudo "0..*" --> "0..1" Materia : pode referenciar
```

---

## 9. Módulo de Grupos de Estudo

### 9.1 Descrição

O módulo de **Grupos de Estudo** gerencia a participação dos estudantes em grupos, metas coletivas e ranking.

Ele usa dados de desempenho individual para atualizar informações coletivas do grupo.

### 9.2 Funcionalidades

- Criar grupo de estudo;
- Entrar e sair de grupo;
- Listar membros;
- Criar meta coletiva;
- Atualizar progresso coletivo;
- Calcular ranking;
- Consultar desempenho do grupo.

### 9.3 Classes principais

`GrupoEstudo`, `MembroGrupo`, `MetaColetiva`, `Ranking` e `PosicaoRanking`.

### 9.4 Padrão aplicado

O padrão **Facade** será usado neste módulo para centralizar operações como criação de grupo, entrada de membros, metas coletivas e consulta de ranking.

### 9.5 Diagrama de classes

```mermaid
classDiagram
    class GrupoFacade {
        +criarGrupo()
        +entrarNoGrupo()
        +criarMetaColetiva()
        +consultarRanking()
    }

    class GrupoEstudo {
        +String id
        +String nome
        +String descricao
        +DateTime criadoEm
        +adicionarMembro()
        +removerMembro()
    }

    class MembroGrupo {
        +String id
        +String papel
        +DateTime dataEntrada
    }

    class MetaColetiva {
        +String id
        +String descricao
        +int metaMinutos
        +int progressoAtual
        +DateTime prazo
        +calcularProgresso()
    }

    class Ranking {
        +String id
        +DateTime atualizadoEm
        +atualizar()
    }

    class PosicaoRanking {
        +String id
        +int posicao
        +int pontuacao
    }

    class Usuario
    class Desempenho

    GrupoFacade "1" --> "0..*" GrupoEstudo : coordena
    GrupoEstudo "1" --> "1..*" MembroGrupo : possui
    Usuario "1" --> "0..*" MembroGrupo : participa
    GrupoEstudo "1" --> "0..*" MetaColetiva : possui
    GrupoEstudo "1" --> "1" Ranking : possui
    Ranking "1" --> "1..*" PosicaoRanking : contém
    PosicaoRanking "0..*" --> "1" Usuario : referencia
    PosicaoRanking "0..*" --> "1" Desempenho : considera
```

---

## 10. Módulo de Notificações

### 10.1 Descrição

O módulo de **Notificações** gerencia lembretes relacionados à rotina do estudante.

Ele cria notificações para tarefas, provas, sessões planejadas, metas e grupos.

### 10.2 Funcionalidades

- Criar lembrete de tarefa;
- Criar lembrete de prova;
- Criar lembrete de sessão planejada;
- Criar lembrete de meta;
- Agendar notificação;
- Cancelar notificação;
- Reagendar notificação;
- Consultar notificações.

### 10.3 Classes principais

`Lembrete` e `Notificacao`.

### 10.4 Diagrama de classes

```mermaid
classDiagram
    class Usuario {
        +String id
        +String nome
    }

    class Lembrete {
        +String id
        +String referenciaId
        +String tipoReferencia
        +DateTime dataAgendada
        +String status
        +cancelar()
        +reagendar()
    }

    class Notificacao {
        +String id
        +String titulo
        +String mensagem
        +String tipo
        +DateTime dataEnvio
        +String status
    }

    class TarefaAcademica
    class Prova
    class SessaoPlanejada
    class MetaIndividual
    class GrupoEstudo

    Usuario "1" --> "0..*" Lembrete : possui
    Lembrete "1" --> "1" Notificacao : gera
    Lembrete "0..*" --> "0..1" TarefaAcademica : referencia
    Lembrete "0..*" --> "0..1" Prova : referencia
    Lembrete "0..*" --> "0..1" SessaoPlanejada : referencia
    Lembrete "0..*" --> "0..1" MetaIndividual : referencia
    Lembrete "0..*" --> "0..1" GrupoEstudo : referencia
```

---

## 11. Módulo de Persistência e Sincronização

### 11.1 Descrição

O módulo de **Persistência e Sincronização** controla o armazenamento local e a comunicação com o backend.

Ele permite salvar dados no dispositivo, enviar alterações para o servidor e manter as informações sincronizadas.

### 11.2 Funcionalidades

- Salvar dados localmente;
- Buscar dados locais;
- Enviar dados para API REST;
- Buscar dados remotos;
- Controlar pendências de sincronização;
- Sincronizar alterações locais;
- Atualizar dados locais com informações remotas.

### 11.3 Classes principais

`BancoLocal`, `ApiRemota`, `Sincronizacao` e `OperacaoPendente`.

### 11.4 Diagrama de classes

```mermaid
classDiagram
    class BancoLocal {
        +salvar()
        +atualizar()
        +buscar()
        +listar()
    }

    class ApiRemota {
        +get()
        +post()
        +put()
        +delete()
    }

    class Sincronizacao {
        +DateTime ultimaSincronizacao
        +sincronizar()
        +enviarPendencias()
        +receberAtualizacoes()
    }

    class OperacaoPendente {
        +String id
        +String entidade
        +String operacao
        +DateTime criadaEm
        +String status
    }

    Sincronizacao "1" --> "1" BancoLocal : usa
    Sincronizacao "1" --> "1" ApiRemota : usa
    Sincronizacao "1" --> "0..*" OperacaoPendente : controla
    BancoLocal "1" --> "0..*" OperacaoPendente : armazena
```

---

## 12. Módulo de Estado da Aplicação

### 12.1 Descrição

O módulo de **Estado da Aplicação** controla a atualização das telas a partir das mudanças nos dados do sistema.

Ele será implementado com **Provider**, seguindo a ideia do padrão **Observer**.

### 12.2 Funcionalidades

- Manter estado compartilhado da aplicação;
- Notificar telas quando sessões forem alteradas;
- Notificar telas quando desempenho ou metas forem atualizados;
- Notificar telas quando houver mudanças em lembretes e notificações.

### 12.3 Classes principais

`AppState`, `EstudoProvider`, `DesempenhoProvider`, `NotificacaoProvider` e telas observadoras.

### 12.4 Padrão aplicado

O padrão **Observer** será usado porque a interface precisa reagir a mudanças no estado da aplicação sem buscar manualmente os dados a todo momento.

### 12.5 Diagrama de classes

```mermaid
classDiagram
    class AppState {
        +notificarMudancas()
    }

    class EstudoProvider {
        +atualizarSessao()
        +notificarListeners()
    }

    class DesempenhoProvider {
        +atualizarDesempenho()
        +notificarListeners()
    }

    class NotificacaoProvider {
        +atualizarNotificacoes()
        +notificarListeners()
    }

    class TelaHome {
        +atualizarResumo()
    }

    class TelaDesempenho {
        +atualizarMetricas()
    }

    class TelaNotificacoes {
        +atualizarLista()
    }

    AppState "1" --> "1" EstudoProvider : gerencia
    AppState "1" --> "1" DesempenhoProvider : gerencia
    AppState "1" --> "1" NotificacaoProvider : gerencia

    EstudoProvider "1" --> "0..*" TelaHome : notifica
    DesempenhoProvider "1" --> "0..*" TelaHome : notifica
    DesempenhoProvider "1" --> "0..*" TelaDesempenho : notifica
    NotificacaoProvider "1" --> "0..*" TelaNotificacoes : notifica
```

---

## 13. Aplicação do Padrão Facade

### 13.1 Descrição

O padrão **Facade** será usado para simplificar o acesso da aplicação a funcionalidades que envolvem várias classes ou módulos.

No Focus, isso é útil principalmente nas operações de estudo e grupos.

### 13.2 Aplicação

| Facade | Onde atua | Justificativa |
|---|---|---|
| `EstudoFacade` | Planejamento, sessões e desempenho | Centraliza operações como planejar sessão, concluir sessão e consultar desempenho |
| `GrupoFacade` | Grupos, metas coletivas e ranking | Centraliza operações como criar grupo, entrar no grupo e consultar ranking |

A intenção é evitar que a camada de aplicação precise conhecer diretamente todas as classes internas envolvidas nesses fluxos.

---
