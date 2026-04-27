# Vibe - AI-Powered Cloud IDE

Vibe is a fully-featured, browser-based cloud IDE inspired by Cursor AI. It allows users to build, edit, and execute code directly in their browser with the help of advanced AI agents.

## System Description

Vibe provides a modern development environment with the following key features:

- **AI Coding Assistant**: An expert agent that can read, create, update, and organize files in your project.
- **Real-Time Collaboration**: Built on Convex for instant synchronization and collaborative editing.
- **In-Browser Execution**: Uses WebContainer API to run code and preview applications without a local setup.
- **AI-Powered Editing**: Support for ghost-text suggestions, quick-edit (Cmd+K), and natural language instructions.
- **Project Management**: Full file explorer, multi-file support, and GitHub import/export integration.

## Requirements

To run Vibe locally, you need the following:

### Software
- **Node.js**: Version 20.09 or higher.
- **npm**: Package manager (comes with Node.js).

### API Keys & Services
You must configure the following services (most offer free tiers):
- **Clerk**: Authentication and user management.
- **Convex**: Real-time database and backend functions.
- **Inngest**: Background job processing and event-driven workflows.
- **OpenAI**: API key for GPT-4o and GPT-4o-mini (used for coding assistance and title generation).
- **Firecrawl (Optional)**: For web scraping and teaching AI with live documentation.

## How to Run

Follow these steps to get Vibe up and running on your machine:

### 1. Installation
```bash
git clone https://github.com/naseemmig02/Vibe.git
cd Vibe
npm install
```

### 2. Configuration
Create a `.env.local` file in the root directory and fill in your API keys:
```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_pub_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Convex
NEXT_PUBLIC_CONVEX_URL=your_convex_url
CONVEX_DEPLOYMENT=your_convex_deployment
POLARIS_CONVEX_INTERNAL_KEY=your_random_internal_key

# AI Provider
OPENAI_API_KEY=your_openai_api_key

# Firecrawl (optional)
FIRECRAWL_API_KEY=your_firecrawl_api_key
```

### 3. Start Development Servers
You will need to run three separate terminal processes:

- **Terminal 1: Convex**
  ```bash
  npx convex dev
  ```

- **Terminal 2: Inngest**
  ```bash
  npx inngest-cli@latest dev
  ```

- **Terminal 3: Next.js**
  ```bash
  npm run dev
  ```

Once all servers are running, open [http://localhost:3000](http://localhost:3000) to start building with Vibe.
