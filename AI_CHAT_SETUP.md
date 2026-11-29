# The Veniverse AI chat setup

The chat uses the OpenAI Responses API through `server.js`. The API key stays on the server and must never be placed in `app.js` or `index.html`.

## Run it locally

1. Install Node.js 20 or newer if it is not already installed.
2. Copy `.env.example` to a file named `.env`.
3. Add your OpenAI API key to `OPENAI_API_KEY` in `.env`. Keep that file private and do not share it.
4. In this project folder, run `npm start` in a terminal.
5. Open `http://localhost:3000` in your browser. The chat API will not work from VS Code Live Server by itself; use this server so the private key stays out of the browser.

OpenAI API usage may have separate billing from a ChatGPT subscription. Set `OPENAI_MODEL` in `.env` to a model enabled for your API account.

## Publishing

The site and `/api/chat` must be hosted by a Node web service that can keep `OPENAI_API_KEY` as a private environment variable. A static-only hosting plan cannot run this API route. Add the key in the host's private environment settings; do not upload `.env`.

The chat sends messages to OpenAI to generate answers. The app does not save chat messages. The assistant is limited to general education and page navigation, and it tells visitors not to share identifying or private health information.
