# Guía de Deployment - MCP UI PoC

Esta guía te llevará paso a paso para desplegar tu aplicación MCP UI PoC en diferentes plataformas de producción.

## Tabla de Contenidos

1. [Preparación para Producción](#preparación-para-producción)
2. [Deployment en Vercel](#deployment-en-vercel)
3. [Deployment en Netlify](#deployment-en-netlify)
4. [Deployment con Docker](#deployment-con-docker)
5. [Deployment en AWS](#deployment-en-aws)
6. [Variables de Entorno](#variables-de-entorno)
7. [Monitoreo y Observabilidad](#monitoreo-y-observabilidad)
8. [Troubleshooting de Deployment](#troubleshooting-de-deployment)

---

## Preparación para Producción

### 1. Optimización del Build

Antes de desplegar, asegúrate de que tu aplicación esté optimizada:

```bash
# Ejecutar tests completos
pnpm run test

# Verificar linting
pnpm run lint

# Verificar tipos TypeScript
pnpm run check

# Generar build optimizado
pnpm run build

# Verificar el build localmente
pnpm run preview
```

### 2. Configuración de Entorno

Crea un archivo `.env.production`:

```env
# .env.production
VITE_API_BASE_URL=https://tu-dominio.com/api
VITE_MCP_ENDPOINT=https://tu-dominio.com/api/simple-mcp
VITE_ENVIRONMENT=production
VITE_ENABLE_ANALYTICS=true
VITE_SENTRY_DSN=tu-sentry-dsn
```

### 3. Optimizaciones de Performance

```typescript
// vite.config.ts - Configuración para producción
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig(({ mode }) => ({
  plugins: [
    react(),
    // Analyzer de bundle solo en build
    mode === 'analyze' && visualizer({
      filename: 'dist/bundle-analyzer.html',
      open: true
    })
  ].filter(Boolean),
  
  build: {
    // Optimizaciones para producción
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true, // Remover console.logs
        drop_debugger: true
      }
    },
    
    // Code splitting agresivo
    rollupOptions: {
      output: {
        manualChunks: {
          // Vendor chunks separados
          'vendor-react': ['react', 'react-dom'],
          'vendor-query': ['@tanstack/react-query'],
          'vendor-mcp': ['@mcp-ui/client', '@mcp-ui/server']
        }
      }
    },
    
    // Optimizar assets
    assetsInlineLimit: 4096,
    chunkSizeWarningLimit: 1000
  },
  
  // Optimizar dependencias
  optimizeDeps: {
    include: ['@mcp-ui/client', '@tanstack/react-query']
  }
}))
```

---

## Deployment en Vercel

### 1. Setup Automático

```bash
# Instalar CLI de Vercel
npm i -g vercel

# Login a tu cuenta
vercel login

# Inicializar proyecto
vercel

# Deploy a producción
vercel --prod
```

### 2. Configuración con `vercel.json`

```json
{
  "version": 2,
  "framework": "vite",
  "buildCommand": "pnpm run build",
  "outputDirectory": "dist",
  "installCommand": "pnpm install",
  "devCommand": "pnpm run dev",
  "functions": {
    "api/simple-mcp.ts": {
      "runtime": "nodejs18.x",
      "regions": ["iad1"],
      "maxDuration": 10
    }
  },
  "env": {
    "VITE_MCP_ENDPOINT": "https://tu-app.vercel.app/api/simple-mcp"
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Access-Control-Allow-Origin",
          "value": "*"
        },
        {
          "key": "Access-Control-Allow-Methods",
          "value": "GET, POST, PUT, DELETE, OPTIONS"
        },
        {
          "key": "Access-Control-Allow-Headers",
          "value": "Content-Type, Authorization, X-Client-Type"
        }
      ]
    }
  ],
  "rewrites": [
    {
      "source": "/mcp/(.*)",
      "destination": "/api/simple-mcp"
    }
  ]
}
```

### 3. Deploy Automático con GitHub

```yaml
# .github/workflows/vercel-deploy.yml
name: Deploy to Vercel

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Setup pnpm
        uses: pnpm/action-setup@v2
        with:
          version: 8
          
      - name: Install dependencies
        run: pnpm install
        
      - name: Run tests
        run: pnpm run test
        
      - name: Build project
        run: pnpm run build
        
      - name: Deploy to Vercel
        uses: vercel/action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

---

## Deployment en Netlify

### 1. Configuración con `netlify.toml`

```toml
[build]
  publish = "dist"
  command = "pnpm run build"

[build.environment]
  NODE_VERSION = "18"
  PNPM_VERSION = "8"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/:splat"
  status = 200

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[functions]
  directory = "netlify/functions"
  node_bundler = "esbuild"

[[headers]]
  for = "/api/*"
  [headers.values]
    Access-Control-Allow-Origin = "*"
    Access-Control-Allow-Methods = "GET, POST, PUT, DELETE, OPTIONS"
    Access-Control-Allow-Headers = "Content-Type, Authorization"
```

### 2. Adaptar API para Netlify Functions

```typescript
// netlify/functions/mcp.ts
import type { Handler, HandlerEvent, HandlerContext } from '@netlify/functions'
import { fetchPostDetails } from '../../src/services/postService'
import { buildPostSummaryResource } from '../../src/services/uiResourceService'

export const handler: Handler = async (event: HandlerEvent, context: HandlerContext) => {
  // CORS headers
  const headers = {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type',
    'Content-Type': 'application/json'
  }

  if (event.httpMethod === 'OPTIONS') {
    return { statusCode: 200, headers, body: '' }
  }

  try {
    const { postId } = event.queryStringParameters || {}
    
    if (!postId) {
      return {
        statusCode: 400,
        headers,
        body: JSON.stringify({ error: 'postId is required' })
      }
    }

    const details = await fetchPostDetails(Number(postId))
    const resource = buildPostSummaryResource(details)

    return {
      statusCode: 200,
      headers,
      body: JSON.stringify({
        jsonrpc: "2.0",
        result: { resource },
        id: 1
      })
    }
  } catch (error) {
    return {
      statusCode: 500,
      headers,
      body: JSON.stringify({
        jsonrpc: "2.0",
        error: { 
          code: -32603, 
          message: error instanceof Error ? error.message : 'Unknown error'
        },
        id: 1
      })
    }
  }
}
```

### 3. Deploy con CLI

```bash
# Instalar CLI de Netlify
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy

# Deploy a producción
netlify deploy --prod
```

---

## Deployment con Docker

### 1. Dockerfile Multi-etapa

```dockerfile
# Dockerfile
FROM node:18-alpine AS builder

# Instalar pnpm
RUN npm install -g pnpm

WORKDIR /app

# Copiar archivos de dependencias
COPY package.json pnpm-lock.yaml ./
COPY pnpm-workspace.yaml ./

# Instalar dependencias
RUN pnpm install --frozen-lockfile

# Copiar código fuente
COPY . .

# Build de la aplicación
RUN pnpm run build

# Etapa de producción
FROM nginx:alpine AS production

# Copiar configuración personalizada de nginx
COPY nginx.conf /etc/nginx/nginx.conf

# Copiar archivos estáticos
COPY --from=builder /app/dist /usr/share/nginx/html

# Exponer puerto
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost/health || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

### 2. Configuración de Nginx

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    
    # Configuración de logs
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    
    access_log /var/log/nginx/access.log main;
    error_log /var/log/nginx/error.log warn;
    
    # Optimizaciones
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    
    # Compresión
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied expired no-cache no-store private must-revalidate auth;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;
    
    server {
        listen 80;
        server_name _;
        root /usr/share/nginx/html;
        index index.html;
        
        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-XSS-Protection "1; mode=block" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        
        # Cache static assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
        
        # SPA routing
        location / {
            try_files $uri $uri/ /index.html;
        }
        
        # Health check endpoint
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
        
        # API proxy (si tienes un backend separado)
        location /api/ {
            proxy_pass http://backend:3001/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
        }
    }
}
```

### 3. Docker Compose para Desarrollo

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: .
      target: production
    ports:
      - "80:80"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
    
  # Opcional: Backend separado
  backend:
    build:
      context: .
      dockerfile: Dockerfile.api
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:pass@db:5432/dbname
    depends_on:
      - db
    restart: unless-stopped
    
  # Opcional: Base de datos
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=mcp_ui_poc
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped

volumes:
  postgres_data:
```

### 4. Scripts de Deploy

```bash
#!/bin/bash
# scripts/deploy-docker.sh

set -e

echo "🚀 Starting Docker deployment..."

# Variables
IMAGE_NAME="mcp-ui-poc"
VERSION=$(date +%Y%m%d-%H%M%S)
REGISTRY="your-registry.com"

# Build
echo "📦 Building Docker image..."
docker build -t $IMAGE_NAME:$VERSION .
docker tag $IMAGE_NAME:$VERSION $IMAGE_NAME:latest

# Test
echo "🧪 Running container tests..."
docker run --rm $IMAGE_NAME:latest /bin/sh -c "curl -f http://localhost/health || exit 1" &
CONTAINER_ID=$!
sleep 10
kill $CONTAINER_ID || true

# Push to registry
echo "📤 Pushing to registry..."
docker tag $IMAGE_NAME:$VERSION $REGISTRY/$IMAGE_NAME:$VERSION
docker tag $IMAGE_NAME:latest $REGISTRY/$IMAGE_NAME:latest
docker push $REGISTRY/$IMAGE_NAME:$VERSION
docker push $REGISTRY/$IMAGE_NAME:latest

# Deploy to production
echo "🌟 Deploying to production..."
docker-compose -f docker-compose.prod.yml up -d

echo "✅ Deployment completed successfully!"
echo "🔗 Application available at: http://your-domain.com"
```

---

## Deployment en AWS

### 1. AWS Amplify

```yaml
# amplify.yml
version: 1
applications:
  - frontend:
      phases:
        preBuild:
          commands:
            - npm install -g pnpm
            - pnpm install
        build:
          commands:
            - pnpm run build
      artifacts:
        baseDirectory: dist
        files:
          - '**/*'
      cache:
        paths:
          - node_modules/**/*
    appRoot: .
```

### 2. AWS S3 + CloudFront

```bash
#!/bin/bash
# scripts/deploy-aws.sh

# Variables
BUCKET_NAME="your-mcp-ui-poc-bucket"
DISTRIBUTION_ID="your-cloudfront-distribution-id"

# Build
pnpm run build

# Upload to S3
aws s3 sync dist/ s3://$BUCKET_NAME --delete

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id $DISTRIBUTION_ID \
  --paths "/*"

echo "✅ Deployed to AWS successfully!"
```

### 3. AWS ECS con Fargate

```json
{
  "family": "mcp-ui-poc",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::account:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "mcp-ui-poc",
      "image": "your-account.dkr.ecr.region.amazonaws.com/mcp-ui-poc:latest",
      "portMappings": [
        {
          "containerPort": 80,
          "protocol": "tcp"
        }
      ],
      "essential": true,
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/mcp-ui-poc",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ]
    }
  ]
}
```

---

## Variables de Entorno

### Variables por Entorno

```bash
# .env.local (desarrollo)
VITE_API_BASE_URL=http://localhost:5173
VITE_MCP_ENDPOINT=http://localhost:5173/api/simple-mcp
VITE_ENVIRONMENT=development
VITE_ENABLE_ANALYTICS=false

# .env.staging (staging)
VITE_API_BASE_URL=https://staging.tu-dominio.com
VITE_MCP_ENDPOINT=https://staging.tu-dominio.com/api/simple-mcp
VITE_ENVIRONMENT=staging
VITE_ENABLE_ANALYTICS=true
VITE_SENTRY_DSN=tu-sentry-dsn-staging

# .env.production (producción)
VITE_API_BASE_URL=https://tu-dominio.com
VITE_MCP_ENDPOINT=https://tu-dominio.com/api/simple-mcp
VITE_ENVIRONMENT=production
VITE_ENABLE_ANALYTICS=true
VITE_SENTRY_DSN=tu-sentry-dsn-production
VITE_GTM_ID=GTM-XXXXXXX
```

### Configuración Dinámica

```typescript
// src/config/environment.ts
interface Config {
  apiBaseUrl: string
  mcpEndpoint: string
  environment: 'development' | 'staging' | 'production'
  enableAnalytics: boolean
  sentryDsn?: string
  gtmId?: string
}

export const config: Config = {
  apiBaseUrl: import.meta.env.VITE_API_BASE_URL || 'http://localhost:5173',
  mcpEndpoint: import.meta.env.VITE_MCP_ENDPOINT || 'http://localhost:5173/api/simple-mcp',
  environment: import.meta.env.VITE_ENVIRONMENT || 'development',
  enableAnalytics: import.meta.env.VITE_ENABLE_ANALYTICS === 'true',
  sentryDsn: import.meta.env.VITE_SENTRY_DSN,
  gtmId: import.meta.env.VITE_GTM_ID
}

// Validación en runtime
const requiredVars = ['VITE_API_BASE_URL', 'VITE_MCP_ENDPOINT']
const missingVars = requiredVars.filter(varName => !import.meta.env[varName])

if (missingVars.length > 0) {
  throw new Error(`Missing required environment variables: ${missingVars.join(', ')}`)
}
```

---

## Monitoreo y Observabilidad

### 1. Integración con Sentry

```typescript
// src/utils/monitoring.ts
import * as Sentry from '@sentry/react'
import { config } from '../config/environment'

if (config.environment !== 'development' && config.sentryDsn) {
  Sentry.init({
    dsn: config.sentryDsn,
    environment: config.environment,
    integrations: [
      new Sentry.BrowserTracing(),
      new Sentry.Replay()
    ],
    tracesSampleRate: config.environment === 'production' ? 0.1 : 1.0,
    replaysSessionSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0,
  })
}

export const captureError = (error: Error, context?: Record<string, any>) => {
  if (config.environment === 'development') {
    console.error('Error captured:', error, context)
  } else {
    Sentry.captureException(error, { extra: context })
  }
}
```

### 2. Health Check Endpoint

```typescript
// api/health.ts
export default async function handler(_req: any, res: any) {
  const healthcheck = {
    uptime: process.uptime(),
    message: 'OK',
    timestamp: Date.now(),
    environment: process.env.NODE_ENV,
    version: process.env.npm_package_version || '1.0.0',
    checks: {
      memory: process.memoryUsage(),
      api: await checkApiHealth(),
      database: await checkDatabaseHealth()
    }
  }
  
  try {
    res.status(200).json(healthcheck)
  } catch (error) {
    healthcheck.message = 'ERROR'
    res.status(503).json(healthcheck)
  }
}

async function checkApiHealth(): Promise<boolean> {
  try {
    // Verificar endpoints críticos
    const response = await fetch('https://jsonplaceholder.typicode.com/posts/1')
    return response.ok
  } catch {
    return false
  }
}

async function checkDatabaseHealth(): Promise<boolean> {
  // Si tienes base de datos, verificar conexión aquí
  return true
}
```

### 3. Analytics y Métricas

```typescript
// src/utils/analytics.ts
import { config } from '../config/environment'

interface AnalyticsEvent {
  action: string
  category: string
  label?: string
  value?: number
}

export const trackEvent = ({ action, category, label, value }: AnalyticsEvent) => {
  if (!config.enableAnalytics) return
  
  // Google Analytics 4
  if (typeof gtag !== 'undefined') {
    gtag('event', action, {
      event_category: category,
      event_label: label,
      value: value
    })
  }
  
  // Custom analytics
  console.log('Analytics Event:', { action, category, label, value, timestamp: Date.now() })
}

// Track MCP UI specific events
export const trackMCPEvent = (action: 'render' | 'interact' | 'error', resourceUri: string) => {
  trackEvent({
    action,
    category: 'MCP-UI',
    label: resourceUri
  })
}
```

---

## Troubleshooting de Deployment

### Problemas Comunes

#### 1. Build Failures

```bash
# Limpiar cache de node_modules
rm -rf node_modules pnpm-lock.yaml
pnpm install

# Limpiar cache de Vite
rm -rf dist .vite

# Verificar versiones
node --version  # Debe ser >= 18
pnpm --version  # Debe ser >= 8
```

#### 2. Errores de Variables de Entorno

```typescript
// Script de validación
// scripts/validate-env.js
const requiredVars = [
  'VITE_API_BASE_URL',
  'VITE_MCP_ENDPOINT'
]

const missingVars = requiredVars.filter(varName => !process.env[varName])

if (missingVars.length > 0) {
  console.error('❌ Missing environment variables:')
  missingVars.forEach(varName => console.error(`  - ${varName}`))
  process.exit(1)
}

console.log('✅ All required environment variables are set')
```

#### 3. CORS Issues en Producción

```typescript
// Verificación de CORS en el cliente
const testCorsEndpoint = async (endpoint: string) => {
  try {
    const response = await fetch(endpoint, {
      method: 'OPTIONS',
      headers: {
        'Origin': window.location.origin,
        'Access-Control-Request-Method': 'POST'
      }
    })
    
    if (!response.ok) {
      throw new Error(`CORS test failed: ${response.status}`)
    }
    
    console.log('✅ CORS configuration is working')
  } catch (error) {
    console.error('❌ CORS configuration error:', error)
  }
}
```

### Monitoring de Deployment

```bash
# Script de post-deployment
#!/bin/bash
# scripts/post-deploy-check.sh

DOMAIN="https://tu-dominio.com"
HEALTH_ENDPOINT="$DOMAIN/health"
API_ENDPOINT="$DOMAIN/api/simple-mcp"

echo "🔍 Running post-deployment checks..."

# Check health endpoint
echo "Checking health endpoint..."
if curl -f $HEALTH_ENDPOINT > /dev/null 2>&1; then
    echo "✅ Health check passed"
else
    echo "❌ Health check failed"
    exit 1
fi

# Check API endpoint
echo "Checking API endpoint..."
if curl -f "$API_ENDPOINT?postId=1" > /dev/null 2>&1; then
    echo "✅ API check passed"
else
    echo "❌ API check failed"
    exit 1
fi

# Check performance
echo "Running performance check..."
LOAD_TIME=$(curl -o /dev/null -s -w '%{time_total}' $DOMAIN)
if (( $(echo "$LOAD_TIME < 3.0" | bc -l) )); then
    echo "✅ Load time acceptable: ${LOAD_TIME}s"
else
    echo "⚠️  Load time slow: ${LOAD_TIME}s"
fi

echo "🎉 All post-deployment checks completed!"
```

---

**Última actualización**: 14 de noviembre de 2025  
**Versión**: 1.0.0  
**Mantenedor**: [sebastianmartinez-tech](https://github.com/sebastianmartinez-tech)