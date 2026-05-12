# Tutoriais do Projeto Focus

## Lista de Tutoriais

| Nº | Tutorial | Tecnologia principal | Vídeo |
|---|---|---|---|
| 1 | Preparação do Ambiente | Git, Flutter, Python, Docker, Django | (https://youtu.be/YzzOEyAX7ho) |
| 2 | Persistência Back-end Servidor | Django, Django REST Framework, Docker, PostgreSQL | (https://youtu.be/VJEZ1rnEz7U) |
| 3 | Persistência Mobile Local | SQLite, sqflite | (https://drive.google.com/file/d/1qOznxa2QIGbTmxCFzQLQ-1erZlPgIx57/view?usp=drive_link) |
| 4 | Comunicação Flutter API | Flutter, HTTP, API REST | (https://www.youtube.com/watch?v=uxLfCIbKznE) |
| 5 | Aplicativo Flutter Básico | Flutter, Dart | [Adicionar link do vídeo]() |

---

# Tutorial 1: Preparação do Ambiente

## Objetivo

Preparar o ambiente de desenvolvimento do **Focus** e criar a estrutura inicial do projeto.

Ao final deste tutorial, o integrante deve ter:

- Git funcionando;
- VS Code instalado;
- Flutter funcionando;
- Android Studio e emulador configurados;
- Python funcionando;
- Docker funcionando;
- projeto Flutter criado em `mobile/`;
- projeto Django criado em `backend/`;
- PostgreSQL local rodando com Docker Compose.

---

## 1. Instalar as ferramentas

| Ferramenta | Link | Uso no projeto |
|---|---|---|
| Git | [Download do Git](https://git-scm.com/downloads) | Clonar o repositório e versionar o código |
| VS Code | [Download do VS Code](https://code.visualstudio.com/download) | Editor recomendado |
| Flutter SDK | [Instalação do Flutter](https://docs.flutter.dev/install) | Desenvolvimento do app mobile |
| Android Studio | [Download do Android Studio](https://developer.android.com/studio) | Android SDK e emulador |
| Python | [Download do Python](https://www.python.org/downloads/) | Desenvolvimento do backend |
| Docker Desktop | [Download do Docker Desktop](https://www.docker.com/get-started/) | Execução do PostgreSQL local |

---

## 2. Verificar instalações

### Git

```bash
git --version
```

Documentação: [Git Docs](https://git-scm.com/doc)

### Flutter

```bash
flutter --version
flutter doctor
```

Caso apareça pendência de licenças Android:

```bash
flutter doctor --android-licenses
```

Documentação: [Flutter Docs](https://docs.flutter.dev/)

### Python

```bash
python --version
pip --version
```

No Windows, também pode ser usado:

```bash
py --version
py -m pip --version
```

Documentação: [Python Docs](https://docs.python.org/3/)

### Docker

Com o Docker Desktop aberto:

```bash
docker --version
docker compose version
```

Documentação: [Docker Docs](https://docs.docker.com/)

---

## 3. Clonar o repositório

```bash
git clone <url-do-repositorio>
cd focus
```

Caso as pastas ainda não existam:

```bash
mkdir backend mobile docs
```

Estrutura inicial esperada:

```text
focus/
├── backend/
├── mobile/
├── docs/
└── README.md
```

---

## 4. Criar o projeto Flutter

O app mobile será criado na pasta `mobile`.

```bash
cd mobile
```

Se existir `.gitkeep`, ele pode ser removido:

```bash
rm .gitkeep
```

Criar o projeto Flutter:

```bash
flutter create .
```

Baixar dependências:

```bash
flutter pub get
```

Rodar o app:

```bash
flutter run
```

Documentações úteis:

- [Flutter Docs](https://docs.flutter.dev/)
- [Dart Docs](https://dart.dev/docs)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)

---

## 5. Criar o projeto Django

O backend será criado na pasta `backend`.

Voltar para a raiz:

```bash
cd ..
```

Entrar no backend:

```bash
cd backend
```

Se existir `.gitkeep`, ele pode ser removido:

```bash
rm .gitkeep
```

Criar ambiente virtual:

```bash
python -m venv venv
```

Ativar no Windows usando Git Bash:

```bash
source venv/Scripts/activate
```

Ativar no Windows usando CMD/PowerShell:

```bash
venv\Scripts\activate
```

Ativar no Linux/macOS:

```bash
source venv/bin/activate
```

Atualizar o `pip`:

```bash
python -m pip install --upgrade pip
```

Instalar dependências iniciais:

```bash
pip install django djangorestframework "psycopg[binary]" drf-spectacular
```

Salvar dependências:

```bash
pip freeze > requirements.txt
```

Criar projeto Django:

```bash
django-admin startproject config .
```

Criar app inicial:

```bash
python manage.py startapp tarefas
```

Rodar migrations iniciais:

```bash
python manage.py migrate
```

Rodar servidor:

```bash
python manage.py runserver
```

Acessar:

```text
http://127.0.0.1:8000/
```

Documentações úteis:

- [Django Docs](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [drf-spectacular](https://drf-spectacular.readthedocs.io/)

---

## 6. Criar PostgreSQL com Docker Compose

Voltar para a raiz do projeto:

```bash
cd ..
```

Criar o arquivo `docker-compose.yml`.

Configuração usada no projeto:

```yaml
services:
  db:
    image: postgres:16
    container_name: focus_postgres
    environment:
      POSTGRES_DB: focus_db
      POSTGRES_USER: focus_user
      POSTGRES_PASSWORD: focus_password
    ports:
      - "5433:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Subir o banco:

```bash
docker compose up -d
```

Verificar se está rodando:

```bash
docker ps
```

Parar o banco:

```bash
docker compose down
```

Parar o banco removendo também o volume:

```bash
docker compose down -v
```

Documentações úteis:

- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

---

## 7. Configurar Django com PostgreSQL

No arquivo `backend/config/settings.py`, alterar a configuração do banco para usar o PostgreSQL do Docker.

Configuração usada no projeto:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'focus_db',
        'USER': 'focus_user',
        'PASSWORD': 'focus_password',
        'HOST': 'localhost',
        'PORT': '5433',
    }
}
```

Rodar migrations usando PostgreSQL:

```bash
cd backend
```

Ativar o ambiente virtual, se necessário:

```bash
source venv/Scripts/activate
```

Executar:

```bash
python manage.py migrate
```

Rodar o servidor:

```bash
python manage.py runserver
```

---

## 8. Criar `.gitignore`

Na raiz do projeto, criar `.gitignore`.

Configuração usada no projeto:

```gitignore
# Flutter / Dart
mobile/.dart_tool/
mobile/build/
mobile/.pub-cache/
mobile/.pub/

# Android / Gradle
mobile/android/.gradle/
mobile/android/app/build/

# Python / Django
backend/.venv/
backend/venv/
backend/__pycache__/
backend/**/*.pyc
backend/.env
backend/db.sqlite3

# IDEs
.idea/
.vscode/
*.iml

# Sistema
.DS_Store
Thumbs.db
```

---

## 9. Configurar o interpretador Python no VS Code

Durante a preparação do ambiente, pode acontecer do Django estar instalado corretamente no terminal, mas o VS Code continuar mostrando erro de importação.

Para verificar se o Django está instalado:

```bash
python -m django --version
```

Se o comando retornar a versão do Django, o ambiente virtual está correto.

No VS Code:

```text
Ctrl + Shift + P
```

Procurar por:

```text
Python: Select Interpreter
```

Selecionar o interpretador do ambiente virtual:

```text
backend/venv/Scripts/python.exe
```

Depois recarregar a janela:

```text
Ctrl + Shift + P
Developer: Reload Window
```

Se ainda continuar, reiniciar o servidor de linguagem:

```text
Ctrl + Shift + P
Python: Restart Language Server
```

---

## Resultado esperado

Ao final, a estrutura deve estar parecida com:

```text
focus/
├── backend/
│   ├── config/
│   ├── tarefas/
│   ├── manage.py
│   └── requirements.txt
├── mobile/
│   ├── android/
│   ├── ios/
│   ├── lib/
│   ├── pubspec.yaml
│   └── test/
├── docs/
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## Problemas comuns

### 1. Docker não está rodando

#### Problema

Ao executar:

```bash
docker compose up -d
```

pode aparecer erro informando que o Docker não conseguiu se conectar ao Docker Engine.

#### Causa

Isso geralmente acontece quando o **Docker Desktop não está aberto** ou quando o serviço do Docker ainda não iniciou.

#### Solução

Abrir o **Docker Desktop** e aguardar até ele iniciar completamente.

Depois, testar:

```bash
docker info
```

Se o comando funcionar, executar novamente:

```bash
docker compose up -d
```

Caso continue com erro, reiniciar o WSL no PowerShell:

```powershell
wsl --shutdown
```

Depois abrir o Docker Desktop novamente.

---

### 2. Erro de autenticação no PostgreSQL

#### Problema

Ao executar:

```bash
python manage.py migrate
```

pode aparecer erro de autenticação com o usuário do banco.

#### Causa

Isso pode acontecer quando já existe um PostgreSQL local rodando na porta `5432` ou quando o volume antigo do Docker guarda credenciais diferentes das configuradas atualmente.

#### Solução

Verificar se existe processo usando a porta `5432`:

```bash
netstat -ano | findstr :5432
```

Caso exista conflito, usar a porta `5433` no Docker Compose:

```yaml
ports:
  - "5433:5432"
```

E no Django:

```python
'PORT': '5433',
```

Depois recriar o container e o volume:

```bash
docker compose down -v
docker compose up -d
```

Rodar novamente:

```bash
cd backend
python manage.py migrate
```

---

### 3. VS Code não reconhece o Django

#### Problema

Mesmo com o Django instalado, o VS Code pode mostrar aviso parecido com:

```text
Import "django.core.management" could not be resolved from source
```

#### Causa

Isso acontece quando o VS Code/Pylance está usando o Python global da máquina em vez do Python do ambiente virtual do projeto.

#### Solução

Confirmar que o Django está instalado no ambiente virtual:

```bash
python -m django --version
```

Selecionar o interpretador correto no VS Code:

```text
Ctrl + Shift + P
Python: Select Interpreter
```

Selecionar:

```text
backend/venv/Scripts/python.exe
```

Depois recarregar:

```text
Ctrl + Shift + P
Developer: Reload Window
```

---

### 4. Arquivos do Gradle travados ao limpar o projeto

#### Problema

Ao tentar limpar arquivos gerados do Flutter/Android, pode aparecer erro ao remover arquivos da pasta `.gradle`, especialmente arquivos `.lock`.

#### Causa

Isso acontece quando o Android Studio, Gradle, Java ou algum processo do Flutter ainda está usando esses arquivos.

#### Solução

Fechar:

- Android Studio;
- VS Code;
- emulador;
- terminais rodando Flutter ou Gradle.

Depois encerrar processos relacionados:

```bash
taskkill //F //IM java.exe
taskkill //F //IM javaw.exe
taskkill //F //IM gradle.exe
```

Tentar limpar novamente:

```bash
git clean -fd
```

Se ainda sobrar a pasta `.gradle`, remover manualmente:

```bash
rm -rf android/.gradle
```

---

# Tutorial 2: Persistência Back-end Servidor

## Objetivo

Criar e validar uma API REST para cadastrar, listar, editar e excluir tarefas de estudo.

Esse tutorial cobre a persistência no servidor usando:

- Django;
- Django REST Framework;
- PostgreSQL;
- Docker Compose.

A persistência no servidor significa que os dados ficam salvos no banco principal da aplicação, ou seja, no PostgreSQL usado pelo backend.

Fluxo validado neste tutorial:

```text
Cliente/Navegador
        ↓
API Django REST
        ↓
PostgreSQL no Docker
```

Documentações:

- [Django Docs](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [drf-spectacular](https://drf-spectacular.readthedocs.io/)

---

## 1. Subir o banco de dados

Na raiz do projeto:

```bash
docker compose up -d
```

Verificar se o container está rodando:

```bash
docker ps
```

O container esperado é:

```text
focus_postgres
```

---

## 2. Ativar ambiente virtual

Dentro de `backend`:

```bash
source venv/Scripts/activate
```

No Windows usando CMD/PowerShell:

```bash
venv\Scripts\activate
```

No Linux/macOS:

```bash
source venv/bin/activate
```

---

## 3. Instalar dependências necessárias

Caso ainda não estejam instaladas:

```bash
pip install django djangorestframework "psycopg[binary]" drf-spectacular
```

Salvar dependências:

```bash
pip freeze > requirements.txt
```

---

## 4. Configurar o Django

No arquivo `backend/config/settings.py`, devem estar configurados:

- `rest_framework`;
- `drf_spectacular`;
- app `tarefas`;
- conexão com PostgreSQL.

Configuração do banco usada no projeto:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'focus_db',
        'USER': 'focus_user',
        'PASSWORD': 'focus_password',
        'HOST': 'localhost',
        'PORT': '5433',
    }
}
```

---

## 5. Criar estrutura da API de tarefas

Neste tutorial foram criados/ajustados os arquivos responsáveis por:

- model da tarefa;
- serializer;
- viewset;
- rotas da API;
- documentação Swagger.

Arquivos envolvidos:

```text
backend/tarefas/models.py
backend/tarefas/serializers.py
backend/tarefas/views.py
backend/config/urls.py
```

A entidade usada no exemplo foi uma tarefa de estudo, contendo dados como:

- título;
- descrição;
- status de conclusão;
- data de criação.

---

## 6. Rodar migrations

Depois de criar ou alterar o model:

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 7. Rodar servidor

```bash
python manage.py runserver
```

A API ficará disponível em:

```text
http://127.0.0.1:8000/api/tarefas/
```

A documentação Swagger ficará disponível em:

```text
http://127.0.0.1:8000/api/docs/
```

---

## 8. Testar CRUD pela API

Com o uso do Django REST Framework, a API permite executar as operações básicas:

| Ação | Método HTTP | Endpoint |
|---|---|---|
| Listar tarefas | GET | `/api/tarefas/` |
| Criar tarefa | POST | `/api/tarefas/` |
| Visualizar tarefa | GET | `/api/tarefas/<id>/` |
| Editar tarefa inteira | PUT | `/api/tarefas/<id>/` |
| Editar parte da tarefa | PATCH | `/api/tarefas/<id>/` |
| Excluir tarefa | DELETE | `/api/tarefas/<id>/` |

Para editar ou excluir uma tarefa pela interface do navegador, acessar o endpoint específico da tarefa:

```text
http://127.0.0.1:8000/api/tarefas/1/
```

---

## Resultado esperado

Ao final, deve ser possível:

- criar tarefas pela API;
- listar tarefas cadastradas;
- editar tarefas;
- marcar tarefas como concluídas;
- excluir tarefas;
- visualizar os endpoints pela documentação da API.

---

## Problemas comuns

### 1. Erro ao importar `TarefaViewSet`

#### Problema

Ao executar:

```bash
python manage.py makemigrations
python manage.py migrate
```

pode aparecer erro informando que o Django não conseguiu importar `TarefaViewSet`.

#### Causa

Isso acontece quando o arquivo de rotas tenta importar uma classe que ainda não existe, está com nome diferente ou não foi criada corretamente.

#### Solução

Conferir se os arquivos da API existem:

```bash
ls tarefas
```

Arquivos esperados:

```text
models.py
serializers.py
views.py
```

Também conferir se o nome usado nas rotas é exatamente o mesmo nome criado na view.

Depois rodar novamente:

```bash
python manage.py makemigrations
python manage.py migrate
```

---

### 2. API retorna 404 na rota inicial `/`

#### Problema

Ao acessar:

```text
http://127.0.0.1:8000/
```

o Django pode retornar erro 404.

#### Causa

A rota inicial `/` não foi configurada no projeto. A API foi criada dentro de `/api/`.

#### Solução

Acessar a rota correta:

```text
http://127.0.0.1:8000/api/tarefas/
```

Ou a documentação:

```text
http://127.0.0.1:8000/api/docs/
```

---

### 3. Alterações no banco não aparecem

#### Problema

Depois de alterar o model, a API não reflete as mudanças.

#### Causa

As migrations podem não ter sido geradas ou aplicadas.

#### Solução

Executar:

```bash
python manage.py makemigrations
python manage.py migrate
```

Depois reiniciar o servidor:

```bash
python manage.py runserver
```

---

# Tutorial 3: Persistência Mobile Local

## Objetivo

Salvar tarefas localmente no aplicativo usando **SQLite** com **sqflite**.

Esse tutorial cobre persistência local no dispositivo/emulador.

A persistência local significa que os dados ficam salvos dentro do próprio app, mesmo sem depender diretamente do servidor naquele momento.

Fluxo validado neste tutorial:

```text
Flutter
   ↓
SQLite no dispositivo/emulador
```

Documentações:

- [Pacote sqflite](https://pub.dev/packages/sqflite)
- [Pacote path](https://pub.dev/packages/path)
- [Flutter SQLite Cookbook](https://docs.flutter.dev/cookbook/persistence/sqlite)

---

## 1. Entrar no projeto mobile

```bash
cd mobile
```

---

## 2. Adicionar dependências

```bash
flutter pub add sqflite path
```

Baixar dependências:

```bash
flutter pub get
```

---

## 3. Criar estrutura de persistência local

Neste tutorial foram criados/ajustados arquivos responsáveis por:

- abrir o banco local;
- criar tabela local de tarefas;
- inserir tarefas no SQLite;
- listar tarefas salvas localmente;
- exibir os dados em uma tela simples.

Arquivos envolvidos:

```text
mobile/lib/tarefa_database.dart
mobile/lib/main.dart
```

A tabela local usada no exemplo possui dados como:

- id;
- título;
- descrição;
- status de conclusão.

---

## 4. Rodar o app

Com o emulador aberto:

```bash
flutter devices
```

Executar:

```bash
flutter run
```

---

## 5. Validar persistência local

Para validar que a persistência local funcionou:

1. abrir o app no emulador;
2. adicionar uma tarefa local;
3. fechar e abrir novamente o app;
4. verificar se a tarefa continua salva.

---

## Resultado esperado

O app deve salvar e listar tarefas no banco local do dispositivo/emulador.

Esse tutorial valida que o app consegue manter dados localmente usando SQLite.

---

## Problemas comuns

### 1. Dependência não encontrada

#### Problema

O app acusa erro relacionado a `sqflite` ou `path`.

#### Solução

Executar dentro da pasta `mobile`:

```bash
flutter pub add sqflite path
flutter pub get
```

Depois rodar novamente:

```bash
flutter run
```

---

### 2. Dados antigos continuam aparecendo no app

#### Problema

Durante testes, dados antigos podem continuar aparecendo no app mesmo após alterações no código.

#### Causa

O banco SQLite fica salvo no emulador/dispositivo.

#### Solução

Limpar os dados do app no emulador ou desinstalar o aplicativo e rodar novamente.

Também é possível executar:

```bash
flutter clean
flutter pub get
flutter run
```

---

### 3. Emulador não aparece no Flutter

#### Problema

Ao rodar:

```bash
flutter devices
```

o emulador Android não aparece.

#### Solução

Listar emuladores disponíveis:

```bash
flutter emulators
```

Iniciar um emulador:

```bash
flutter emulators --launch Pixel_5
```

Depois conferir novamente:

```bash
flutter devices
```

Se ainda não aparecer, abrir o emulador pelo Android Studio em:

```text
Tools > Device Manager
```

---

# Tutorial 4: Comunicação Flutter API

## Objetivo

Validar a comunicação entre o aplicativo Flutter e a API Django.

Neste tutorial, a API Django já deve estar pronta. O foco é mostrar o aplicativo mobile consumindo o backend, listando, criando, editando, marcando como concluída e excluindo tarefas.

Esse tutorial cobre a comunicação entre aplicativo mobile e servidor.

Fluxo validado neste tutorial:

```text
Flutter no emulador
        ↓
API Django local
        ↓
PostgreSQL no Docker
```

Documentações:

- [Pacote HTTP](https://pub.dev/packages/http)
- [Django REST Framework](https://www.django-rest-framework.org/)

---

## 1. Pré-requisitos

Antes de iniciar, é necessário ter:

- PostgreSQL rodando via Docker Compose;
- API Django funcionando;
- endpoint de tarefas criado;
- projeto Flutter criado;
- service Flutter criado para consumir a API;
- tela Flutter criada para testar o CRUD;
- emulador Android configurado.

---

## 2. Subir o banco de dados

Na raiz do projeto:

```bash
docker compose up -d
```

Verificar se o container está rodando:

```bash
docker ps
```

---

## 3. Rodar o backend Django

Entrar no backend:

```bash
cd backend
```

Ativar o ambiente virtual:

```bash
source venv/Scripts/activate
```

Rodar o servidor permitindo acesso pelo emulador:

```bash
python manage.py runserver 0.0.0.0:8000
```

O uso de `0.0.0.0:8000` permite que o emulador Android consiga acessar o servidor local.

---

## 4. Ajustar `ALLOWED_HOSTS`

No arquivo `backend/config/settings.py`, o Django deve permitir acesso vindo do emulador.

Configuração usada:

```python
ALLOWED_HOSTS = ['localhost', '127.0.0.1', '10.0.2.2']
```

Sem essa configuração, o Django pode bloquear a requisição com erro de host inválido.

---

## 5. Testar a API no navegador

Acessar:

```text
http://127.0.0.1:8000/api/tarefas/
```

Se a API retornar a lista de tarefas, o backend está funcionando corretamente.

Caso não exista nenhuma tarefa, cadastrar uma tarefa pela própria interface do Django REST Framework.

---

## 6. Configurar comunicação HTTP no Flutter

Entrar no projeto mobile:

```bash
cd mobile
```

Adicionar o pacote HTTP:

```bash
flutter pub add http
```

Baixar dependências:

```bash
flutter pub get
```

No emulador Android, `localhost` aponta para o próprio emulador, e não para a máquina.

Por isso, no service Flutter, a URL usada deve ser:

```text
http://10.0.2.2:8000/api/tarefas/
```

O endereço `10.0.2.2` representa o localhost da máquina onde o Django está rodando.

---

## 7. Criar service e tela de validação

Neste tutorial foram criados/ajustados arquivos responsáveis por:

- representar a tarefa no Flutter;
- consumir a API Django via HTTP;
- listar tarefas vindas do servidor;
- criar tarefas com dados digitados pelo usuário;
- editar título, descrição e status de conclusão;
- marcar tarefa como concluída;
- excluir tarefa com confirmação;
- recarregar a lista após alterações;
- exibir mensagens de sucesso ou erro.

Arquivos envolvidos:

```text
mobile/lib/models/tarefa.dart
mobile/lib/services/tarefa_api_service.dart
mobile/lib/main.dart
```

A tela de validação permite testar o CRUD completo pelo app mobile.

---

## 8. Abrir o emulador Android

Listar emuladores disponíveis:

```bash
flutter emulators
```

Iniciar o emulador:

```bash
flutter emulators --launch Pixel_5
```

Verificar se foi detectado:

```bash
flutter devices
```

Caso o emulador apareça como `emulator-5554`, é possível rodar diretamente nele:

```bash
flutter run -d emulator-5554
```

Também é possível rodar sem especificar o dispositivo:

```bash
flutter run
```

---

## 9. Testar o CRUD pelo app

Com o app aberto no emulador, validar:

1. listar tarefas vindas da API;
2. criar uma tarefa pelo botão de adicionar;
3. conferir no navegador se a tarefa apareceu em `/api/tarefas/`;
4. editar título e descrição da tarefa pelo app;
5. marcar a tarefa como concluída;
6. conferir no navegador se a alteração foi refletida;
7. excluir a tarefa pelo app;
8. atualizar a API no navegador e confirmar que a tarefa foi removida.

---

## Resultado esperado

Ao final, o app Flutter deve conseguir:

- buscar tarefas no backend;
- criar tarefas no backend;
- editar tarefas no backend;
- marcar tarefas como concluídas;
- excluir tarefas do backend.

Esse tutorial valida a comunicação entre:

```text
Flutter
Django REST Framework
PostgreSQL
```

---

## Problemas comuns

### 1. API funciona no navegador, mas não no app

#### Problema

A API abre em:

```text
http://127.0.0.1:8000/api/tarefas/
```

mas o app mostra erro ao carregar tarefas.

#### Causa

No emulador Android, `127.0.0.1` ou `localhost` apontam para o próprio emulador, não para a máquina.

#### Solução

No Flutter, usar:

```text
http://10.0.2.2:8000/api/tarefas/
```

---

### 2. Erro `Invalid HTTP_HOST header`

#### Problema

No terminal do Django aparece erro parecido com:

```text
Invalid HTTP_HOST header: '10.0.2.2:8000'
```

#### Causa

O Django bloqueou o acesso porque `10.0.2.2` não está no `ALLOWED_HOSTS`.

#### Solução

No arquivo `backend/config/settings.py`, configurar:

```python
ALLOWED_HOSTS = ['localhost', '127.0.0.1', '10.0.2.2']
```

Depois parar e rodar o servidor novamente:

```bash
python manage.py runserver 0.0.0.0:8000
```

---

### 3. Backend rodando só em `127.0.0.1`

#### Problema

O backend funciona no navegador, mas o emulador não consegue acessar.

#### Causa

O servidor Django foi iniciado apenas com:

```bash
python manage.py runserver
```

#### Solução

Rodar aceitando conexões locais:

```bash
python manage.py runserver 0.0.0.0:8000
```

---

### 4. Emulador aparece em `flutter emulators`, mas não em `flutter devices`

#### Problema

O comando abaixo mostra o emulador:

```bash
flutter emulators
```

mas ele não aparece em:

```bash
flutter devices
```

#### Causa

O emulador existe, mas ainda não está ligado ou não foi detectado pelo Flutter.

#### Solução

Iniciar o emulador:

```bash
flutter emulators --launch Pixel_5
```

Aguardar abrir completamente e rodar:

```bash
flutter devices
```

Se ainda não aparecer, abrir pelo Android Studio:

```text
Tools > Device Manager
```

Ou verificar pelo ADB:

```bash
~/AppData/Local/Android/Sdk/platform-tools/adb.exe devices
```

---

### 5. Primeira execução do Flutter demora

#### Problema

Ao rodar:

```bash
flutter run
```

o terminal fica por bastante tempo em:

```text
Running Gradle task 'assembleDebug'...
```

#### Causa

Na primeira execução, o Flutter precisa baixar e preparar dependências do Android/Gradle.

#### Solução

Aguardar o processo terminar. Se finalizar com sucesso, o app será instalado no emulador.

---

### 6. Tela cria tarefa com dados fixos

#### Problema

A primeira versão da tela criava uma tarefa já preenchida ao clicar no botão de adicionar.

#### Causa

A tela estava usando dados fixos apenas para testar rapidamente o service.

#### Solução

Melhorar a tela para abrir um formulário de criação, permitindo digitar:

- título;
- descrição;
- status de conclusão.

---

### 7. Tela não permite editar tarefas

#### Problema

A tela inicial apenas listava tarefas, permitia criar tarefa fixa, marcar como concluída e excluir.

#### Causa

O service já possuía métodos de CRUD, mas a interface ainda não chamava a edição completa.

#### Solução

Adicionar opção de edição na tela, permitindo alterar:

- título;
- descrição;
- status de conclusão.

Depois de salvar, a tela deve chamar a atualização da tarefa e recarregar a lista.

---

# Tutorial 5: Aplicativo Flutter Básico

## Objetivo

Criar uma tela simples no Flutter para exibir tarefas de estudo.

Esse tutorial funciona como um exemplo inicial mais útil que um “Hello World”.

Ele serve para validar a estrutura básica de um app Flutter antes de integrar persistência, API ou gerenciamento de estado.

Documentações:

- [Flutter Docs](https://docs.flutter.dev/)
- [Dart Docs](https://dart.dev/docs)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)

---

## 1. Entrar no projeto mobile

```bash
cd mobile
```

---

## 2. Verificar dispositivos disponíveis

```bash
flutter devices
```

Caso queira usar o emulador Android:

```bash
flutter emulators
flutter emulators --launch Pixel_5
flutter devices
```

---

## 3. Rodar o app

```bash
flutter run
```

---

## 4. Criar tela simples de tarefas

Neste tutorial foi criada uma tela básica com:

- `MaterialApp`;
- `Scaffold`;
- `AppBar`;
- lista simples de tarefas;
- itens exibidos em tela.

Arquivo envolvido:

```text
mobile/lib/main.dart
```

A tela exibe tarefas fixas apenas para validar a construção inicial da interface.

---

## 5. Executar novamente

```bash
flutter run
```

---

## Resultado esperado

O app deve abrir no emulador, navegador ou desktop e exibir uma lista simples de tarefas de estudo.

Exemplo de resultado:

```text
Tarefas de Estudo

- Estudar Matemática
- Revisar Engenharia de Software
- Fazer exercícios de Banco de Dados
```

---

## Problemas comuns

### 1. Nenhum dispositivo Android aparece

#### Solução

Listar emuladores:

```bash
flutter emulators
```

Iniciar um emulador:

```bash
flutter emulators --launch Pixel_5
```

Verificar novamente:

```bash
flutter devices
```

---

### 2. Flutter pergunta qual dispositivo usar

#### Problema

Ao rodar:

```bash
flutter run
```

o Flutter pode listar Windows, Chrome, Edge e Android.

#### Solução

Selecionar o número correspondente ao emulador Android.

Também é possível rodar diretamente informando o dispositivo:

```bash
flutter run -d emulator-5554
```

---

### 3. Primeira execução demora

#### Causa

O Flutter pode precisar baixar dependências e preparar o build Android.

#### Solução

Aguardar o processo finalizar.

---

# Considerações Finais

Os tutoriais documentam o fluxo básico necessário para iniciar o desenvolvimento do Focus.

A sequência cobre:

1. preparação do ambiente;
2. persistência no servidor;
3. persistência local no app;
4. comunicação entre Flutter e API Django;
5. criação de uma interface Flutter básica.

Com isso, um novo integrante consegue configurar o ambiente, rodar o backend, usar banco de dados, executar o app mobile e validar a comunicação entre o aplicativo e a aplicação central.