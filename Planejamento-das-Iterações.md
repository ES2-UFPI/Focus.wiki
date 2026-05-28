# Atalhos
 
- [1ª Iteração](#1-iteração)
# Histórico de revisões deste documento
 
| Data       | Versão | Descrição                                          | Ator           |
| ---------- | ------ | -------------------------------------------------- | -------------- |
| 13/05/2026 | 0.1    | Sprint 1: Planejamento inicial                     | Caio Victor    |
| 27/05/2026 | 0.2    | Sprint 1: Encerramento, review e retrospective     | Diogo Oliveira |
 
---
 
# 1ª Iteração
 
## Informações da Sprint
 
| Descrição        | Valor       |
| ---------------- | ----------- |
| Data de Início   | 19/05/2026  |
| Data de Término  | 28/05/2026  |
| Total de Pontos  | 34          |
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
 
O objetivo da primeira Sprint é implementar a base funcional inicial do Focus, permitindo que o estudante consiga acessar o aplicativo, iniciar uma rotina de estudos, utilizar um temporizador Pomodoro, planejar ciclos de estudo, receber lembretes e visualizar um resumo inicial do desempenho.
 
Foram priorizadas funcionalidades diretamente ligadas ao uso inicial do sistema pelo estudante, considerando o product backlog e a arquitetura definida para o projeto.
 
## Histórias Planejadas da Sprint
 
| Item do Backlog                          | Atividade                                                                              | Issues | Pontos | Responsável                       | Finalizada |
| ---------------------------------------- | -------------------------------------------------------------------------------------- | ------ | ------ | --------------------------------- | ---------- |
| Criação de Conta e Onboarding            | Criar telas iniciais de cadastro, login e apresentação do aplicativo                   | #8     | 3      | Vinicius Nunes                    | - [ ] Não  |
| Criação de Conta e Onboarding            | Implementar estrutura inicial de autenticação no backend com Django REST Framework     | #8     | 3      | Caio Victor                       | - [ ] Não  |
| Criação de Conta e Onboarding            | Manter sessão autenticada no aplicativo e preparar integração com Provider             | #8     | 2      | Caio Victor e Samuel Furtado      | - [ ] Não  |
| Temporizador Pomodoro Nativo             | Criar tela do temporizador Pomodoro com ações de iniciar, pausar, retomar e finalizar  | #1     | 3      | Samuel Furtado                    | - [ ] Não  |
| Temporizador Pomodoro Nativo             | Implementar lógica de estados da sessão de estudo usando o padrão State                | #1     | 3      | Samuel Furtado                    | - [ ] Não  |
| Temporizador Pomodoro Nativo             | Registrar sessão concluída para uso posterior no desempenho do estudante               | #1     | 2      | Diogo Oliveira                    | - [ ] Não  |
| Ciclo de Estudos                         | Criar modelos iniciais de `PlanoEstudo` e `SessaoPlanejada`                            | #5     | 3      | Diogo Oliveira                    | - [ ] Não  |
| Ciclo de Estudos                         | Implementar cadastro e consulta local de sessões planejadas com SQLite/sqflite         | #5     | 3      | Diogo Oliveira                    | - [ ] Não  |
| Ciclo de Estudos                         | Integrar sessão planejada com o temporizador Pomodoro                                  | #5     | 2      | Samuel Furtado e Diogo Oliveira   | - [ ] Não  |
| Lembretes Persistentes                   | Configurar serviço de notificações locais para lembretes de estudo                     | #2     | 3      | Vinicius Nunes                    | - [ ] Não  |
| Lembretes Persistentes                   | Implementar agendamento e cancelamento de lembretes vinculados a sessões planejadas    | #2     | 2      | Vinicius Nunes                    | - [ ] Não  |
| Dashboard de Desempenho                  | Criar tela inicial de dashboard com cards de resumo                                    | #3     | 2      | Caio Victor e Vinicius Nunes      | - [ ] Não  |
| Dashboard de Desempenho                  | Calcular métricas iniciais de desempenho, como horas estudadas e sessões concluídas    | #3     | 3      | Diogo Oliveira e Caio Victor      | - [ ] Não  |
 
## Resumo dos Itens Selecionados
 
| Item do Backlog                          | Issue | Pontos |
| ---------------------------------------- | ----- | ------ |
| Criação de Conta e Onboarding            | #8    | 8      |
| Temporizador Pomodoro Nativo             | #1    | 8      |
| Ciclo de Estudos                         | #5    | 8      |
| Lembretes Persistentes                   | #2    | 5      |
| Dashboard de Desempenho                  | #3    | 5      |
| **Total**                                |       | **34** |
 
## Justificativa da Priorização
 
A Sprint prioriza funcionalidades essenciais para que o estudante consiga começar a usar o Focus de forma prática. A criação de conta e onboarding permite o primeiro acesso ao sistema. O temporizador Pomodoro e o ciclo de estudos representam o núcleo da proposta do aplicativo, pois ajudam o usuário a organizar e executar sessões de estudo.
 
Os lembretes persistentes foram incluídos porque aumentam a utilidade do planejamento, avisando o estudante sobre sessões e tarefas importantes. O dashboard inicial foi selecionado para oferecer retorno visual do progresso, mesmo que ainda com métricas simples nesta primeira versão.
 
Funcionalidades como gamificação, ranking, grupos de estudo, recompensas e temas de visualização foram deixadas para iterações futuras, pois dependem de uma base funcional já implementada.
 
## Estimativa das Atividades
 
A estimativa foi feita utilizando Planning Poker, considerando complexidade técnica, esforço de implementação, integração com outras camadas e incertezas do desenvolvimento.
 
| Pontuação | Critério utilizado                                                          |
| --------- | --------------------------------------------------------------------------- |
| 2 pontos  | Atividade simples, com baixo risco e pouca integração                       |
| 3 pontos  | Atividade moderada, com alguma regra ou integração                          |
| 5 pontos  | Atividade mais complexa, envolvendo regra de negócio ou infraestrutura      |
| 8 pontos  | Funcionalidade maior, composta por várias atividades menores                |
 
## Relação com a Arquitetura do Sistema
 
As atividades planejadas seguem a arquitetura em camadas definida para o Focus.
 
A camada de apresentação será utilizada nas telas de cadastro, onboarding, Pomodoro, ciclo de estudos, lembretes e dashboard. A camada de aplicação será responsável por coordenar os fluxos e atualizar o estado da interface com Provider. A camada de domínio concentrará regras como estados da sessão de estudo, conclusão de sessões, progresso e métricas iniciais. A camada de dados será usada nos repositórios e no SQLite local. A infraestrutura será utilizada na autenticação, backend, banco local e notificações.
 
## Sprint Review
 
### Planejado
 
- Cadastro, login e onboarding inicial;
- Temporizador Pomodoro funcional;
- Registro básico de sessão de estudo;
- Criação e consulta de sessões planejadas;
- Lembretes locais para sessões de estudo;
- Dashboard inicial com resumo de desempenho.
### Implementado
 
_A preencher ao final da Sprint._
 
## Sprint Retrospective
 
### Problemas
 
_A preencher ao final da Sprint._
 
### Pontos positivos
 
_A preencher ao final da Sprint._
 
### Ações de melhoria
 
_A preencher ao final da Sprint._
 