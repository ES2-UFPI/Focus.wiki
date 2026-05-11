# Tutoriais do Projeto Focus

## 1. Objetivo

Esta página reúne os tutoriais básicos das tecnologias utilizadas no desenvolvimento do **Focus**.

Os tutoriais usam como exemplo principal uma funcionalidade simples de **tarefas de estudo**, permitindo demonstrar:

- preparação do ambiente;
- criação do backend;
- criação do aplicativo mobile;
- persistência no servidor;
- comunicação entre Flutter e API;
- persistência local;
- gerenciamento de estado;
- notificações locais.

Cada tutorial deve possuir uma videoaula correspondente.

---

## 2. Lista de Tutoriais

| Nº | Tutorial | Tecnologia principal | Vídeo |
|---|---|---|---|
| 1 | Preparação do Ambiente | Git, Flutter, Python, Docker, Django | [Adicionar link do vídeo]() |
| 2 | Backend com Django, DRF e PostgreSQL | Django, DRF, PostgreSQL | [Adicionar link do vídeo]() |
| 3 | Aplicativo Flutter Básico | Flutter, Dart | [Adicionar link do vídeo]() |
| 4 | Comunicação Flutter com API | Flutter, HTTP, API REST | [Adicionar link do vídeo]() |
| 5 | Persistência Local | SQLite, sqflite | [Adicionar link do vídeo]() |
| 6 | Gerenciamento de Estado | Provider | [Adicionar link do vídeo]() |
| 7 | Notificações Locais | flutter_local_notifications | [Adicionar link do vídeo]() |

---

# Tutorial 1: Preparação do Ambiente

## Objetivo

Preparar o ambiente de desenvolvimento do **Focus** e criar a estrutura inicial do projeto.

Ao final deste tutorial, o integrante deve ter:

- Flutter funcionando;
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

Verifique se as ferramentas foram instaladas corretamente.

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

Estrutura esperada:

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
python -m venv .venv
```

Ativar no Windows:

```bash
.venv\Scripts\activate
```

Ativar no Linux/macOS:

```bash
source .venv/bin/activate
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

Criar `docker-compose.yml`:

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
      - "5432:5432"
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

Documentações úteis:

- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

---

## 7. Configurar Django com PostgreSQL

No arquivo `backend/config/settings.py`, alterar `DATABASES` para:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'focus_db',
        'USER': 'focus_user',
        'PASSWORD': 'focus_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

Rodar migrations usando PostgreSQL:

```bash
cd backend
```

Ativar o ambiente virtual, se necessário:

```bash
.venv\Scripts\activate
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

Na raiz do projeto, criar `.gitignore`:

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

# Tutorial 2: Backend com Django, DRF e PostgreSQL

## Objetivo

Criar uma API REST simples para cadastrar, listar, editar e excluir tarefas de estudo.

Esse tutorial cobre a persistência no servidor usando **Django**, **Django REST Framework** e **PostgreSQL**.

Documentações:

- [Django Docs](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)

---

## 1. Ativar ambiente virtual

Dentro de `backend`:

```bash
.venv\Scripts\activate
```

No Linux/macOS:

```bash
source .venv/bin/activate
```

---

## 2. Configurar apps no Django

No arquivo `backend/config/settings.py`, adicionar os apps:

```python
INSTALLED_APPS = [
    # apps padrão do Django

    'rest_framework',
    'drf_spectacular',

    'tarefas',
]
```

Adicionar também a configuração do schema da API:

```python
REST_FRAMEWORK = {
    'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
}
```

---

## 3. Criar model de tarefa

Em `backend/tarefas/models.py`:

```python
from django.db import models

class Tarefa(models.Model):
    titulo = models.CharField(max_length=100)
    descricao = models.TextField(blank=True)
    concluida = models.BooleanField(default=False)
    criada_em = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.titulo
```

---

## 4. Criar serializer

Criar `backend/tarefas/serializers.py`:

```python
from rest_framework import serializers
from .models import Tarefa

class TarefaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Tarefa
        fields = '__all__'
```

---

## 5. Criar viewset

Em `backend/tarefas/views.py`:

```python
from rest_framework.viewsets import ModelViewSet
from .models import Tarefa
from .serializers import TarefaSerializer

class TarefaViewSet(ModelViewSet):
    queryset = Tarefa.objects.all().order_by('-criada_em')
    serializer_class = TarefaSerializer
```

---

## 6. Criar rotas da API

Em `backend/config/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from tarefas.views import TarefaViewSet

router = DefaultRouter()
router.register(r'tarefas', TarefaViewSet)

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include(router.urls)),

    path('api/schema/', SpectacularAPIView.as_view(), name='schema'),
    path('api/docs/', SpectacularSwaggerView.as_view(url_name='schema'), name='swagger-ui'),
]
```

---

## 7. Rodar migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 8. Rodar servidor

```bash
python manage.py runserver
```

A API ficará disponível em:

```text
http://127.0.0.1:8000/api/tarefas/
```

A documentação Swagger ficará em:

```text
http://127.0.0.1:8000/api/docs/
```

---

## Resultado esperado

Ao final, deve ser possível criar, listar, editar e excluir tarefas pela API.

---

# Tutorial 3: Aplicativo Flutter Básico

## Objetivo

Criar uma tela simples no Flutter para exibir tarefas de estudo.

Esse tutorial funciona como um exemplo inicial mais útil que um “Hello World”.

Documentações:

- [Flutter Docs](https://docs.flutter.dev/)
- [Dart Docs](https://dart.dev/docs)

---

## 1. Entrar no projeto mobile

```bash
cd mobile
```

---

## 2. Rodar o app

```bash
flutter run
```

---

## 3. Criar tela de tarefas

Substituir o conteúdo de `mobile/lib/main.dart` por:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const FocusApp());
}

class FocusApp extends StatelessWidget {
  const FocusApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Focus',
      theme: ThemeData(useMaterial3: true),
      home: const ListaTarefasPage(),
    );
  }
}

class ListaTarefasPage extends StatelessWidget {
  const ListaTarefasPage({super.key});

  final List<String> tarefas = const [
    'Estudar Matemática',
    'Revisar Engenharia de Software',
    'Fazer exercícios de Banco de Dados',
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Tarefas de Estudo')),
      body: ListView.builder(
        itemCount: tarefas.length,
        itemBuilder: (context, index) {
          return ListTile(
            leading: const Icon(Icons.task_alt),
            title: Text(tarefas[index]),
          );
        },
      ),
    );
  }
}
```

---

## 4. Executar novamente

```bash
flutter run
```

---

## Resultado esperado

O app deve exibir uma lista simples de tarefas de estudo.

---

# Tutorial 4: Comunicação Flutter com API

## Objetivo

Consumir a API criada no Django e exibir as tarefas no aplicativo Flutter.

Esse tutorial cobre a comunicação entre aplicativo mobile e servidor.

Documentações:

- [Pacote HTTP](https://pub.dev/packages/http)
- [Django REST Framework](https://www.django-rest-framework.org/)

---

## 1. Preparar o backend para acesso pelo app

No arquivo `backend/config/settings.py`, ajustar `ALLOWED_HOSTS` para ambiente local:

```python
ALLOWED_HOSTS = ['localhost', '127.0.0.1', '10.0.2.2']
```

Rodar o backend aceitando conexões locais:

```bash
python manage.py runserver 0.0.0.0:8000
```

Observação:

```text
No emulador Android, o endereço 10.0.2.2 representa o localhost da máquina.
```

---

## 2. Adicionar dependência HTTP no Flutter

Dentro de `mobile`:

```bash
flutter pub add http
```

---

## 3. Criar model de tarefa

Criar `mobile/lib/tarefa.dart`:

```dart
class Tarefa {
  final int id;
  final String titulo;
  final String descricao;
  final bool concluida;

  Tarefa({
    required this.id,
    required this.titulo,
    required this.descricao,
    required this.concluida,
  });

  factory Tarefa.fromJson(Map<String, dynamic> json) {
    return Tarefa(
      id: json['id'],
      titulo: json['titulo'],
      descricao: json['descricao'] ?? '',
      concluida: json['concluida'],
    );
  }
}
```

---

## 4. Criar serviço de API

Criar `mobile/lib/tarefa_api.dart`:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'tarefa.dart';

class TarefaApi {
  static const String baseUrl = 'http://10.0.2.2:8000/api/tarefas/';

  Future<List<Tarefa>> listarTarefas() async {
    final response = await http.get(Uri.parse(baseUrl));

    if (response.statusCode == 200) {
      final List dados = jsonDecode(response.body);
      return dados.map((json) => Tarefa.fromJson(json)).toList();
    }

    throw Exception('Erro ao carregar tarefas');
  }
}
```

---

## 5. Exibir tarefas da API

Substituir `mobile/lib/main.dart` por:

```dart
import 'package:flutter/material.dart';
import 'tarefa.dart';
import 'tarefa_api.dart';

void main() {
  runApp(const FocusApp());
}

class FocusApp extends StatelessWidget {
  const FocusApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Focus',
      theme: ThemeData(useMaterial3: true),
      home: const ListaTarefasApiPage(),
    );
  }
}

class ListaTarefasApiPage extends StatefulWidget {
  const ListaTarefasApiPage({super.key});

  @override
  State<ListaTarefasApiPage> createState() => _ListaTarefasApiPageState();
}

class _ListaTarefasApiPageState extends State<ListaTarefasApiPage> {
  final TarefaApi api = TarefaApi();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Tarefas da API')),
      body: FutureBuilder<List<Tarefa>>(
        future: api.listarTarefas(),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }

          if (snapshot.hasError) {
            return Center(child: Text('Erro: ${snapshot.error}'));
          }

          final tarefas = snapshot.data ?? [];

          return ListView.builder(
            itemCount: tarefas.length,
            itemBuilder: (context, index) {
              final tarefa = tarefas[index];

              return ListTile(
                title: Text(tarefa.titulo),
                subtitle: Text(tarefa.descricao),
                trailing: Icon(
                  tarefa.concluida ? Icons.check_circle : Icons.circle_outlined,
                ),
              );
            },
          );
        },
      ),
    );
  }
}
```

---

## Resultado esperado

O app deve buscar as tarefas cadastradas na API Django e exibir os dados na tela.

---

# Tutorial 5: Persistência Local com SQLite/sqflite

## Objetivo

Salvar tarefas localmente no aplicativo usando **SQLite** com **sqflite**.

Esse tutorial cobre persistência local no dispositivo.

Documentações:

- [Pacote sqflite](https://pub.dev/packages/sqflite)
- [Pacote path](https://pub.dev/packages/path)
- [Flutter SQLite Cookbook](https://docs.flutter.dev/cookbook/persistence/sqlite)

---

## 1. Adicionar dependências

Dentro de `mobile`:

```bash
flutter pub add sqflite path
```

---

## 2. Criar banco local

Criar `mobile/lib/tarefa_database.dart`:

```dart
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';

class TarefaDatabase {
  static Database? _database;

  Future<Database> get database async {
    if (_database != null) return _database!;

    final path = join(await getDatabasesPath(), 'focus.db');

    _database = await openDatabase(
      path,
      version: 1,
      onCreate: (db, version) {
        return db.execute('''
          CREATE TABLE tarefas(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            titulo TEXT NOT NULL,
            descricao TEXT,
            concluida INTEGER NOT NULL
          )
        ''');
      },
    );

    return _database!;
  }

  Future<void> inserirTarefa(String titulo, String descricao) async {
    final db = await database;

    await db.insert('tarefas', {
      'titulo': titulo,
      'descricao': descricao,
      'concluida': 0,
    });
  }

  Future<List<Map<String, dynamic>>> listarTarefas() async {
    final db = await database;
    return db.query('tarefas');
  }
}
```

---

## 3. Testar na interface

Substituir `mobile/lib/main.dart` por:

```dart
import 'package:flutter/material.dart';
import 'tarefa_database.dart';

void main() {
  runApp(const FocusApp());
}

class FocusApp extends StatelessWidget {
  const FocusApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Focus',
      theme: ThemeData(useMaterial3: true),
      home: const TarefasLocaisPage(),
    );
  }
}

class TarefasLocaisPage extends StatefulWidget {
  const TarefasLocaisPage({super.key});

  @override
  State<TarefasLocaisPage> createState() => _TarefasLocaisPageState();
}

class _TarefasLocaisPageState extends State<TarefasLocaisPage> {
  final database = TarefaDatabase();
  List<Map<String, dynamic>> tarefas = [];

  Future<void> carregarTarefas() async {
    final dados = await database.listarTarefas();

    setState(() {
      tarefas = dados;
    });
  }

  Future<void> adicionarTarefa() async {
    await database.inserirTarefa(
      'Estudar SQLite',
      'Salvar dados localmente no app',
    );

    await carregarTarefas();
  }

  @override
  void initState() {
    super.initState();
    carregarTarefas();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Tarefas Locais'),
      ),
      body: ListView.builder(
        itemCount: tarefas.length,
        itemBuilder: (context, index) {
          final tarefa = tarefas[index];

          return ListTile(
            title: Text(tarefa['titulo']),
            subtitle: Text(tarefa['descricao'] ?? ''),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: adicionarTarefa,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## Resultado esperado

O app deve salvar e listar tarefas no banco local do dispositivo.

---

# Tutorial 6: Gerenciamento de Estado com Provider

## Objetivo

Usar **Provider** para atualizar a interface quando a lista de tarefas for alterada.

Esse tutorial se relaciona com o padrão **Observer** definido na arquitetura.

Documentação:

- [Pacote Provider](https://pub.dev/packages/provider)

---

## 1. Adicionar Provider

Dentro de `mobile`:

```bash
flutter pub add provider
```

---

## 2. Criar provider de tarefas

Criar `mobile/lib/tarefa_provider.dart`:

```dart
import 'package:flutter/material.dart';

class TarefaProvider extends ChangeNotifier {
  final List<String> _tarefas = [];

  List<String> get tarefas => _tarefas;

  void adicionarTarefa(String titulo) {
    _tarefas.add(titulo);
    notifyListeners();
  }

  void removerTarefa(int index) {
    _tarefas.removeAt(index);
    notifyListeners();
  }
}
```

---

## 3. Registrar provider e consumir na tela

Substituir `mobile/lib/main.dart` por:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'tarefa_provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => TarefaProvider(),
      child: const FocusApp(),
    ),
  );
}

class FocusApp extends StatelessWidget {
  const FocusApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Focus',
      theme: ThemeData(useMaterial3: true),
      home: const TarefasProviderPage(),
    );
  }
}

class TarefasProviderPage extends StatelessWidget {
  const TarefasProviderPage({super.key});

  @override
  Widget build(BuildContext context) {
    final provider = context.watch<TarefaProvider>();

    return Scaffold(
      appBar: AppBar(title: const Text('Tarefas com Provider')),
      body: ListView.builder(
        itemCount: provider.tarefas.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(provider.tarefas[index]),
            trailing: IconButton(
              icon: const Icon(Icons.delete),
              onPressed: () => provider.removerTarefa(index),
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          context.read<TarefaProvider>().adicionarTarefa('Nova tarefa');
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## Resultado esperado

A tela deve atualizar automaticamente quando uma tarefa for adicionada ou removida.

---

# Tutorial 7: Notificações Locais

## Objetivo

Criar uma notificação local simples para lembrar o estudante de uma tarefa ou sessão de estudo.

Esse tutorial cobre uma tecnologia específica do Focus.

Documentação:

- [Pacote flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications)

---

## 1. Adicionar dependência

Dentro de `mobile`:

```bash
flutter pub add flutter_local_notifications
```

---

## 2. Configurar permissão no Android

No arquivo `mobile/android/app/src/main/AndroidManifest.xml`, adicionar a permissão dentro da tag `<manifest>`:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

Em versões recentes do Android, também pode ser necessário permitir notificações nas configurações do aplicativo.

---

## 3. Criar serviço de notificações

Criar `mobile/lib/notificacao_service.dart`:

```dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';

class NotificacaoService {
  final FlutterLocalNotificationsPlugin plugin =
      FlutterLocalNotificationsPlugin();

  Future<void> inicializar() async {
    const android = AndroidInitializationSettings('@mipmap/ic_launcher');

    const settings = InitializationSettings(
      android: android,
    );

    await plugin.initialize(settings);

    await plugin
        .resolvePlatformSpecificImplementation<
            AndroidFlutterLocalNotificationsPlugin>()
        ?.requestNotificationsPermission();
  }

  Future<void> mostrarNotificacao() async {
    const androidDetails = AndroidNotificationDetails(
      'focus_lembretes',
      'Lembretes do Focus',
      importance: Importance.high,
      priority: Priority.high,
    );

    const details = NotificationDetails(android: androidDetails);

    await plugin.show(
      1,
      'Hora de estudar',
      'Você tem uma tarefa de estudo pendente.',
      details,
    );
  }
}
```

---

## 4. Testar notificação na tela

Substituir `mobile/lib/main.dart` por:

```dart
import 'package:flutter/material.dart';
import 'notificacao_service.dart';

void main() {
  runApp(const FocusApp());
}

class FocusApp extends StatelessWidget {
  const FocusApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Focus',
      theme: ThemeData(useMaterial3: true),
      home: const NotificacaoPage(),
    );
  }
}

class NotificacaoPage extends StatefulWidget {
  const NotificacaoPage({super.key});

  @override
  State<NotificacaoPage> createState() => _NotificacaoPageState();
}

class _NotificacaoPageState extends State<NotificacaoPage> {
  final notificacaoService = NotificacaoService();

  @override
  void initState() {
    super.initState();
    notificacaoService.inicializar();
  }

  Future<void> mostrarNotificacao() async {
    await notificacaoService.mostrarNotificacao();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Notificações Locais'),
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: mostrarNotificacao,
          child: const Text('Mostrar notificação'),
        ),
      ),
    );
  }
}
```

---

## Resultado esperado

Ao clicar no botão, o aplicativo deve exibir uma notificação local.

---

# Checklist Final

Antes de enviar a atividade, verificar se a página possui:

| Item solicitado | Onde foi atendido |
|---|---|
| Preparação do ambiente | Tutorial 1 |
| Exemplo básico funcional | Tutorial 3 |
| Persistência no servidor | Tutorial 2 |
| Persistência local | Tutorial 5 |
| Comunicação com servidor | Tutorial 4 |
| Tecnologia específica do software | Tutorial 7 |
| Gerenciamento de estado | Tutorial 6 |
| Links de documentação e instalação | Ao longo dos tutoriais |
| Links das videoaulas | Tabela inicial |

---

# Link para Entrega

Após finalizar a página na Wiki, responder a atividade com:

```text
Link da Wiki dos Tutoriais: <colar-link-da-pagina>
```