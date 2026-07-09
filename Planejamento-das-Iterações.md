# Atalhos

- [1ª Iteração (Sprint I)](#1-iteração)
- [Retrospectiva e Documentação da Iteração I](#retrospectiva-e-documentação-da-iteração-i)

# Histórico de revisões deste documento

| Data       | Versão | Descrição | Ator |
| ---------- | ------- | ---------- | ---- |
| 27/05/2026 | 0.2 | Sprint 1: Planejamento da Sprint | Diogo Oliveira |

---

# 1ª Iteração

## Informações da Sprint

| Descrição | Valor |
| ---------- | ----- |
| Data de Início | 28/05/2026 |
| Data de Término | 11/06/2026 |
| Total de Pontos | 60 |
| Duração | 14 dias |
| Líder da Sprint | Diogo Oliveira |

---

## Papéis

| Papel | Nome |
| ------ | ---- |
| Líder da Sprint, Desenvolvedor e Revisor | Diogo Oliveira |
| Desenvolvedor e Revisor | Samuel Furtado |
| Desenvolvedor e Revisor | Caio Victor |
| Desenvolvedor e Revisor | Vinicius Nunes |

---

# Planejamento da Sprint

| Atividade | Issue | Pontos | Responsável | Finalizada |
| ---------- | ----- | ------- | ------------ | ----------- |
| Criar sessão de estudo | #169 | 1 | Diogo Oliveira | [X] |
| Ranking de disciplinas por horas | #172 | 3 | Diogo Oliveira | [X ] |
| Listar sessões da semana atual | #170 | 3 | Diogo Oliveira | [X ] |
| Desempenho de disciplina específica | #174 | 3 | Diogo Oliveira | [ ] |
| Dashboard completo de consistência | #171 | 5 | Diogo Oliveira | [ X ] |
| Modelagem e estrutura de eventos acadêmicos | #192 | 2 | Caio Victor | [ X ] |
| Validadores de segurança e consistência horária | #193 | 3 | Caio Victor | [ X ] |
| Desenvolvimento do endpoint de agenda cronológica | #194 | 5 | Caio Victor | [ X ] |
| Motor de recomendações de estudos | #195 | 5 | Caio Victor | [ X ] |
| Tela de atividades acadêmicas (frontend) | #197 | 4 | Samuel Furtado | [ X ] |
| Formulário de cadastro e edição de eventos (frontend) | #198 | 5 | Samuel Furtado | [ X ] |
| Grade semanal de eventos (frontend) | #199 | 4 | Samuel Furtado | [ X ] |
| Integração com API autenticada de eventos (frontend) | #200 | 2 | Samuel Furtado | [ X ] |
| o novo AppScaffold FRONT END | issue (#212) | 3 | Vinicius Nunes | [ ] |
| Biblioteca de Materiais para o novo AppScaffold | #207 | 3 | Vinicius Nunes | [ ] |
| Tela de Gerenciamento de Atividades Acadêmicas | #203 | 4 | Vinicius Nunes | [ ] |
| To-do List vinculada aos eventos de Atividades Acadêmicas | #214 | 5 | Vinicius Nunes | [ ] |

## Implementado

---

# Retrospectiva e Documentação da Iteração I

## Sprint Review

### O que foi planejado?

* Criar sessão de estudo (#169)
* Ranking de disciplinas por horas (#172)
* Listar sessões da semana atual (#170)
* Desempenho de disciplina específica (#174)
* Dashboard completo de consistência (#171)
* Modelagem e estrutura de eventos acadêmicos (#192)
* Validadores de segurança e consistência horária (#193)
* Desenvolvimento do endpoint de agenda cronológica (#194)
* Motor de recomendações de estudos (#195)
* Tela de atividades acadêmicas (frontend) (#197)
* Formulário de cadastro e edição de eventos (frontend) (#198)
* Grade semanal de eventos (frontend) (#199)
* Integração com API autenticada de eventos (frontend) (#200)
* Migração da Biblioteca de Materiais para o novo AppScaffold FRONT END (#212)
* Biblioteca de Materiais para o novo AppScaffold (#207)
* Tela de Gerenciamento de Atividades Acadêmicas (#203)
* To-do List vinculada aos eventos de Atividades Acadêmicas (#214)

### O que foi implementado?

* Criar sessão de estudo (#169)
* Ranking de disciplinas por horas (#172)
* Listar sessões da semana atual (#170)
* Dashboard completo de consistência (#171)
* Modelagem e estrutura de eventos acadêmicos (#192)
* Validadores de segurança e consistência horária (#193)
* Desenvolvimento do endpoint de agenda cronológica (#194)
* Motor de recomendações de estudos (#195)
* Tela de atividades acadêmicas (frontend) (#197)
* Formulário de cadastro e edição de eventos (frontend) (#198)
* Grade semanal de eventos (frontend) (#199)
* Integração com API autenticada de eventos (#200)

## Sprint Retrospective

### Problemas

* Falta de comunicação eficiente e organizada.
* Curva de aprendizado alta com algumas tecnologias.
* Problemas de configuração de ambiente.
* Conflitos de merge.

### Ações

* Melhorar a comunicação e o alinhamento entre os integrantes durante o desenvolvimento das atividades.
* Definir canais e práticas de comunicação para acompanhamento das tarefas e impedimentos.
* Compartilhar conhecimento sobre as tecnologias utilizadas no projeto para reduzir a curva de aprendizado.
* Realizar sessões de apoio e troca de conhecimento entre os integrantes da equipe.
* Documentar e padronizar o processo de configuração do ambiente de desenvolvimento.
* Atualizar a documentação do projeto sempre que houver alterações relevantes na configuração do ambiente.
* Realizar integrações mais frequentes das funcionalidades desenvolvidas.
* Revisar o fluxo de trabalho com Git para reduzir conflitos de merge e facilitar a resolução quando ocorrerem.

### Padrões de Projetos

#Factory e Strategy 
*A Factory cria a instância do objeto que você precisa.
*O Strategy diz: extraia cada variação de comportamento para uma classe própria, todas implementando a mesma interface. Quem usa só conhece a interface — não sabe (nem precisa saber) qual variante está rodando.

Arquivo do padrão de projeoto:
frontend/lib/widgets/insights/insight_evolution_card_strategy.dart.

abstract class EvolutionCardStrategy {
  bool supports(Insight insight);                    // "eu sei tratar esse insight?"
  EvolutionCardPresentation build(Insight insight);  // "então monte a apresentação"
}

class EvolutionCardStrategyResolver {
  final List<EvolutionCardStrategy> strategies;

  static const defaults = EvolutionCardStrategyResolver([
    HealthRoutineEvolutionStrategy(),
    PhoneUsageEvolutionStrategy(),
    StudyManagementEvolutionStrategy(),
    DefaultEvolutionCardStrategy(),   // fallback — sempre por último!
  ]);

  EvolutionCardPresentation resolve(Insight insight) {
    for (final strategy in strategies) {
      if (strategy.supports(insight)) return strategy.build(insight);
    }
    return const DefaultEvolutionCardStrategy().build(insight);
  }
}

O cliente

Em insight_evolution_view.dart:208:
final presentation = EvolutionCardStrategyResolver.defaults.resolve(insight);

Uma linha. O widget de evolução não tem nenhum if sobre tipos de insight — ele só pede a apresentação pronta e renderiza.

Vantagem:
1. Extensibilidade sem modificar código existente
2. Testabilidade isolada
Desvantagems:
1.Complexidade
2.Fluxo menos obvio de ler.

*Padrão Observer (Comportamental):

Os Subjects são os providers — classes que estendem ChangeNotifier (a implementação de subject do próprio Flutter): PomodoroProvider, AuthProvider, AppShellProvider... Veja pomodoro_provider.dart:48:

class PomodoroProvider extends ChangeNotifier {
  bool running = false;
  int remainingSeconds = 25 * 60;
  ...

Toda vez que o estado muda, ele chama notifyListeners() — só no PomodoroProvider há ~27 chamadas. O exemplo mais didático é o tick do timer: um Timer.periodic (linha 62) decrementa remainingSeconds a cada segundo e chama notifyListeners(), e o mostrador na tela se redesenha sozinho.

Os Observers são os widgets — nas telas, Consumer<PomodoroProvider> ou context.watch<PomodoroProvider>() inscrevem o widget na lista de listeners. Quando notifyListeners() dispara, o Flutter reconstrói só os widgets inscritos.

O ganho concreto: a tela do Pomodoro, o card de progresso semanal e o histórico observam o mesmo provider.

Vantage,:
"Prop Drilling"

O Histórico, o Card e a Tela Principal são independentes entre si. Eles não conversam entre si, eles conversam com a fonte da verdade

## 2ª Iteração

### Sprint Planning

| Descrição | Valor |
|-----------|-------|
| Data de Início |25/06/2026 |
| Data de Término |09/07/2026 |
| Total de Pontos | 74 |
| Duração |14 dias|
| Líder | Samuel Furtado |

### Funções

| Função | Nome |
|--------|------|
| Líder da Sprint, Desenvolvedor e Revisor | Samuel Furtado |
| Desenvolvedor e Revisor | Diogo Oliveira |
| Desenvolvedor e Revisor | Caio Victor |
| Desenvolvedor e Revisor | Vinicius Nunes |

### Planejamento da Sprint II

| História de Usuário | Atividade(s) | Issue | Pontos | Responsável | Finalizada |
|---------------------|-----------|-------|---------|-------------|------------|
| Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Criar a app Django `insights`; definir o contrato real de resposta compatível com o frontend; implementar o endpoint `GET /api/insights/`; estrutura de serviço, serializers e rotas; gate de amostra mínima (amostra/confiança). | [#272](https://github.com/ES2-UFPI/Focus/issues/272) | 5 | Samuel Furtado | [X] |
| Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Detecção dos padrões críticos/de atenção: duração ideal (queda de produtividade), viés de estimativa de tempo, taxa de furo (cancelamentos por horário), cramming (estudo concentrado antes de provas), ritmo de disciplina e equilíbrio de método. | [#273](https://github.com/ES2-UFPI/Focus/issues/273) | 5 | Samuel Furtado | [X] |
| Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Detecção dos bons padrões: melhor horário, melhor dia da semana, foco sem interrupções, sequência produtiva e progresso (redução de cancelamentos). | [#275](https://github.com/ES2-UFPI/Focus/issues/275) | 3 | Samuel Furtado | [X] |
| Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Histórico de evolução dos insights: endpoint `GET /api/insights/evolucao/` com as dimensões do estudo e comparações temporais (dashboard). | [#276](https://github.com/ES2-UFPI/Focus/issues/276) | 3 | Samuel Furtado | [X] |
| Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Feedback e ocultação temporária de insights: model `InsightFeedback`, endpoint `POST /api/insights/{id}/feedback/` e personalização determinística (ocultar/priorizar). | [#277](https://github.com/ES2-UFPI/Focus/issues/277) | 3 | Samuel Furtado | [X] |
| Acompanhamento do progresso da semana #23 | Implementação da tela de consistência semanal e integração com a API | #239 | 5 | Diogo Oliveira | [X] |
| Detecção de negligência da matéria #29 | Implementação de sistema de recomendação baseado nas metas semanais | #254 | 3 | Diogo Oliveira | [X] |
| Gerenciamento de carga horária #24 | Implementação da tela de planejamento semanal das disciplinas | #252 #253 | 5 | Diogo Oliveira | [X] |
| Feedback comparativo entre seções #28 | |  | 3 | Diogo Oliveira | [ ] |
|Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Criar o modelo de dados dos indicadores do aluno; criar os dados simulados (mock) para desenvolvimento e testes; criar o serviço responsável por buscar e organizar os dados de insights; criar a tela inicial do módulo de Insights; criar o card de insight; adicionar a entrada de Insights no menu lateral; integrar a tela de Insights à navegação principal do app. | [#247](https://github.com/ES2-UFPI/Focus/issues/247) | 3 | Caio Victor | [X] |
|Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245)| Criar o painel principal com a listagem de insights; implementar o feed priorizado, ordenando os insights por relevância; criar o resumo editorial com a contextualização geral do desempenho do aluno; criar a tira de indicadores-chave (KPIs); implementar a seção de recomendações de ação; implementar filtros por matéria; implementar ações rápidas sobre os insights; criar o modo calmo de visualização; criar a tela de configurações para ajustar as preferências de exibição | [#248](https://github.com/ES2-UFPI/Focus/issues/248) | 8 | Caio Victor | [X] |
|Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Criar a tela de detalhe de um insight específico; exibir o foco de estudo da semana na tela de detalhe; criar a visão de evolução do aluno ao longo do tempo; estudar e integrar uma biblioteca de gráficos; implementar o gráfico de destaque com o indicador principal; exibir as evidências que sustentam cada insight; ampliar a jornada de evolução com mais pontos de dados históricos. | [#249](https://github.com/ES2-UFPI/Focus/issues/249) | 8 | Caio Victor | [X] |
|Insights de Desempenho [#245](https://github.com/ES2-UFPI/Focus/issues/245) | Implementar o controle de feedback do aluno sobre cada insight; implementar a ação pré-preenchida a partir da recomendação recebida; preparar o serviço de dados para funcionar de forma assíncrona; implementar os estados de carregamento, erro e nova tentativa; ajustar o contraste visual do feedback negativo; mapear os dados coletados x calculados para a integração com o backend. | [#250](https://github.com/ES2-UFPI/Focus/issues/250) | 5 | Caio Victor | [X] |
| Melhorar tela de Atividade academicas.(Frontend,Backend,testes) | Criar/ajustar o modelo de dados das atividades acadêmicas; criar os dados simulados de provas, trabalhos, seminários e eventos acadêmicos para desenvolvimento e testes; criar o serviço responsável por buscar, filtrar e organizar as atividades por disciplina, data, tipo e status; melhorar a tela principal de Atividades Acadêmicas; criar/ajustar o card de atividade acadêmica; adicionar filtros de visualização por disciplina, prazo e tipo de atividade; tratar estados de carregamento, lista vazia e erro; integrar a tela de Atividades Acadêmicas à navegação principal do app; criar testes para validar o carregamento, organização e exibição das atividades.  | #224 | 3 | Vinicius Nunes |[X]|
| Implementar Pomodoro.(Frontend,Backend,testes) | Criar o modelo de dados da sessão Pomodoro; criar os dados simulados de ciclos de foco, pausa curta e pausa longa para desenvolvimento e testes; criar o serviço responsável por iniciar, pausar, retomar, finalizar e resetar o Pomodoro; criar a lógica de contagem de tempo e alternância entre foco e pausa; criar a tela principal do Pomodoro; criar o card/status da sessão Pomodoro; adicionar configuração de tempo de foco, pausa curta e pausa longa; adicionar alerta sonoro ou visual ao finalizar um ciclo; integrar o Pomodoro com a navegação principal do app; criar testes para validar o funcionamento do timer, mudança de estado e finalização da sessão.  | #225 | 3 | Vinicius Nunes |[X]|
| Criar a sessão de notas.(Frontend,Backend,testes)|  Criar o modelo de dados das notas de estudo do aluno; criar os dados simulados de notas separadas por disciplina, evento acadêmico e tipo de conteúdo; criar categorias específicas para notas universitárias, como Observações importantes, Dicas para prova, Artigos citados, Livros citados, Dicas profissionais e Cursos; criar o serviço responsável por criar, buscar, editar, excluir e organizar as notas; criar a tela inicial da sessão de Notas; criar a tela de criação e edição de nota; criar o card de nota com título, categoria, disciplina e data; adicionar filtros por disciplina, categoria e evento acadêmico; integrar a sessão de Notas à navegação principal do app; criar testes para validar criação, listagem, edição, exclusão e organização das notas. | #226 | 4 | Vinicius Nunes | [X] |
| Corrigir bugs das features,documentação.| Corrigir bugs identificados nas features já implementadas; revisar o funcionamento das telas de Atividades Acadêmicas, Pomodoro, Notas e Revisão Inteligente; ajustar problemas de navegação, exibição de dados, filtros, cards e integração entre módulos; corrigir falhas no backend relacionadas aos modelos, serviços, serializers, views e rotas; revisar e corrigir testes que estejam falhando; criar novos testes para validar os fluxos corrigidos; revisar a documentação das features implementadas; atualizar README, rotas da API, instruções de uso e descrição dos módulos; documentar os principais fluxos do frontend e backend; garantir que a aplicação esteja funcionando corretamente antes da entrega final.  | #227 | 5 | Vinicius Nunes | [X]|