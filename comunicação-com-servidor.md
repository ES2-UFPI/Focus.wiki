## Exemplo de Comunicação com Servidor

Este tutorial mostra como o app mobile **Focus** pode se comunicar com um servidor central usando requisições HTTP.

No **Focus**, essa comunicação será útil futuramente para sincronizar tarefas, sessões de estudo, cronograma e desempenho entre dispositivos. No MVP atual, o app funciona localmente, mas a arquitetura já foi pensada para permitir integração futura com um backend REST.

Neste exemplo, vamos demonstrar duas operações:

- **GET** → buscar dados do servidor;
- **POST** → enviar dados para o servidor.

Para simular o backend, será usada a API de testes **JSONPlaceholder**, que é uma API REST falsa usada para exemplos e testes locais.

---

## O que foi necessário instalar/configurar

Para realizar a simulação, foi necessário ter o ambiente Flutter configurado e adicionar a dependência responsável pelas requisições HTTP.

### Ferramentas necessárias

- **Flutter SDK**: usado para desenvolver e executar o aplicativo mobile.
- **Dart SDK**: já vem incluído junto com o Flutter.
- **Visual Studio Code** ou **Android Studio**: usado para editar e executar o projeto.
- **Emulador Android**, navegador ou dispositivo físico: usado para testar a aplicação.
- **Conexão com a internet**: necessária para acessar a API JSONPlaceholder.

---

## Dependência utilizada

A principal dependência adicionada ao projeto foi o pacote:
flutter pub add http

dart:convert → usado para converter dados entre JSON e objetos Dart;
material.dart → usado para criar a interface gráfica do Flutter;
http → usado para fazer as requisições ao servidor.

### Vídeo da simulação
[Assista ao vídeo da simulação](https://youtu.be/OuRHjkV6284)