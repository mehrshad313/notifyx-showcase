# NotifyX

A modular backend for a Telegram cryptocurrency price alert platform.

## Features
- Binance market data integration
- Telegram watchlist management
- Separate API and worker processes
- Redis runtime state and BullMQ queues

## Technology in Action

### NestJS — Product REST API

Excerpt from the product controller.

```typescript
@Controller({ path: 'catalog', version: '1' })
export class ProductsController {
  constructor(
    private readonly productsService: ProductsService,
  ) {}

  @Get('products/:productId')
  @PermissionsRequired(PERMISSION_CODES.CATALOG_PRODUCTS_READ)
  getProduct(
    @Param('productId', ParseUUIDPipe) productId: string,
  ) {
    return this.productsService.getProduct(productId);
  }
}
```

### Next.js & React — Storefront

The storefront uses Next.js routing and React components to display products.

```tsx
import Link from 'next/link';

export function ProductLink({
  slug,
  title,
  locale,
}: {
  slug: string;
  title: string;
  locale: string;
}) {
  return (
    <Link href={`/${locale}/products/${encodeURIComponent(slug)}`}>
      {title}
    </Link>
  );
}
```

### Stack Overview
- Next.js / React — Storefront and admin interface
- NestJS — REST API and domain modules
- Prisma / PostgreSQL — Data access and persistence
- Tailwind CSS — Interface styling
- Docker — Containerized services

The React example is a simplified adaptation of the storefront component.

## Status
In development. Market alert orchestration is on the roadmap.

## Source Code
The application source is private. This repository provides a portfolio overview.
