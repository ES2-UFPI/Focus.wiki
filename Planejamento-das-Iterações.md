# Atalhos

- [1ª Iteração](#1-iteração)

# Histórico de revisões deste documento

| Data       | Versão | Descrição                                  | Ator           |
| ---------- | ------ | ------------------------------------------ | -------------- |
| 13/05/2026 | 0.1    | Sprint 1: Planejamento inicial             | Caio Victor    |
| 27/05/2026 | 0.2    | Sprint 1: Encerramento, review e retrospective | Diogo Oliveira |

---

# 1ª Iteração

## Informações da Sprint

| Descrição        | Valor       |
| ---------------- | ----------- |
| Data de Início   | 19/05/2026  |
| Data de Término  | 28/05/2026  |
| Total de Pontos  | 20          |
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

O objetivo desta Sprint é expandir a base funcional do Focus com recursos que apoiem a organização e a evolução dos estudos do estudante, como ciclo de estudos, sugestões de estudo, revisões automáticas, metas semanais, priorização de pendências e acompanhamento de desempenho.

Nesta iteração, o foco está em funcionalidades que aumentam a inteligência do aplicativo e oferecem mais visibilidade sobre a rotina de estudos, mantendo a implementação distribuída entre os quatro membros da equipe.

## Histórias Planejadas da Sprint

| Item do Backlog              | Atividade                                                           | Issues | Pontos | Responsável             | Finalizada |
| ---------------------------- | ------------------------------------------------------------------- | ------ | ------ | ----------------------- | ---------- |
| Ciclo de Estudos             | Criar a estrutura base do fluxo de ciclo de estudos                 | #17    | 3      | Diogo Oliveira          | - [ ] Não  |
| Ciclo de Estudos             | Implementar persistência e consulta dos ciclos cadastrados          | #17    | 2      | Diogo Oliveira          | - [ ] Não  |
| Sugestão de Estudos          | Criar lógica inicial para sugerir próximas atividades de estudo     | #18    | 3      | Samuel Furtado          | - [ ] Não  |
| Sugestão de Estudos          | Exibir sugestões de estudo na interface do aplicativo               | #18    | 2      | Samuel Furtado          | - [ ] Não  |
| Revisões Automáticas         | Implementar regra de geração automática de revisões                 | #19    | 2      | Caio Victor             | - [ ] Não  |
| Revisões Automáticas         | Integrar revisões automáticas ao fluxo de planejamento              | #19    | 3      | Caio Victor             | - [ ] Não  |
| Metas Semanais               | Criar cadastro e edição de metas semanais                           | #20    | 2      | Vinicius Nunes          | - [ ] Não  |
| Metas Semanais               | Exibir progresso das metas semanais no aplicativo                   | #20    | 2      | Vinicius Nunes          | - [ ] Não  |

## Resumo dos Itens Selecionados

| Item do Backlog            | Issue | Pontos |
| -------------------------- | ----- | ------ |
| Ciclo de Estudos           | #17   | 5      |
| Sugestão de Estudos        | #18   | 5      |
| Revisões Automáticas       | #19   | 5      |
| Metas Semanais             | #20   | 4      |
| **Total**                  |       | **20** |

## Justificativa da Priorização

A Sprint prioriza funcionalidades que fortalecem a organização dos estudos e melhoram a experiência do estudante no uso contínuo do Focus.

O Ciclo de Estudos foi selecionado por ser um dos principais mecanismos de planejamento do aplicativo. A Sugestão de Estudos e as Revisões Automáticas ajudam a tornar a rotina mais inteligente e adaptativa, oferecendo suporte para tomada de decisão durante o uso. As Metas Semanais foram incluídas para dar ao estudante uma visão clara de evolução e compromisso com a rotina planejada.

As demais histórias do backlog atualizado, como Priorização de Pendências, Dashboard de Desempenho, Histórico de Sessões, Tempo por Disciplina, Feedback Pós-Estudo, Sistema de Recompensas, Índice de Saúde Acadêmica, Alertas de Disciplinas e Equilíbrio de Estudos, foram mantidas para próximas iterações, pois dependem da consolidação dessas bases funcionais.

## Estimativa das Atividades

A estimativa foi feita considerando complexidade técnica, esforço de implementação e integração com o restante do sistema.

| Pontuação | Critério utilizado                                                     |
| --------- | ---------------------------------------------------------------------- |
| 2 pontos  | Atividade simples, com baixo risco e pouca integração                 |
| 3 pontos  | Atividade moderada, com alguma regra ou integração                    |
| 5 pontos  | Funcionalidade mais complexa, envolvendo regra de negócio ou fluxo    |

## Relação com a Arquitetura do Sistema

As atividades planejadas seguem a arquitetura em camadas definida para o Focus.

A camada de apresentação será utilizada nas telas de ciclo de estudos, sugestões, revisões automáticas e metas semanais. A camada de aplicação será responsável por coordenar os fluxos e atualizar o estado da interface. A camada de domínio concentrará as regras de estudo, como geração de revisões, organização de ciclos e definição de metas. A camada de dados será usada para persistência local das informações. A infraestrutura será utilizada nas integrações necessárias para suportar a evolução dessas funcionalidades.

## Sprint Review

### Planejado

- Criar a base do ciclo de estudos;
- Implementar sugestões de estudo;
- Automatizar revisões;
- Permitir cadastro de metas semanais;
- Exibir o progresso da rotina de estudos.

### Implementado

_A preencher ao final da Sprint._

## Sprint Retrospective

### Problemas

_A preencher ao final da Sprint._

### Pontos positivos

_A preencher ao final da Sprint._

### Ações de melhoria

_A preencher ao final da Sprint._