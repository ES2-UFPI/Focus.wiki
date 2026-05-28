# Atalhos

- [1ª Iteração](#1-iteração)

# Histórico de revisões deste documento

| Data       | Versão | Descrição                                      | Ator           |
| ---------- | ------ | ---------------------------------------------- | -------------- |
| 13/05/2026 | 0.1    | Sprint 1: Planejamento inicial                 | Caio Victor    |
| 27/05/2026 | 0.2    | Sprint 1: Encerramento, review e retrospective | Diogo Oliveira |

---

# 1ª Iteração

## Informações da Sprint

| Descrição        | Valor       |
| ---------------- | ----------- |
| Data de Início   | 19/05/2026  |
| Data de Término  | 28/05/2026  |
| Total de Pontos  | 36          |
| Duração          | 9 dias      |
| Líder da Sprint  | Caio Victor |

## Papéis

| Papel                                    | Nome           |
| ---------------------------------------- | -------------- |
| Líder da Sprint, Desenvolvedor e Revisor | Diogo Oliveira |
| Desenvolvedor e Revisor                  | Samuel Furtado |
| Desenvolvedor e Revisor                  | Caio Victor    |
| Desenvolvedor e Revisor                  | Vinicius Nunes |

## Objetivo da Sprint

O objetivo desta Sprint é expandir as funcionalidades centrais do Focus, permitindo maior controle da rotina de estudos, automação de revisões, acompanhamento de desempenho acadêmico e organização inteligente das tarefas do estudante.

A Sprint foi planejada considerando equilíbrio entre frontend, backend, regras de negócio e persistência de dados, distribuindo igualmente as atividades entre os membros da equipe.

## Histórias Planejadas da Sprint

| Item do Backlog           | Atividade                                                           | Issues | Pontos | Responsável        | Finalizada |
| ------------------------- | ------------------------------------------------------------------- | ------ | ------ | ------------------ | ---------- |
| Ciclo de Estudos          | Criar a estrutura base do fluxo de ciclo de estudos                 | #17    | 5      | Diogo Oliveira     | - [ ] Não  |
| Priorização de Pendências | Implementar lógica de priorização automática de tarefas             | #21    | 4      | Diogo Oliveira     | - [ ] Não  |
| Sugestão de Estudos       | Criar lógica inicial para sugerir próximas atividades de estudo     | #18    | 5      | Samuel Furtado     | - [ ] Não  |
| Tempo por Disciplina      | Implementar cálculo e agrupamento do tempo estudado por disciplina  | #24    | 4      | Samuel Furtado     | - [ ] Não  |
| Revisões Automáticas      | Implementar regra de geração automática de revisões                 | #19    | 5      | Caio Victor        | - [ ] Não  |
| Dashboard de Desempenho   | Criar dashboard inicial com métricas e gráficos de desempenho       | #22    | 5      | Caio Victor        | - [ ] Não  |
| Metas Semanais            | Criar cadastro, edição e acompanhamento de metas semanais           | #20    | 4      | Vinicius Nunes     | - [ ] Não  |
| Feedback Pós-Estudo       | Implementar coleta de feedback após sessões de estudo               | #25    | 4      | Vinicius Nunes     | - [ ] Não  |

## Resumo dos Itens Selecionados

| Item do Backlog           | Issue | Pontos |
| ------------------------- | ----- | ------ |
| Ciclo de Estudos          | #17   | 5      |
| Priorização de Pendências | #21   | 4      |
| Sugestão de Estudos       | #18   | 5      |
| Tempo por Disciplina      | #24   | 4      |
| Revisões Automáticas      | #19   | 5      |
| Dashboard de Desempenho   | #22   | 5      |
| Metas Semanais            | #20   | 4      |
| Feedback Pós-Estudo       | #25   | 4      |
| **Total**                 |       | **36** |

## Justificativa da Priorização

A Sprint prioriza funcionalidades que fortalecem o planejamento e o acompanhamento da rotina de estudos do estudante.

O Ciclo de Estudos e a Priorização de Pendências foram selecionados para melhorar a organização das atividades acadêmicas. As Sugestões de Estudos e as Revisões Automáticas contribuem para tornar a experiência mais inteligente e personalizada. O Dashboard de Desempenho e o Tempo por Disciplina permitem visualizar métricas importantes sobre produtividade e evolução. As Metas Semanais e o Feedback Pós-Estudo ajudam no acompanhamento contínuo do progresso e da qualidade das sessões de estudo.

As demais funcionalidades do backlog atualizado serão implementadas em próximas iterações, considerando dependências técnicas e prioridade de negócio.

## Estimativa das Atividades

A estimativa foi realizada utilizando Planning Poker, considerando complexidade técnica, esforço de implementação, integrações necessárias e riscos associados ao desenvolvimento.

| Pontuação | Critério utilizado                                                     |
| --------- | ---------------------------------------------------------------------- |
| 4 pontos  | Funcionalidade simples com integração moderada                         |
| 5 pontos  | Funcionalidade intermediária envolvendo regras de negócio              |
| 8 pontos  | Funcionalidade mais complexa envolvendo múltiplas integrações e lógica |

## Relação com a Arquitetura do Sistema

As atividades planejadas seguem a arquitetura em camadas definida para o Focus.

A camada de apresentação será utilizada nas telas de planejamento, dashboard, metas, feedbacks e acompanhamento do desempenho. A camada de aplicação coordenará os fluxos e gerenciamento de estados. A camada de domínio concentrará as regras de negócio relacionadas à priorização, revisões automáticas, métricas e sugestões de estudo. A camada de dados será responsável pela persistência local e comunicação com os serviços necessários. Já a infraestrutura dará suporte às integrações e armazenamento das informações do sistema.

## Sprint Review

### Planejado

- Estruturar o ciclo de estudos;
- Implementar priorização automática de tarefas;
- Desenvolver sugestões inteligentes de estudo;
- Automatizar revisões acadêmicas;
- Criar dashboard de desempenho;
- Monitorar tempo estudado por disciplina;
- Implementar metas semanais;
- Adicionar feedback pós-estudo.

### Implementado

_A preencher ao final da Sprint._

## Sprint Retrospective

### Problemas

_A preencher ao final da Sprint._

### Pontos positivos

_A preencher ao final da Sprint._

### Ações de melhoria

_A preencher ao final da Sprint._