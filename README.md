# n8n — WhatsApp `#360` Resposta Automática (Evolution API)

Fluxo do n8n integrado à **Evolution API v2** (Docker) que monitora mensagens recebidas no WhatsApp, filtra mensagens contendo a tag exata `#360` e responde automaticamente `"Recebido"` citando a mensagem original.

## Arquivo do fluxo

- `workflows/whatsapp-360-resposta-automatica.json`

## Estrutura (`Webhook` → `Filtrar_360` → `Responder_Recebido`)

1. **Webhook (`POST /webhook/whatsapp-360`)**: recebe eventos `MESSAGES_UPSERT` da Evolution API e responde `200 OK` imediatamente.
2. **Filtrar_360 (`Filter`)**:
   - Ignora mensagens enviadas pelo próprio número (`fromMe === false`);
   - Aceita apenas conversas privadas (ignora `@g.us`, `@broadcast` e `@newsletter`);
   - Aceita apenas mensagens de texto puro (`conversation` e `extendedTextMessage`);
   - Valida a tag exata `#360` em qualquer posição do texto via regex `(^|[^0-9A-Za-z_])#360($|[^0-9A-Za-z_])`.
3. **Responder_Recebido (`HTTP Request`)**:
   - Envia `POST /message/sendText/{instancia}` com `"Recebido"` citando (`quoted`) a mensagem original;
   - Compatível com JID padrão (`@s.whatsapp.net`) e LID (`remoteJidAlt`).

## Como usar

1. No n8n, importe o arquivo `workflows/whatsapp-360-resposta-automatica.json`.
2. No nó **`Responder_Recebido`**:
   - Substitua o header `apikey` de `SUA_EVOLUTION_API_KEY` pela sua chave/token da Evolution API;
   - Se necessário, ajuste a URL da instância (`http://host.docker.internal:8080/message/sendText/otimizador_ifood`).
3. Ative o fluxo no n8n.
4. Na Evolution API, configure o webhook da instância para o evento `MESSAGES_UPSERT` apontando para:
   ```
   http://host.docker.internal:5678/webhook/whatsapp-360
   ```
