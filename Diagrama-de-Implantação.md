# Arquitetura: Diagrama de Implantação

## 1. Diagrama de Implantação

O diagrama de implantação apresenta como as partes do Focus são distribuídas fisicamente entre o dispositivo do estudante, o servidor remoto e serviços externos.

```mermaid
flowchart LR
    subgraph MOBILE[Dispositivo do Estudante]
        UI[Camada de Apresentação<br/>Flutter]
        APP[Camada de Aplicação<br/>Provider]
        DOMAIN[Camada de Domínio<br/>Regras locais]
        DATA[Camada de Dados<br/>Repositórios]
        LOCALDB[(SQLite Local<br/>Cache)]
    end

    subgraph SERVER[Servidor da Aplicação]
        API[Backend REST]
        AUTH[Autenticação]
        SERVICES[Serviços de Domínio]
        REMOTEDB[(Banco Remoto)]
    end

    subgraph EXTERNAL[Serviços Externos]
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
    PUSH --> UI
```

## 2. Dispositivo do Estudante

No dispositivo do estudante roda o aplicativo mobile do Focus. Nele ficam a camada de apresentação, a camada de aplicação, parte das regras de domínio, os repositórios e o armazenamento local.

A camada de apresentação é responsável pelas telas do app, feitas em Flutter. A camada de aplicação controla o estado e coordena as ações do usuário, usando Provider. A camada de domínio executa regras locais simples, como validações de sessão, tarefas, metas e lembretes.

A camada de dados é representada pelos repositórios. Eles fazem a ponte entre o restante do aplicativo e as fontes de dados. No celular, os repositórios podem acessar o SQLite local para cache ou suporte offline parcial.

O SQLite local não é o banco principal do sistema colaborativo. Ele funciona como armazenamento local para melhorar desempenho, permitir consulta offline parcial e guardar dados temporários até a sincronização com o backend.

## 3. Servidor da Aplicação

No servidor remoto ficam os componentes responsáveis pelas funcionalidades que não podem depender apenas do celular do usuário.

O backend REST recebe requisições do aplicativo mobile via HTTPS/JSON. Ele processa operações relacionadas a conta, sincronização, grupos de estudo, metas coletivas, ranking e dados compartilhados entre participantes.

O serviço de autenticação identifica os estudantes e controla o acesso à conta. Isso permite que o usuário acesse seus dados em mais de um dispositivo e recupere informações ao trocar de aparelho.

Os serviços de domínio no servidor concentram regras que envolvem dados compartilhados. Por exemplo: atualização de metas coletivas, cálculo de ranking do grupo, registro de participação em sessões coletivas e sincronização entre usuários.

O banco remoto armazena dados que precisam estar disponíveis entre dispositivos e participantes, como contas, grupos, sessões sincronizadas, metas, rankings e informações compartilhadas.

## 4. Serviços Externos

Além do dispositivo e do servidor da aplicação, o Focus pode utilizar serviços externos.

O principal serviço externo previsto é o serviço de notificações push, responsável por enviar alertas ao estudante. Esses alertas podem estar relacionados a sessões de estudo planejadas, provas, tarefas próximas do prazo ou metas.

As notificações podem ser disparadas a partir do backend, principalmente quando envolvem dados sincronizados ou grupos. O dispositivo do estudante recebe essas notificações e as apresenta ao usuário.

## 5. Comunicação entre os Nós

A comunicação entre o aplicativo mobile e o backend acontece por meio de requisições HTTPS/JSON.

O aplicativo envia ao backend dados como sessões concluídas, participação em grupos, atualizações de metas e alterações em dados sincronizados. O backend processa essas informações e atualiza o banco remoto.

O SQLite local é acessado diretamente apenas pelo aplicativo no dispositivo. Ele não é compartilhado entre usuários. Já o banco remoto é acessado apenas pelo backend, evitando que o aplicativo mobile consulte diretamente a base remota.

Fluxo simplificado:

```text
Aplicativo Mobile
→ Repositórios
→ SQLite local, quando for dado local/cache

Aplicativo Mobile
→ Repositórios
→ Backend REST
→ Banco remoto, quando for dado sincronizado ou compartilhado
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
| Lembretes e notificações | O serviço de notificações push permite alertar o estudante mesmo fora do app |
| Desempenho local | O SQLite local pode manter cache e reduzir consultas repetidas ao backend |
| Uso offline parcial | Algumas informações podem ser consultadas ou registradas temporariamente no dispositivo |
| Segurança dos dados remotos | O aplicativo não acessa diretamente o banco remoto; a comunicação passa pelo backend |

## 7. Justificativa da Implantação

A presença do backend remoto é necessária porque o Focus não funciona apenas como um aplicativo individual local. Ele possui conta real, sincronização entre dispositivos, grupos de estudo, metas coletivas e ranking de participação.

Essas funcionalidades exigem dados compartilhados entre usuários. Por isso, não seria adequado manter toda a aplicação apenas com SQLite local no celular.

Ao mesmo tempo, o SQLite continua útil como cache local e apoio ao uso offline parcial. Assim, o aplicativo pode manter uma boa experiência no dispositivo, enquanto o backend garante sincronização, colaboração e recuperação dos dados.

```mermaid
flowchart TD
    A[Dados individuais simples] --> B[Podem usar cache local]
    C[Dados compartilhados] --> D[Precisam do backend]
    E[Grupos, metas coletivas e ranking] --> D
    F[Conta e sincronização] --> D
```