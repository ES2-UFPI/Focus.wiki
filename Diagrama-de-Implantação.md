# Arquitetura: Diagrama de Implantação

## 1. Diagrama de Implantação

O diagrama de implantação apresenta como as partes do Focus são distribuídas fisicamente entre o dispositivo do estudante, o servidor da aplicação e o serviço externo de notificações push.

```mermaid
flowchart LR
    subgraph MOBILE[Dispositivo do Estudante]
        UI[Camada de Apresentação<br/>Flutter]
        APP[Camada de Aplicação<br/>Provider]
        DOMAIN[Camada de Domínio<br/>Regras locais]
        DATA[Camada de Dados<br/>Repositórios]
        LOCALDB[(SQLite Local<br/>Cache)]
        OS[Sistema Operacional<br/>do Celular]
    end

    subgraph SERVER[Servidor da Aplicação]
        API[Backend REST]
        AUTH[Autenticação]
        SERVICES[Serviços de Domínio]
        REMOTEDB[(Banco Remoto)]
    end

    subgraph EXTERNAL[Serviço Externo]
        PUSH[Serviço de Notificações Push]
    end

    UI --> APP
    APP --> DOMAIN
    DOMAIN --> DATA
    DATA --> LOCALDB
    DATA <-->|HTTPS/JSON| API

    API --> AUTH
    API --> SERVICES
    SERVICES --> REMOTEDB

    SERVICES --> PUSH
    PUSH --> OS
    OS --> UI
```

## 2. Dispositivo do Estudante

No dispositivo do estudante roda o aplicativo mobile do Focus. Nele ficam a camada de apresentação, a camada de aplicação, parte da camada de domínio, a camada de dados e o armazenamento local.

A camada de apresentação é responsável pelas telas do app, feitas em Flutter. A camada de aplicação controla o estado e coordena as ações do usuário, utilizando Provider. A camada de domínio executa regras locais simples, como validações de sessões, tarefas, metas e lembretes.

A camada de dados é representada pelos repositórios. Eles fazem a ponte entre o restante do aplicativo e as fontes de dados. No celular, os repositórios podem acessar o SQLite local para cache e suporte offline parcial.

O SQLite local não é o banco principal do sistema colaborativo. Ele funciona como armazenamento local para melhorar desempenho, permitir consulta offline parcial e guardar dados temporários até a sincronização com o backend.

## 3. Servidor da Aplicação

No servidor remoto ficam os componentes responsáveis pelas funcionalidades que não podem depender apenas do celular do usuário.

O backend REST recebe requisições do aplicativo mobile via HTTPS/JSON. Ele processa operações relacionadas à conta, sincronização, grupos de estudo, metas coletivas, ranking e dados compartilhados entre participantes.

O serviço de autenticação identifica os estudantes e controla o acesso à conta. Isso permite que o usuário acesse seus dados em mais de um dispositivo e recupere informações ao trocar de aparelho.

Os serviços de domínio no servidor concentram regras que envolvem dados compartilhados. Por exemplo: atualização de metas coletivas, cálculo de ranking do grupo, registro de participação em sessões coletivas e sincronização entre usuários.

O banco remoto armazena dados que precisam estar disponíveis entre dispositivos e participantes, como contas, grupos, sessões sincronizadas, metas, rankings e informações compartilhadas.

## 4. Serviço de Notificações Push

O Focus utiliza um serviço externo de notificações push para enviar lembretes diretamente ao celular do estudante. Essas notificações aparecem no sistema operacional do dispositivo, mesmo quando o aplicativo não está aberto.

Esses lembretes podem estar relacionados a sessões de estudo planejadas, provas, tarefas próximas do prazo, metas ou atividades de grupos de estudo.

Apesar de ser representado como um serviço externo no diagrama de implantação, a notificação é exibida no próprio celular do usuário, como acontece em aplicativos mobile comuns. O serviço externo funciona apenas como mecanismo técnico de entrega da mensagem.

O backend pode acionar esse serviço quando for necessário avisar o estudante sobre algum evento importante. Por exemplo, quando uma sessão coletiva for marcada em um grupo de estudo, o backend envia a solicitação ao serviço de push, e esse serviço entrega a notificação ao celular dos participantes.

## 5. Comunicação entre os Nós

A comunicação entre o aplicativo mobile e o backend acontece por meio de requisições HTTPS/JSON.

O aplicativo envia ao backend dados como sessões concluídas, participação em grupos, atualizações de metas e alterações em dados sincronizados. O backend processa essas informações e atualiza o banco remoto.

O SQLite local é acessado diretamente apenas pelo aplicativo no dispositivo. Ele não é compartilhado entre usuários. Já o banco remoto é acessado apenas pelo backend, evitando que o aplicativo mobile consulte diretamente a base remota.

Fluxo simplificado para dados locais:

```text
Aplicativo Mobile
→ Camada de Dados / Repositórios
→ SQLite local
```

Fluxo simplificado para dados sincronizados:

```text
Aplicativo Mobile
→ Camada de Dados / Repositórios
→ Backend REST
→ Banco remoto
```

Fluxo simplificado para notificações:

```text
Backend REST
→ Serviço de Notificações Push
→ Sistema operacional do celular
→ Notificação exibida ao estudante
```

## 6. Relação com Requisitos

Essa implantação foi definida para atender aos requisitos funcionais e não funcionais do Focus.

| Requisito | Como a implantação atende |
|---|---|
| Acesso à conta em mais de um dispositivo | Os dados principais ficam associados à conta no backend e no banco remoto |
| Recuperação de dados ao trocar de aparelho | O usuário pode autenticar novamente e recuperar informações sincronizadas |
| Grupos de estudo | Os grupos ficam no backend e no banco remoto, permitindo acesso por vários estudantes |
| Metas coletivas | As metas precisam ser atualizadas e consultadas por todos os membros do grupo |
| Ranking gamificado | O ranking depende da participação dos membros e deve ser calculado com dados compartilhados |
| Lembretes e notificações | O serviço de notificações push permite enviar lembretes diretamente ao celular do estudante, mesmo com o app fechado |
| Desempenho local | O SQLite local pode manter cache e reduzir consultas repetidas ao backend |
| Uso offline parcial | Algumas informações podem ser consultadas ou registradas temporariamente no dispositivo |
| Segurança dos dados remotos | O aplicativo não acessa diretamente o banco remoto; a comunicação passa pelo backend |

## 7. Justificativa da Implantação

A presença do backend remoto é necessária porque o Focus não funciona apenas como um aplicativo individual local. Ele possui conta real, sincronização entre dispositivos, grupos de estudo, metas coletivas e ranking de participação.

Essas funcionalidades exigem dados compartilhados entre usuários. Por isso, não seria adequado manter toda a aplicação apenas com SQLite local no celular.

Ao mesmo tempo, o SQLite continua útil como cache local e apoio ao uso offline parcial. Assim, o aplicativo pode manter uma boa experiência no dispositivo, enquanto o backend garante sincronização, colaboração e recuperação dos dados.

O serviço de notificações push também é importante porque permite lembrar o estudante sobre tarefas, provas, sessões planejadas e eventos de grupo mesmo quando o aplicativo não está aberto.

```mermaid
flowchart TD
    A[Dados individuais simples] --> B[Podem usar cache local]
    C[Dados compartilhados] --> D[Precisam do backend]
    E[Grupos, metas coletivas e ranking] --> D
    F[Conta e sincronização] --> D
    G[Lembretes e avisos importantes] --> H[Serviço de notificações push]
```