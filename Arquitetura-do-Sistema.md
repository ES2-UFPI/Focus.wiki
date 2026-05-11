# Arquitetura: Visão Geral

## 1. Visão Geral da Arquitetura

A arquitetura do **Focus** foi definida com base na necessidade de organizar um aplicativo que não se limita ao cadastro de tarefas, mas que também envolve planejamento de estudos, acompanhamento de sessões, cálculo de desempenho, metas, grupos, ranking, notificações e sincronização de dados.

Por esse motivo, a aplicação foi estruturada em camadas, separando responsabilidades de interface, fluxo da aplicação, regras de negócio, acesso a dados e infraestrutura. Essa divisão permite que o sistema evolua sem concentrar lógica importante nas telas ou acoplar diretamente as regras do aplicativo a detalhes técnicos, como banco local, API REST ou serviços externos.

O padrão adotado é uma **arquitetura em camadas**, pois ele atende bem ao contexto atual do projeto: um aplicativo mobile com regras de domínio próprias, necessidade de persistência local, possibilidade de operação parcialmente offline e integração futura com backend remoto.

```mermaid
flowchart TB
    A[Camada de Apresentação]
    B[Camada de Aplicação]
    C[Camada de Domínio]
    D[Camada de Dados]
    E[Camada de Infraestrutura]

    A <--> B
    B <--> C
    C <--> D
    D <--> E
```

Essa escolha também favorece a manutenção do projeto pela equipe, já que cada parte do sistema passa a ter um papel mais definido. Alterações na interface, nas regras de estudo, no armazenamento local ou na comunicação com servidor podem ser feitas com menor impacto sobre as demais partes da aplicação.

---

## 2. Camadas da Aplicação

### 2.1 Camada de Apresentação

A camada de apresentação será responsável pela interface mobile do **Focus**, implementada com **Flutter**. Ela concentra as telas e componentes visuais usados pelo estudante para interagir com funcionalidades como tarefas, sessões de estudo, metas, desempenho e grupos.

A decisão de manter essa camada restrita à exibição de dados e captura de ações evita que regras importantes fiquem espalhadas pela interface. No contexto do Focus, isso é importante porque funcionalidades como conclusão de sessão, cálculo de progresso e atualização de metas não devem depender diretamente da forma como uma tela foi construída.

Assim, a apresentação envia eventos para a camada de aplicação, como iniciar uma sessão, concluir uma tarefa, consultar desempenho ou acessar um grupo, mantendo a interface mais simples e substituível.

### 2.2 Camada de Aplicação

A camada de aplicação coordena os casos de uso do sistema. Ela recebe as ações vindas da interface, organiza o fluxo necessário e aciona as regras e repositórios adequados.

No Focus, essa camada é importante porque muitas funcionalidades envolvem mais de uma operação. Por exemplo, ao concluir uma sessão de estudo, o sistema pode precisar validar a sessão, registrar sua duração, atualizar o desempenho do estudante, salvar os dados e refletir essa alteração na interface.

O uso do **Provider** se encaixa nessa camada como mecanismo de gerenciamento de estado, permitindo que a interface acompanhe mudanças relevantes sem assumir a responsabilidade pelas regras do sistema.

### 2.3 Camada de Domínio

A camada de domínio concentra as regras centrais do **Focus**. É nela que ficam as decisões relacionadas ao funcionamento real da aplicação, como cálculo de progresso, status de tarefas, conclusão de sessões, metas individuais, metas coletivas, desempenho e ranking.

Essa separação é necessária porque o valor principal do Focus está justamente nessas regras. O sistema não é apenas uma interface para salvar dados; ele precisa interpretar a rotina do estudante e transformar registros de estudo em acompanhamento de evolução.

Ao manter essas regras no domínio, a aplicação evita duplicações e reduz o risco de comportamentos inconsistentes entre diferentes telas ou módulos.

### 2.4 Camada de Dados

A camada de dados será responsável por intermediar o acesso às informações do sistema por meio de repositórios. Esses repositórios permitem que as camadas superiores solicitem dados sem depender diretamente da origem dessas informações.

Essa escolha é importante para o Focus porque o projeto pode combinar armazenamento local, cache e dados remotos. Uma sessão de estudo, por exemplo, pode ser salva localmente e depois sincronizada com o backend. Para o domínio, o mais importante é obter ou persistir a informação; os detalhes de SQLite, API ou sincronização ficam isolados nas camadas inferiores.

Com isso, o sistema se torna mais preparado para mudanças futuras na estratégia de armazenamento.

### 2.5 Camada de Infraestrutura

A camada de infraestrutura concentra os recursos técnicos externos ou específicos de implementação, como banco local, API REST, autenticação, banco remoto e notificações.

No contexto do Focus, essa camada é necessária porque algumas funcionalidades dependem de recursos fora do aplicativo mobile. Grupos de estudo, ranking, metas coletivas, conta de usuário e sincronização entre dispositivos exigem comunicação com um backend remoto. Já lembretes de provas, tarefas e sessões planejadas dependem de serviços de notificação.

Ao isolar esses recursos na infraestrutura, o restante da aplicação não fica preso a uma tecnologia específica. Isso permite trocar ou adaptar ferramentas sem comprometer as regras principais do sistema.

---

## 3. Módulos e Subsistemas

Além da divisão em camadas, o Focus será organizado em módulos funcionais. Essa divisão não representa uma separação física obrigatória em aplicações diferentes, mas sim uma forma de agrupar responsabilidades relacionadas dentro do sistema.

A escolha por módulos ajuda a manter a arquitetura mais organizada, principalmente porque o Focus possui áreas com responsabilidades bem distintas: autenticação, rotina acadêmica, sessões de estudo, desempenho, grupos e notificações.

| Módulo / Subsistema | Responsabilidade geral |
|---|---|
| Acesso e Perfil | Gerencia conta, autenticação e dados básicos do estudante |
| Acadêmico | Organiza matérias, tarefas acadêmicas e provas |
| Planejamento de Estudos | Permite planejar sessões e visualizar a rotina de estudos |
| Sessões de Estudo | Controla execução, registro e conclusão das sessões |
| Desempenho | Calcula métricas, metas e evolução do estudante |
| Grupos de Estudo | Gerencia grupos, sessões coletivas, metas coletivas e ranking |
| Notificações | Envia lembretes sobre sessões, provas, tarefas e grupos |
| Persistência e Sincronização | Controla cache local, backend, banco remoto e sincronização |

Essa organização facilita a evolução do projeto porque cada módulo passa a ter um foco claro. Por exemplo, mudanças no ranking não devem afetar diretamente o cadastro de tarefas, assim como ajustes na autenticação não devem alterar a lógica de cálculo de desempenho.

---

## 4. Comunicação entre Camadas e Módulos

A comunicação entre as camadas segue um fluxo controlado, evitando que partes mais externas do sistema acessem diretamente detalhes internos ou técnicos. A interface aciona a aplicação; a aplicação coordena o caso de uso; o domínio aplica as regras necessárias; a camada de dados acessa ou salva informações; e a infraestrutura executa os detalhes técnicos.

```mermaid
flowchart LR
    UI[Apresentação]
    APP[Aplicação]
    DOM[Domínio]
    DATA[Dados]
    INFRA[Infraestrutura]

    UI --> APP
    APP --> DOM
    DOM --> DATA
    DATA --> INFRA

    INFRA --> DATA
    DATA --> DOM
    DOM --> APP
    APP --> UI
```

Essa comunicação foi definida dessa forma para evitar acoplamento direto entre tela, banco de dados e serviços externos. No Focus, isso é especialmente importante porque uma mesma ação pode afetar diferentes partes do sistema.

Por exemplo, ao concluir uma sessão de estudo, o sistema pode registrar a sessão, atualizar o desempenho, verificar metas e sincronizar os dados. Mesmo envolvendo mais de um módulo, esse fluxo deve passar pelas camadas adequadas, sem que uma tela ou módulo acesse diretamente a infraestrutura de outro.

Exemplo de fluxo:

```text
O estudante conclui uma sessão de estudo.
A apresentação envia essa ação para a aplicação.
A aplicação coordena o caso de uso de conclusão da sessão.
O domínio valida e atualiza as informações da sessão.
A camada de dados persiste a alteração.
O desempenho é recalculado com base nos dados atualizados.
A interface recebe o novo estado e exibe o progresso atualizado.
```

Dessa forma, os módulos podem colaborar entre si sem quebrar a organização arquitetural do sistema.

---

## 5. Bibliotecas, Serviços e Sistemas Externos

As tecnologias escolhidas para o **Focus** foram definidas com base nas necessidades atuais do projeto e na possibilidade de evolução futura da aplicação.

No aplicativo mobile, o **Flutter** será utilizado por permitir o desenvolvimento multiplataforma com uma única base de código. O **Dart** será a linguagem principal da aplicação, e o **Provider** será usado para gerenciamento de estado por atender bem ao nível de complexidade inicial do projeto.

Para armazenamento local, o uso de **SQLite** com **sqflite** é adequado porque o Focus pode se beneficiar de cache e suporte offline parcial, principalmente em funcionalidades como tarefas, sessões planejadas e histórico de estudos.

A comunicação com o backend será feita por meio de uma **API REST**. Essa escolha é suficiente para o escopo do projeto, pois permite integrar autenticação, sincronização, grupos de estudo, ranking e metas coletivas de forma clara e padronizada.

As notificações serão tratadas como serviço externo de infraestrutura, já que lembretes de provas, tarefas e sessões precisam funcionar mesmo quando o aplicativo não estiver aberto.

Essas bibliotecas e serviços não definem a regra de negócio do Focus. Eles dão suporte técnico à aplicação e, por isso, ficam isolados das decisões centrais do domínio.

---

## 6. Decisões Arquiteturais

A arquitetura proposta prioriza clareza, separação de responsabilidades e possibilidade de evolução. Considerando o escopo atual do Focus, uma arquitetura em camadas é suficiente para organizar o projeto sem adicionar complexidade desnecessária.

A aplicação não foi planejada como microsserviços, pois o sistema ainda possui um escopo inicial concentrado e uma equipe reduzida. Separar o backend em vários serviços neste momento aumentaria a complexidade de desenvolvimento, testes, deploy e comunicação entre partes do sistema sem trazer ganho proporcional.

Também não há necessidade inicial de uma arquitetura serverless, pois o Focus depende de fluxos contínuos de autenticação, sincronização, grupos, ranking e persistência de dados, que se encaixam melhor em uma API backend tradicional.

Dessa forma, a solução adotada mantém o projeto simples o suficiente para ser desenvolvido e mantido pela equipe, mas organizado o bastante para permitir crescimento futuro.

---

## 7. Considerações Finais

A arquitetura do Focus foi pensada para sustentar as principais necessidades do projeto: organização da rotina de estudos, acompanhamento de desempenho, interação entre estudantes, notificações e sincronização de dados.

A separação em camadas evita que decisões de interface, regra de negócio e infraestrutura fiquem misturadas. Já a divisão em módulos funcionais facilita a leitura do sistema e a distribuição das responsabilidades entre as partes da aplicação.

Com essa organização, o Focus pode iniciar com uma estrutura mais simples, mas preparada para evoluir conforme novas funcionalidades forem adicionadas.
