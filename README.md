# Umbra 🌑

**An AI-native web framework for the future.**

Umbra is a minimal, futuristic TypeScript framework designed for AI-first development. Built for speed, simplicity, and seamless deployment to modern platforms like Railway.

## Features

✨ **Minimal API** - Single `route()` function to define endpoints  
🚀 **Auto JSON** - Automatic JSON response serialization  
⚡ **Zero Config** - Works out of the box  
🤖 **AI-First** - Designed for AI-assisted development  
🔥 **TypeScript Native** - Full type safety  
☁️ **Deploy Anywhere** - Railway, Vercel, or any Node.js runtime

## Quick Start

### Installation

```bash
npm install umbra
```

### Hello World

Create `index.ts`:

```typescript
import { route } from "umbra";

export default route(() => ({ 
  message: "Hello from Umbra" 
}));
```

### Run Locally

```bash
npx umbra dev
```

Visit `http://localhost:3000` - you'll see your JSON response!

## Commands

- `umbra dev` - Start development server with hot reload
- `umbra start` - Start production server
- `umbra build` - Build for production (stub for future features)

## Deploy to Railway

### One-Click Deploy

1. Push your code to GitHub
2. Connect your repo to Railway
3. Railway will auto-detect Node.js and run `npm start`
4. Your Umbra app is live! 🎉

### Manual Setup

1. Create a new project on [Railway](https://railway.app)
2. Connect your GitHub repository
3. Set the start command: `npm start`
4. Deploy!

Railway will automatically:
- Install dependencies
- Run your Umbra server on the assigned port
- Provide you with a public URL

### Environment

Umbra automatically detects the `PORT` environment variable (Railway provides this).

## Project Structure

```
/umbra/
  /core/
    runtime.ts        → Request handler
    router.ts         → Route mapper
    context.ts        → Request context
  /dev/
    cli.ts            → CLI commands
  /examples/
    hello-world/
      index.ts        → Example endpoint
  server.ts           → Server factory
  index.ts            → Main exports
  package.json
  tsconfig.json
```

## API

### `route(handler)`

Define a route handler that returns JSON.

```typescript
import { route } from "umbra";

export default route(() => {
  return { status: "ok", timestamp: Date.now() };
});
```

Handler receives context:

```typescript
export default route((ctx) => {
  return { 
    method: ctx.method,
    path: ctx.path,
    query: ctx.query
  };
});
```

### `createUmbraServer(routes)`

Create a server instance (used internally by CLI).

```typescript
import { createUmbraServer } from "umbra/server";

const server = createUmbraServer({
  "/": () => ({ message: "home" }),
  "/api": () => ({ message: "api" })
});

server.listen(3000);
```

## Roadmap

- [ ] Middleware support
- [ ] File-based routing
- [ ] Built-in validation
- [ ] WebSocket support
- [ ] AI context injection
- [ ] Streaming responses
- [ ] Edge runtime support

## Philosophy

Umbra is built for the AI era:

1. **Minimal surface area** - Easy for AI to understand and generate
2. **Convention over configuration** - Sensible defaults
3. **Type-safe by default** - Leverages TypeScript fully
4. **Deploy-first** - Optimized for modern platforms

## License

MIT

---

Built with ☕ for the AI-native web.