# Portfolio pessoal

## Executar localmente

1. Instale as dependências:

   ```powershell
   npm ci
   ```

2. Copie `.env.example` para `.env`. Para conectar ao backend local,
   configure:

   ```dotenv
   CHATBOT_API_URL=http://localhost:5000/perguntar
   ```

3. Inicie o portfolio:

   ```powershell
   npm start
   ```

O Parcel normalmente disponibiliza o site em `http://localhost:1234`. Se
selecionar outra porta, adicione a origem correspondente a
`CORS_ALLOWED_ORIGINS` no `.env` da API. Reinicie o Parcel após alterar `.env`.

## Integração com a API RAG

O chatbot envia `POST` para `CHATBOT_API_URL`, com
`Content-Type: application/json` e corpo `{"pergunta":"..."}`. A API deve
retornar uma resposta JSON com o campo `resposta`.

Para produção, defina `CHATBOT_API_URL` como a URL HTTPS da rota `/perguntar`
antes de gerar o build (`npm run build`). Configure também
`CORS_ALLOWED_ORIGINS` no backend com a origem exata do portfolio, por exemplo
`https://portfolio.example.com`. Não coloque chaves Groq, chaves
administrativas nem segredos JWT nas variáveis do frontend: elas são incluídas
no bundle público.

Se `CHATBOT_API_URL` estiver ausente, o chat permanece no modo demonstração.
