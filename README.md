# Scrimba Chatbot

Based on https://scrimba.com/learn-langchainjs-c02t

## Overview
This project is a front-end chatbot that helps answer Scrimba-related questions. It leverages LangChain with OpenAI chat models and retrieves relevant snippets from a Supabase vector index so replies stay grounded in the provided content. The UI is powered by Vite with plain HTML and CSS.

## Features
- Converts user prompts into standalone questions using conversation history.
- Retrieves contextual passages from a Supabase Vector Store populated with OpenAI embeddings.
- Crafts friendly answers with a custom prompt and falls back to help@scrimba.com when unsure.
- Persists the ongoing conversation in memory for the current browser session.
- Includes additional LangChain examples (`2_grammar.js`, `console.md`) for experimentation.

## Tech Stack
- **LangChain** (`langchain`, `@langchain/community`, `@langchain/openai`)
- **OpenAI API** for chat completions and embeddings
- **Supabase** for vector storage and the `match_documents` RPC
- **Vite** for the front-end development environment

## Project Structure
```
├── index.html                # Chat UI markup
├── index.css                 # Styling for the chat interface
├── index.js                  # Main chat logic and LangChain pipeline
├── utils/
│   ├── combineDocuments.js   # Joins document text into a single string
│   ├── formatConvHistory.js  # Formats conversation history for the prompt
│   └── retrivier.js          # Configures the Supabase retriever
├── 1_create_embeding_index.js  # Script to chunk text and upload embeddings
├── 2_grammar.js                # Multi-step LangChain pipeline example
├── match_documents.sql         # SQL to set up Supabase table and RPC
├── scrimba-info.txt            # Source content for the knowledge base
├── images/                     # Logo and background assets
├── package.json                # Vite scripts and project dependencies
└── console.md                  # Sample PromptTemplate console output
```

## Environment Setup
1. Create a `.env` file in the project root and add the required keys:
   ```
   VITE_OPENAI_API_KEY=sk-...
   VITE_SUPABASE_API_KEY=your-supabase-service-role-or-anon-key
   VITE_SUPABASE_URL_LC_CHATBOT=https://your-project.supabase.co
   ```
2. Ensure the Supabase project has the table and function defined in `match_documents.sql` (run it via the SQL Editor or Supabase CLI).

## Building the Vector Index
1. Run `npm run dev` or any HTTP server so `scrimba-info.txt` can be fetched.
2. Uncomment the `SupabaseVectorStore.fromDocuments(...)` block inside `1_create_embeding_index.js`.
3. Execute the script in an environment that exposes the same environment variables (for example `node 1_create_embeding_index.js` with ES module support or via Vite).
4. Once populated, the `documents` table will contain embeddings and the chatbot can retrieve context.

## Running Locally
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the Vite dev server:
   ```bash
   npm run dev
   ```
3. Open the URL from the console (typically `http://localhost:5173`) and start chatting. Vite injects the `VITE_` environment variables at build time.

## Notes
- `2_grammar.js` demonstrates a chained pipeline that adds punctuation, fixes grammar, and translates text.
- `console.md` shows the structure of a PromptTemplate, useful for debugging.
- Keep OpenAI and Supabase credentials secure and avoid shipping sensitive keys to the public front-end.
