# zap-to-trello-helper

Estrutura local para receber mensagens de um grupo do WhatsApp pela Evolution API e encaminhá-las a um webhook do Make.

## Iniciar

1. Ajuste os valores locais em `.env` se necessário.
2. Suba os serviços:

   ```sh
   docker compose up -d
   ```

3. Acesse o [Manager da Evolution API](http://localhost:8080/manager), abra a instância `bridesmaids-bot` e leia o QR Code com o WhatsApp que participará do grupo.
4. O webhook da instância já está configurado para a URL definida em `MAKE_WEBHOOK_URL`, habilitado apenas para o evento `MESSAGES_UPSERT`.

## Testar o fluxo

1. Depois de conectar o WhatsApp pelo QR Code, confirme que o número está no grupo que será usado no teste.
2. Envie uma mensagem de teste no grupo, por exemplo: `#tarefa Preparar lista de fornecedores`.
3. Verifique no histórico de execuções do Make se o webhook recebeu a mensagem. A Evolution API encaminha as mensagens do grupo; o cenário do Make deve reconhecer o marcador `#tarefa` para continuar o fluxo.

O PostgreSQL e as instâncias da Evolution API usam volumes persistentes do Compose.
