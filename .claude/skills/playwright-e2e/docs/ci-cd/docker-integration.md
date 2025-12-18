# Docker Integration

## Official Docker Image

Playwright provides official Docker images with all browsers pre-installed.

## Using Docker Image

```dockerfile
FROM mcr.microsoft.com/playwright:v1.50.0-jammy

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

CMD ["npx", "playwright", "test"]
```

## Docker Compose

```yaml
version: '3'
services:
  playwright:
    image: mcr.microsoft.com/playwright:v1.50.0-jammy
    volumes:
      - .:/app
    working_dir: /app
    command: npx playwright test
```

Run tests:

```bash
docker-compose run playwright
```

## CI with Docker

```yaml
# .github/workflows/playwright.yml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.50.0-jammy
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npx playwright test
```
