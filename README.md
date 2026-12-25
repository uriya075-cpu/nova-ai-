# Nova AI

Node.js 20+ full-stack chatbot. No dependencies. Frontend and backend must be hosted together on a Node-capable service; static hosting alone cannot run the AI API.

## Deploy
1. Upload these files (including public/) to a GitHub repository.
2. Create a Node web service on a hosting provider such as Render. Set root to the folder containing package.json. Build command: `npm install`. Start command: `npm start`.
3. In the hosting environment variables set `OPENAI_API_KEY` to your own API key. Never put the key in frontend code or commit it. Optional: `OPENAI_MODEL` (default gpt-4o-mini), `DAILY_REQUEST_LIMIT` (default 100).
4. Deploy and open the host's HTTPS URL. API billing and model access are required. Test a message. /health reports whether a key is configured, not whether it is valid.
5. To appear in Google Search, add your public URL to Google Search Console and verify ownership. Indexing is not guaranteed.

## Before public launch
This is a starter, not a production security or cost guarantee. It has basic in-memory rate, concurrency and request caps; they reset on restart and are per instance. IPs may be shared behind a proxy. Add durable distributed limits, bot protection, monitoring and provider spending controls before opening to the public. The app sends messages to OpenAI; add a privacy policy and appropriate terms. No chat history is persisted. No live web search is included. API calls may cost money. The site is not hosted or connected to an API key by this package.
