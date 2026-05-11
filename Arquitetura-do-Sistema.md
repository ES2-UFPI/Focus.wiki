# Arquitetura: Visão Geral

## 1. Contexto do Sistema

O **Focus** é um aplicativo mobile voltado ao planejamento e acompanhamento da rotina de estudos.

O sistema permite que o estudante organize matérias, tarefas acadêmicas, provas, sessões de estudo, metas individuais, desempenho, grupos de estudo, ranking e notificações. Também há necessidade de persistência local e sincronização com um backend remoto, principalmente para funcionalidades ligadas a conta, grupos, metas coletivas e ranking.

A arquitetura foi definida considerando esse contexto. O sistema precisa separar bem a interface, os fluxos da aplicação, as regras de negócio, o acesso a dados e os recursos técnicos externos. Essa separação evita que funcionalidades importantes, como cálculo de desempenho, conclusão de sessões ou atualização de metas, fiquem espalhadas pelas telas ou misturadas com detalhes de banco de dados e API.

---

## 2. Escolha Arquitetural

O padrão adotado para o Focus é uma **arquitetura em camadas**.

Essa escolha atende bem ao projeto porque o aplicativo possui interface mobile, regras próprias de funcionamento, persistência local, comunicação com backend e possibilidade de evolução futura. Com essa organização, cada parte do sistema possui uma responsabilidade definida e as mudanças tendem a ficar mais isoladas.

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

A divisão em camadas também facilita o desenvolvimento pela equipe. A interface pode evoluir sem alterar diretamente regras de negócio; o armazenamento pode mudar sem exigir reescrita das telas; e a comunicação com serviços externos fica concentrada na infraestrutura.

---

## 3. Camadas da Aplicação

### 3.1 Camada de Apresentação

A camada de apresentação corresponde à interface mobile do Focus, implementada com **Flutter**.

Ela reúne as telas e componentes usados pelo estudante para acessar tarefas, provas, sessões de estudo, metas, desempenho, grupos e notificações. Essa camada recebe as interações do usuário e envia eventos para a camada de aplicação.

Exemplos de ações enviadas pela apresentação:

- iniciar uma sessão de estudo;
- concluir uma tarefa;
- visualizar desempenho;
- criar uma meta;
- acessar um grupo;
- consultar notificações.

A interface não deve concentrar regras de negócio. Seu papel é exibir informações, capturar ações e refletir o estado atual da aplicação.

### 3.2 Camada de Aplicação

A camada de aplicação coordena os fluxos do sistema.

Ela recebe as ações vindas da interface, organiza o caso de uso correspondente e aciona as regras ou repositórios necessários. No Focus, essa camada é importante porque várias ações envolvem mais de uma etapa.

Por exemplo, ao concluir uma sessão de estudo, o sistema precisa registrar a sessão, atualizar seu status, salvar os dados, recalcular o desempenho e atualizar a interface.

O **Provider** será usado nessa camada para gerenciamento de estado, permitindo que as telas sejam notificadas quando informações importantes forem alteradas.

### 3.3 Camada de Domínio

A camada de domínio concentra as regras centrais do Focus.

Nela ficam as decisões relacionadas ao funcionamento do sistema, como:

- status de tarefas;
- conclusão de sessões de estudo;
- cálculo de progresso;
- atualização de metas;
- métricas de desempenho;
- regras de grupos;
- metas coletivas;
- ranking.

Essa camada representa o comportamento principal da aplicação. Por isso, ela não deve depender diretamente de telas, banco de dados, API ou serviços externos.

Manter essas regras no domínio reduz duplicação de lógica e evita comportamentos diferentes para a mesma regra em partes distintas do aplicativo.

### 3.4 Camada de Dados

A camada de dados intermedia o acesso às informações do sistema.

No Focus, essa camada será organizada por meio de repositórios, como:

- repositório de tarefas;
- repositório de provas;
- repositório de sessões de estudo;
- repositório de metas;
- repositório de desempenho;
- repositório de grupos;
- repositório de notificações.

Esses repositórios permitem que as camadas superiores solicitem dados sem depender diretamente da origem dessas informações.

Uma sessão de estudo, por exemplo, pode estar salva localmente no SQLite ou sincronizada com o backend. Para o domínio, isso não deve fazer diferença. Ele solicita a informação ao repositório, e a camada de dados resolve de onde ela vem ou onde será salva.

### 3.5 Camada de Infraestrutura

A camada de infraestrutura concentra os recursos técnicos usados pelo sistema.

No Focus, essa camada pode incluir:

- banco de dados local;
- comunicação com API REST;
- autenticação;
- banco remoto;
- serviços de notificação;
- mecanismos de sincronização.

Essa camada existe porque algumas funcionalidades dependem de recursos fora do aplicativo mobile. Grupos de estudo, ranking, metas coletivas e sincronização entre dispositivos precisam de backend remoto. Já lembretes de tarefas, provas e sessões planejadas dependem de serviços de notificação.

Ao manter esses recursos isolados na infraestrutura, o restante da aplicação não fica preso a detalhes técnicos específicos.

---

## 4. Módulos e Subsistemas

Além da divisão em camadas, o Focus será organizado em módulos funcionais.

Os módulos representam áreas do sistema com responsabilidades relacionadas. Essa organização facilita a manutenção porque cada parte do sistema passa a ter um escopo mais claro.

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

Essa divisão ajuda a evitar que responsabilidades diferentes fiquem misturadas. Alterações no ranking, por exemplo, não devem afetar diretamente o cadastro de tarefas. Da mesma forma, mudanças na autenticação não devem interferir no cálculo de desempenho.

---

## 5. Comunicação entre Camadas

A comunicação entre as camadas segue um fluxo definido.

A apresentação envia ações para a aplicação. A aplicação coordena o caso de uso. O domínio aplica as regras necessárias. A camada de dados busca ou salva informações. A infraestrutura executa os detalhes técnicos, como banco local, API ou notificações.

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

Esse fluxo evita acesso direto entre tela, banco de dados e serviços externos. No Focus, isso é importante porque uma mesma ação pode envolver vários módulos.

Exemplo de fluxo:

```text
O estudante conclui uma sessão de estudo.
A apresentação envia essa ação para a aplicação.
A aplicação coordena o caso de uso.
O domínio valida e atualiza os dados da sessão.
A camada de dados persiste a alteração.
O desempenho é recalculado com base na sessão concluída.
A interface exibe o progresso atualizado.
```

Mesmo quando uma funcionalidade envolve mais de um módulo, a comunicação deve respeitar as camadas definidas.

---

## 6. Bibliotecas, Serviços e Sistemas Externos

As tecnologias do Focus foram escolhidas de acordo com as necessidades do projeto.

No aplicativo mobile, será utilizado **Flutter** com **Dart**, permitindo o desenvolvimento da interface em uma única base de código. O **Provider** será usado para gerenciamento de estado, por ser suficiente para a complexidade inicial do sistema.

Para armazenamento local, será utilizado **SQLite** com **sqflite**, permitindo cache e suporte offline parcial para dados como tarefas, sessões planejadas e histórico de estudos.

A comunicação com o backend será feita por meio de uma **API REST**. Essa abordagem atende às funcionalidades de autenticação, sincronização, grupos de estudo, ranking e metas coletivas.

As notificações serão tratadas como recurso de infraestrutura, permitindo lembretes de tarefas, provas e sessões mesmo quando o aplicativo não estiver aberto.

---

