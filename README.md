# Baseball Stats Backend

Node.js backend API for the Baseball Stats application.

## Overview

This is the backend service for the Baseball Stats project, providing a REST API that aggregates data from multiple baseball data sources.

## Features

- RESTful API endpoints
- Data aggregation from multiple sources
- Caching layer for performance
- Rate limiting and error handling
- Real-time baseball statistics

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set up environment variables:
   ```bash
   cp .env.example .env
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

## Tech Stack

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **TypeScript** - Type safety
- **Redis** - Caching layer
- **Axios** - HTTP client

## API Endpoints

### Players
- `GET /api/players/:playerId` - Get player information
- `GET /api/players/:playerId/stats` - Get player statistics
- `GET /api/players/search/:query` - Search players

### Teams
- `GET /api/teams` - Get all teams
- `GET /api/teams/:teamId` - Get team information
- `GET /api/teams/:teamId/stats` - Get team statistics

### Games
- `GET /api/games/schedule` - Get game schedule
- `GET /api/games/:gameId` - Get game details

### Stats
- `GET /api/stats/standings` - Get current standings

## Project Structure

```
backend/
├── src/
│   ├── controllers/     # Route handlers
│   ├── services/        # Business logic
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   ├── utils/           # Utility functions
│   ├── config/          # Configuration files
│   └── server.js        # Main server file
├── tests/               # Test files
└── docs/                # Documentation
```

## Environment Variables

```env
PORT=3001
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
REDIS_HOST=localhost
REDIS_PORT=6379
```

## Development

- **Hot Reload**: Nodemon for automatic restarts
- **TypeScript**: Full type checking
- **ESLint**: Code linting
- **Jest**: Testing framework

## Testing

```bash
npm test
```

## Building for Production

```bash
npm run build
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

This project is licensed under the MIT License.
