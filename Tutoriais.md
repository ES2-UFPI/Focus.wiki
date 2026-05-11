# Tutoriais do Projeto Focus

## 1. Objetivo

Esta página reúne os tutoriais básicos das tecnologias utilizadas no desenvolvimento do **Focus**.

Os tutoriais seguem um exemplo único: **tarefas de estudo**.  
Esse exemplo permite demonstrar ambiente, backend, banco de dados, aplicativo mobile, comunicação com servidor, persistência local, gerenciamento de estado e notificações.

Cada tutorial deve conter também o link da videoaula correspondente.

---

## 2. Lista de Tutoriais

| Nº | Tutorial | Tecnologia principal | Vídeo |
|---|---|---|---|
| 1 | Preparação do Ambiente | Git, Flutter, Python, Docker | [Adicionar link do vídeo]() |
| 2 | Backend com Django, DRF e PostgreSQL | Django, DRF, PostgreSQL | [Adicionar link do vídeo]() |
| 3 | Aplicativo Flutter Básico | Flutter, Dart | [Adicionar link do vídeo]() |
| 4 | Comunicação Flutter com API | Flutter, HTTP, API REST | [Adicionar link do vídeo]() |
| 5 | Persistência Local | SQLite, sqflite | [Adicionar link do vídeo]() |
| 6 | Gerenciamento de Estado | Provider | [Adicionar link do vídeo]() |
| 7 | Notificações Locais | Flutter Local Notifications | [Adicionar link do vídeo]() |

---

# Tutorial 1: Preparação do Ambiente

## Objetivo

Preparar a máquina para desenvolver o **Focus**, instalando as ferramentas necessárias para mobile, backend, banco de dados e versionamento.

## Ferramentas necessárias

| Ferramenta | Uso no projeto |
|---|---|
| Git | Clonar o repositório e versionar o código |
| VS Code | Editor recomendado |
| Flutter SDK | Desenvolvimento do aplicativo mobile |
| Android Studio | Emulador Android e SDK |
| Python | Desenvolvimento do backend |
| Docker Desktop | Execução do PostgreSQL local |
| Docker Compose | Subir serviços do projeto de forma padronizada |

## Passo a passo

### 1. Verificar Git

```bash
git --version
```

### 2. Verificar Flutter

```bash
flutter --version
flutter doctor
```

Caso existam pendências relacionadas ao Android, configurar o Android Studio e executar:

```bash
flutter doctor --android-licenses
```

### 3. Verificar Python

```bash
python --version
pip --version
```

No Windows, também pode ser usado:

```bash
py --version
py -m pip --version
```

### 4. Verificar Docker

```bash
docker --version
docker compose version
```

### 5. Clonar o repositório

```bash
git clone <url-do-repositorio>
cd focus
```

Estrutura esperada:

```text
focus/
├── backend/
├── mobile/
├── docs/
└── README.md
```

## Resultado esperado

Ao final deste tutorial, o integrante deve conseguir executar comandos do Git, Flutter, Python e Docker.

---

# Tutorial 2: Backend com Django, DRF e PostgreSQL

## Objetivo

Criar uma API REST simples para cadastrar e listar tarefas de estudo, usando **Django**, **Django REST Framework** e **PostgreSQL**.

Esse tutorial cobre a persistência no servidor.

## Passo a passo

### 1. Criar ambiente virtual

Dentro da pasta `backend`:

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

### 2. Instalar dependências

```bash
pip install django djangorestframework psycopg[binary] drf-spectacular
```

Gerar o arquivo de dependências:

```bash
pip freeze > requirements.txt
```

### 3. Criar projeto Django

```bash
django-admin startproject config .
python manage.py startapp tarefas
```

### 4. Criar PostgreSQL com Docker Compose

Na raiz do projeto, criar o arquivo `docker-compose.yml`:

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

### 5. Configurar apps no Django

No arquivo `config/settings.py`, adicionar:

```python
INSTALLED_APPS = [
    # apps padrão do Django
    'rest_framework',
    'drf_spectacular',
    'tarefas',
]
```

Configurar o banco:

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

### 6. Criar model de tarefa

Em `tarefas/models.py`:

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

### 7. Criar serializer

Criar `tarefas/serializers.py`:

```python
from rest_framework import serializers
from .models import Tarefa

class TarefaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Tarefa
        fields = '__all__'
```

### 8. Criar viewset

Em `tarefas/views.py`:

```python
from rest_framework.viewsets import ModelViewSet
from .models import Tarefa
from .serializers import TarefaSerializer

class TarefaViewSet(ModelViewSet):
    queryset = Tarefa.objects.all().order_by('-criada_em')
    serializer_class = TarefaSerializer
```

### 9. Criar rotas

Em `config/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from tarefas.views import TarefaViewSet

router = DefaultRouter()
router.register(r'tarefas', TarefaViewSet)

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include(router.urls)),
]
```

### 10. Rodar migrations e servidor

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

A API ficará disponível em:

```text
http://127.0.0.1:8000/api/tarefas/
```

## Resultado esperado

Ao final deste tutorial, deve ser possível criar, listar, editar e excluir tarefas pela API.

---

# Tutorial 3: Aplicativo Flutter Básico

## Objetivo

Criar uma tela simples no Flutter para exibir tarefas de estudo.

Esse tutorial funciona como um exemplo inicial mais funcional que um “Hello World”.

## Passo a passo

### 1. Criar projeto Flutter

Dentro da pasta `mobile`:

```bash
flutter create .
```

### 2. Rodar o app

```bash
flutter run
```

### 3. Criar tela com lista de tarefas

Substituir o conteúdo de `lib/main.dart` por:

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

## Resultado esperado

Ao final deste tutorial, o app deve exibir uma lista simples de tarefas de estudo.

---

# Tutorial 4: Comunicação Flutter com API

## Objetivo

Consumir a API criada no Django e exibir as tarefas no aplicativo Flutter.

Esse tutorial cobre a comunicação entre aplicativo mobile e servidor.

## Passo a passo

### 1. Adicionar dependência HTTP

Dentro da pasta `mobile`:

```bash
flutter pub add http
```

### 2. Criar model de tarefa

Criar `lib/tarefa.dart`:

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

### 3. Criar serviço de API

Criar `lib/tarefa_api.dart`:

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

Observação:

```text
No emulador Android, usa-se 10.0.2.2 para acessar o localhost da máquina.
No navegador ou desktop, pode ser necessário usar localhost ou 127.0.0.1.
```

### 4. Exibir tarefas da API

Exemplo de tela:

```dart
import 'package:flutter/material.dart';
import 'tarefa.dart';
import 'tarefa_api.dart';

class ListaTarefasApiPage extends StatelessWidget {
  ListaTarefasApiPage({super.key});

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

## Resultado esperado

Ao final deste tutorial, o app deve buscar tarefas do Django e exibir os dados na tela.

---

# Tutorial 5: Persistência Local com SQLite/sqflite

## Objetivo

Salvar tarefas localmente no aplicativo usando **SQLite** com **sqflite**.

Esse tutorial cobre a persistência local no dispositivo.

## Passo a passo

### 1. Adicionar dependências

```bash
flutter pub add sqflite path
```

### 2. Criar banco local

Criar `lib/tarefa_database.dart`:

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

### 3. Uso esperado

A classe `TarefaDatabase` permite:

- criar o banco local;
- salvar tarefas no dispositivo;
- listar tarefas salvas.

## Resultado esperado

Ao final deste tutorial, o aplicativo deve conseguir armazenar tarefas localmente, mesmo sem comunicação com o servidor.

---

# Tutorial 6: Gerenciamento de Estado com Provider

## Objetivo

Usar **Provider** para atualizar a interface quando a lista de tarefas for alterada.

Esse tutorial se relaciona com o padrão **Observer** definido na arquitetura.

## Passo a passo

### 1. Adicionar Provider

```bash
flutter pub add provider
```

### 2. Criar provider de tarefas

Criar `lib/tarefa_provider.dart`:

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

### 3. Registrar provider no app

No `main.dart`:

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
    return const MaterialApp(
      home: TarefasProviderPage(),
    );
  }
}
```

### 4. Consumir provider na tela

```dart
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

## Resultado esperado

Ao final deste tutorial, a tela deve atualizar automaticamente quando uma tarefa for adicionada ou removida.

---

# Tutorial 7: Notificações Locais

## Objetivo

Criar uma notificação local simples para lembrar o estudante de uma tarefa ou sessão de estudo.

Esse tutorial cobre uma tecnologia específica do Focus.

## Passo a passo

### 1. Adicionar dependência

```bash
flutter pub add flutter_local_notifications
```

### 2. Criar serviço de notificações

Criar `lib/notificacao_service.dart`:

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

### 3. Usar a notificação no app

Exemplo de uso:

```dart
final notificacaoService = NotificacaoService();

await notificacaoService.inicializar();
await notificacaoService.mostrarNotificacao();
```

## Resultado esperado

Ao final deste tutorial, o aplicativo deve conseguir exibir uma notificação local simples para o estudante.

---

# Checklist Final

Antes de responder a atividade, verificar se a Wiki possui:

| Item solicitado | Onde foi atendido |
|---|---|
| Preparação do ambiente | Tutorial 1 |
| Exemplo básico funcional | Tutorial 3 |
| Persistência no servidor | Tutorial 2 |
| Persistência local | Tutorial 5 |
| Comunicação com servidor | Tutorial 4 |
| Tecnologia específica do software | Tutorial 7 |
| Gerenciamento de estado | Tutorial 6 |
| Links das videoaulas | Tabela inicial |

---

# Link para Entrega

Após finalizar a página na Wiki, responder a atividade com o link:

```text
Link da Wiki dos Tutoriais: <colar-link-da-pagina>
```