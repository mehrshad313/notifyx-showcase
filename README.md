# NotifyX

A modular backend for a Telegram cryptocurrency price alert platform.

## Features
- Binance market data integration
- Telegram watchlist management
- Separate API and worker processes
- Redis runtime state and BullMQ queues
## Technology in Action

### NestJS — Health Endpoint

Excerpt from the health controller.

```typescript
@Controller('health')
export class HealthController {
  constructor(private readonly healthService: HealthService) {}

  @Get('live')
  live(): { status: 'ok' } {
    return { status: 'ok' };
  }

  @Get('ready')
  async ready(): Promise<{ status: 'ok'; checks: Record<string, 'ok'> }> {
    const result = await this.healthService.checkReadiness();
    if (!result.ok) throw new ServiceUnavailableException(result);
    return { status: 'ok', checks: result.checks };
  }
}
```

### Binance API — Market Data

Excerpt from the market price provider.

```typescript
const query = new URLSearchParams({ symbol: requestedSymbol });
const endpoint =
  `${this.config.binanceRestUrl.replace(/\/+$/, '')}` +
  `${BINANCE_CURRENT_PRICE_PATH}?${query.toString()}`;

const response = await fetch(endpoint, {
  headers: { accept: 'application/json' },
  signal: AbortSignal.timeout(BINANCE_REQUEST_TIMEOUT_MS),
});
```

### Stack Overview
- NestJS — API and worker modules
- BullMQ / Redis — Job queues and runtime state
- PostgreSQL / Prisma — Persistent data
- Binance REST / WebSocket — Market data
- Docker — Local service orchestration

These excerpts are provided for portfolio review. The full source remains private.

## Status
In development. Market alert orchestration is on the roadmap.

## Source Code
The application source is private. This repository provides a portfolio overview.
