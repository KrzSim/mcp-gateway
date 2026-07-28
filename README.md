# MCP Gateway

A lightweight API gateway server built with Node.js and Express.

## Features

- RESTful API endpoints
- CORS support
- Environment configuration
- Health check endpoints
- Error handling middleware
- Logging capabilities

## Getting Started

### Prerequisites

- Node.js 16+ 
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

3. Update `.env` with your configuration

### Running the Server

Development mode with auto-reload:
```bash
npm run dev
```

Production mode:
```bash
npm start
```

The server will be available at `http://localhost:3000` by default.

## API Endpoints

- `GET /` - Server information
- `GET /health` - Health check
- `GET /api/status` - Gateway status

## Development

Build TypeScript (if using):
```bash
npm run build
```

Run tests:
```bash
npm test
```

## Project Structure

```
mcp-gateway/
├── src/
│   └── index.js          # Main server file
├── package.json
├── .env.example
├── .gitignore
└── README.md
```

## License

UNLICENSED
