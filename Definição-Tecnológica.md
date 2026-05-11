# Definição Tecnológica

## Stack Tecnológica

| Área | Tecnologia | Justificativa |
|---|---|---|
| Aplicativo mobile | Flutter | Permite desenvolver o app mobile com uma única base de código e boa produtividade para a equipe |
| Linguagem mobile | Dart | Linguagem usada pelo Flutter, mantendo compatibilidade direta com o desenvolvimento do app |
| Gerenciamento de estado | Provider | Atende à necessidade de atualizar telas quando dados como sessões, metas e desempenho forem alterados |
| Banco local do aplicativo | SQLite com sqflite | Permite armazenar dados no dispositivo, oferecendo cache e suporte offline parcial |
| Backend | Django | Facilita o desenvolvimento da API, autenticação, regras do sistema e integração com banco de dados |
| API | Django REST Framework | Permite expor os dados do backend por meio de endpoints REST para comunicação com o app |
| Banco de dados do backend | PostgreSQL | Atende bem aos dados relacionais do sistema, como usuários, tarefas, sessões, grupos, metas e ranking |
| Ambiente local do backend | PostgreSQL com Docker Compose | Padroniza o banco de desenvolvimento e evita configuração manual em cada máquina da equipe |
| Documentação da API | drf-spectacular / Swagger | Facilita a visualização e o teste dos endpoints durante a integração entre backend e mobile |
| Ambiente de desenvolvimento | Docker Compose | Permite subir backend e banco de dados de forma padronizada para todos os integrantes da equipe |