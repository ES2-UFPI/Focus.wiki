## Exemplo de Comunicação com Servidor

Este tutorial mostra como o app mobile **Focus** pode se comunicar com um servidor central usando requisições HTTP.

No **Focus**, essa comunicação será útil futuramente para sincronizar tarefas, sessões de estudo, cronograma e desempenho entre dispositivos. No MVP atual, o app funciona localmente, mas a arquitetura já foi pensada para permitir integração futura com um backend REST.

Neste exemplo, vamos demonstrar duas operações:

- **GET** → buscar dados do servidor;
- **POST** → enviar dados para o servidor.

Para simular o backend, será usada a API de testes **JSONPlaceholder**, que é uma API REST falsa usada para exemplos e testes locais.

### Vídeo da simulação

[Assista ao vídeo da simulação](https://youtu.be/OuRHjkV6284)