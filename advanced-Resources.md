# Recursos Avanzados MCP-UI - Guía Completa

Esta guía profundiza en las capacidades avanzadas de MCP-UI, incluyendo Remote DOM, Server-Sent Events, patrones de arquitectura complejos y optimizaciones de performance.

## Tabla de Contenidos

1. [Remote DOM Avanzado](#remote-dom-avanzado)
2. [Server-Sent Events y Tiempo Real](#server-sent-events-y-tiempo-real)
3. [Patrones de Arquitectura Avanzados](#patrones-de-arquitectura-avanzados)
4. [Optimización de Performance](#optimización-de-performance)
5. [Seguridad y Sanitización](#seguridad-y-sanitización)
6. [Testing de Recursos Complejos](#testing-de-recursos-complejos)
7. [Monitoreo y Observabilidad](#monitoreo-y-observabilidad)
8. [Casos de Uso Empresariales](#casos-de-uso-empresariales)

---

## Remote DOM Avanzado

### 1. Framework de Remote DOM Reutilizable

```typescript
// src/services/remoteDomFramework.ts
interface RemoteDOMComponent {
  id: string
  type: 'button' | 'form' | 'chart' | 'widget'
  props: Record<string, any>
  events: Record<string, (data: any) => void>
  style?: string
}

interface RemoteDOMTemplate {
  components: RemoteDOMComponent[]
  layout: 'vertical' | 'horizontal' | 'grid' | 'custom'
  theme: 'light' | 'dark' | 'auto'
  customCSS?: string
}

export class RemoteDOMBuilder {
  private template: RemoteDOMTemplate
  private context: Record<string, any>
  
  constructor(context: Record<string, any>) {
    this.context = context
    this.template = {
      components: [],
      layout: 'vertical',
      theme: 'auto'
    }
  }
  
  addButton(id: string, label: string, onClick: (data: any) => void, style?: string): this {
    this.template.components.push({
      id,
      type: 'button',
      props: { label },
      events: { click: onClick },
      style
    })
    return this
  }
  
  addChart(id: string, data: any[], chartType: 'bar' | 'line' | 'pie'): this {
    this.template.components.push({
      id,
      type: 'chart',
      props: { data, chartType },
      events: {}
    })
    return this
  }
  
  addForm(id: string, fields: Array<{name: string, type: string, label: string}>, onSubmit: (data: any) => void): this {
    this.template.components.push({
      id,
      type: 'form',
      props: { fields },
      events: { submit: onSubmit }
    })
    return this
  }
  
  setLayout(layout: RemoteDOMTemplate['layout']): this {
    this.template.layout = layout
    return this
  }
  
  setTheme(theme: RemoteDOMTemplate['theme']): this {
    this.template.theme = theme
    return this
  }
  
  addCustomCSS(css: string): this {
    this.template.customCSS = (this.template.customCSS || '') + '\n' + css
    return this
  }
  
  build(): UIResource {
    const script = this.generateRemoteDOMScript()
    
    return {
      type: "resource",
      resource: {
        uri: `ui://remote-dom/${Date.now()}` as `ui://${string}`,
        mimeType: "application/vnd.mcp-ui.remote-dom",
        text: script,
      },
    }
  }
  
  private generateRemoteDOMScript(): string {
    return `
// Remote DOM Framework - Generated Script
const context = ${JSON.stringify(this.context)};
const template = ${JSON.stringify(this.template)};

// Utility functions
const createElement = (tag, props = {}, children = []) => {
  const element = document.createElement(tag);
  Object.entries(props).forEach(([key, value]) => {
    if (key === 'style' && typeof value === 'object') {
      Object.assign(element.style, value);
    } else if (key.startsWith('on') && typeof value === 'function') {
      element.addEventListener(key.slice(2).toLowerCase(), value);
    } else {
      element.setAttribute(key, value);
    }
  });
  children.forEach(child => {
    if (typeof child === 'string') {
      element.appendChild(document.createTextNode(child));
    } else {
      element.appendChild(child);
    }
  });
  return element;
};

const sendMessage = (type, payload) => {
  if (window.parent && window.parent !== window) {
    window.parent.postMessage({ type, payload }, '*');
  }
};

// Theme setup
const applyTheme = (theme) => {
  const root = document.documentElement;
  const themes = {
    light: {
      '--bg-primary': '#ffffff',
      '--bg-secondary': '#f8fafc',
      '--text-primary': '#1f2937',
      '--text-secondary': '#6b7280',
      '--border': '#e5e7eb',
      '--accent': '#3b82f6'
    },
    dark: {
      '--bg-primary': '#1f2937',
      '--bg-secondary': '#374151',
      '--text-primary': '#f9fafb',
      '--text-secondary': '#d1d5db',
      '--border': '#4b5563',
      '--accent': '#60a5fa'
    }
  };
  
  const selectedTheme = theme === 'auto' 
    ? (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light')
    : theme;
    
  Object.entries(themes[selectedTheme]).forEach(([property, value]) => {
    root.style.setProperty(property, value);
  });
};

// Component renderers
const renderButton = (component) => {
  const button = createElement('button', {
    id: component.id,
    class: 'remote-button',
    style: component.style || {}
  }, [component.props.label]);
  
  button.addEventListener('click', () => {
    const eventData = { componentId: component.id, context };
    sendMessage('notify', { 
      message: \`Button '\${component.props.label}' clicked\`,
      data: eventData 
    });
  });
  
  return button;
};

const renderChart = (component) => {
  const container = createElement('div', {
    id: component.id,
    class: 'remote-chart',
    style: { 
      width: '100%', 
      height: '300px', 
      border: '1px solid var(--border)',
      borderRadius: '8px',
      padding: '16px',
      ...(component.style || {})
    }
  });
  
  // Simple bar chart implementation
  if (component.props.chartType === 'bar') {
    const data = component.props.data;
    const maxValue = Math.max(...data.map(d => d.value));
    
    data.forEach((item, index) => {
      const barContainer = createElement('div', {
        style: {
          display: 'flex',
          alignItems: 'center',
          marginBottom: '8px'
        }
      });
      
      const label = createElement('span', {
        style: { minWidth: '80px', fontSize: '12px' }
      }, [item.label]);
      
      const bar = createElement('div', {
        style: {
          height: '20px',
          backgroundColor: 'var(--accent)',
          width: \`\${(item.value / maxValue) * 200}px\`,
          marginLeft: '8px',
          borderRadius: '4px'
        }
      });
      
      const value = createElement('span', {
        style: { marginLeft: '8px', fontSize: '12px', color: 'var(--text-secondary)' }
      }, [item.value.toString()]);
      
      barContainer.appendChild(label);
      barContainer.appendChild(bar);
      barContainer.appendChild(value);
      container.appendChild(barContainer);
    });
  }
  
  return container;
};

const renderForm = (component) => {
  const form = createElement('form', {
    id: component.id,
    class: 'remote-form',
    style: {
      display: 'flex',
      flexDirection: 'column',
      gap: '16px',
      ...(component.style || {})
    }
  });
  
  component.props.fields.forEach(field => {
    const fieldContainer = createElement('div', {
      style: { display: 'flex', flexDirection: 'column', gap: '4px' }
    });
    
    const label = createElement('label', {
      for: field.name,
      style: { fontSize: '14px', fontWeight: '500', color: 'var(--text-primary)' }
    }, [field.label]);
    
    const input = createElement('input', {
      type: field.type,
      name: field.name,
      id: field.name,
      style: {
        padding: '8px 12px',
        border: '1px solid var(--border)',
        borderRadius: '6px',
        fontSize: '14px',
        backgroundColor: 'var(--bg-primary)',
        color: 'var(--text-primary)'
      }
    });
    
    fieldContainer.appendChild(label);
    fieldContainer.appendChild(input);
    form.appendChild(fieldContainer);
  });
  
  const submitButton = createElement('button', {
    type: 'submit',
    style: {
      padding: '10px 20px',
      backgroundColor: 'var(--accent)',
      color: 'white',
      border: 'none',
      borderRadius: '6px',
      fontSize: '14px',
      fontWeight: '500',
      cursor: 'pointer'
    }
  }, ['Submit']);
  
  form.appendChild(submitButton);
  
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const formData = new FormData(form);
    const data = Object.fromEntries(formData.entries());
    
    sendMessage('intent', {
      action: 'form-submit',
      params: { componentId: component.id, formData: data, context }
    });
  });
  
  return form;
};

// Main setup
document.body.style.cssText = \`
  margin: 0;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', sans-serif;
  background-color: var(--bg-secondary);
  color: var(--text-primary);
  line-height: 1.5;
\`;

// Apply theme
applyTheme(template.theme);

// Create main container
const container = createElement('div', {
  class: 'remote-dom-container',
  style: {
    display: template.layout === 'grid' ? 'grid' : 'flex',
    flexDirection: template.layout === 'horizontal' ? 'row' : 'column',
    gap: '16px',
    maxWidth: '800px',
    margin: '0 auto'
  }
});

// Render components
template.components.forEach(component => {
  let element;
  
  switch (component.type) {
    case 'button':
      element = renderButton(component);
      break;
    case 'chart':
      element = renderChart(component);
      break;
    case 'form':
      element = renderForm(component);
      break;
    default:
      element = createElement('div', {}, [\`Unknown component type: \${component.type}\`]);
  }
  
  container.appendChild(element);
});

// Add custom CSS
if (template.customCSS) {
  const style = createElement('style', {}, [template.customCSS]);
  document.head.appendChild(style);
}

// Append to body
document.body.appendChild(container);

// Send initialization message
sendMessage('notify', { 
  message: 'Remote DOM component initialized',
  data: { componentCount: template.components.length, theme: template.theme }
});

console.log('✅ Remote DOM Framework initialized with', template.components.length, 'components');
`
  }
}
```

### 2. Uso del Framework Remote DOM

```typescript
// src/services/advancedResourceService.ts
import { RemoteDOMBuilder } from './remoteDomFramework'

export function buildDashboardResource(postDetails: PostDetails): UIResource {
  const { post, user, comments } = postDetails
  
  // Datos para el chart
  const engagementData = [
    { label: 'Comments', value: comments.length },
    { label: 'Views', value: Math.floor(Math.random() * 1000) + 100 },
    { label: 'Shares', value: Math.floor(Math.random() * 50) + 5 }
  ]
  
  const context = {
    postId: post.id,
    authorName: user.name,
    totalComments: comments.length,
    timestamp: new Date().toISOString()
  }
  
  return new RemoteDOMBuilder(context)
    .setTheme('auto')
    .setLayout('vertical')
    .addChart('engagement-chart', engagementData, 'bar')
    .addButton('mark-featured', '⭐ Mark as Featured', (data) => {
      console.log('Featured post:', data)
    })
    .addButton('analyze-sentiment', '🔍 Analyze Sentiment', (data) => {
      console.log('Analyzing sentiment for:', data)
    })
    .addForm('feedback-form', [
      { name: 'rating', type: 'range', label: 'Rate this post (1-10)' },
      { name: 'feedback', type: 'textarea', label: 'Your feedback' },
      { name: 'category', type: 'select', label: 'Category' }
    ], (data) => {
      console.log('Form submitted:', data)
    })
    .addCustomCSS(`
      .remote-button:hover {
        transform: translateY(-1px);
        box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        transition: all 0.2s ease;
      }
      
      .remote-chart {
        background: linear-gradient(135deg, var(--bg-primary), var(--bg-secondary));
      }
      
      .remote-form input:focus {
        outline: none;
        border-color: var(--accent);
        box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
      }
    `)
    .build()
}
```

---

## Server-Sent Events y Tiempo Real

### 1. SSE Server Implementation

```typescript
// api/sse-posts.ts
import type { VercelRequest, VercelResponse } from '@vercel/node'
import { fetchPostDetails } from '../src/services/postService'
import { buildPostSummaryResource } from '../src/services/uiResourceService'

// Store active connections
const connections = new Map<string, VercelResponse>()

export default async function handler(req: VercelRequest, res: VercelResponse) {
  const { postId } = req.query
  
  if (!postId) {
    return res.status(400).json({ error: 'postId is required' })
  }
  
  // Setup SSE headers
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    'Connection': 'keep-alive',
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Headers': 'Cache-Control'
  })
  
  const connectionId = `${postId}-${Date.now()}`
  connections.set(connectionId, res)
  
  // Send initial data
  try {
    const details = await fetchPostDetails(Number(postId))
    const resource = buildPostSummaryResource(details)
    
    res.write(`data: ${JSON.stringify({
      type: 'initial',
      resource,
      timestamp: new Date().toISOString()
    })}\n\n`)
  } catch (error) {
    res.write(`data: ${JSON.stringify({
      type: 'error',
      message: error instanceof Error ? error.message : 'Unknown error'
    })}\n\n`)
  }
  
  // Keep connection alive
  const keepAlive = setInterval(() => {
    res.write(`data: ${JSON.stringify({
      type: 'ping',
      timestamp: new Date().toISOString()
    })}\n\n`)
  }, 30000)
  
  // Simulate real-time updates
  const updateInterval = setInterval(async () => {
    try {
      const details = await fetchPostDetails(Number(postId))
      // Add some dynamic data
      const enhancedDetails = {
        ...details,
        post: {
          ...details.post,
          viewCount: Math.floor(Math.random() * 1000) + 100,
          lastUpdate: new Date().toISOString()
        }
      }
      
      const resource = buildPostSummaryResource(enhancedDetails)
      
      res.write(`data: ${JSON.stringify({
        type: 'update',
        resource,
        changes: ['viewCount', 'lastUpdate'],
        timestamp: new Date().toISOString()
      })}\n\n`)
    } catch (error) {
      console.error('SSE update error:', error)
    }
  }, 10000) // Update every 10 seconds
  
  // Handle client disconnect
  req.on('close', () => {
    clearInterval(keepAlive)
    clearInterval(updateInterval)
    connections.delete(connectionId)
    console.log(`SSE connection ${connectionId} closed`)
  })
  
  req.on('end', () => {
    clearInterval(keepAlive)
    clearInterval(updateInterval)
    connections.delete(connectionId)
  })
}

// Broadcast function for external triggers
export const broadcastUpdate = (postId: number, updateType: string, data: any) => {
  const message = JSON.stringify({
    type: 'broadcast',
    updateType,
    data,
    timestamp: new Date().toISOString()
  })
  
  connections.forEach((res, connectionId) => {
    if (connectionId.startsWith(`${postId}-`)) {
      try {
        res.write(`data: ${message}\n\n`)
      } catch (error) {
        console.error('Broadcast error:', error)
        connections.delete(connectionId)
      }
    }
  })
}
```

### 2. React Hook para SSE

```typescript
// src/hooks/useSSEPostResource.ts
import { useState, useEffect, useRef, useCallback } from 'react'
import type { UIResource } from '../types/ui'

interface SSEMessage {
  type: 'initial' | 'update' | 'ping' | 'error' | 'broadcast'
  resource?: UIResource
  message?: string
  changes?: string[]
  timestamp: string
  data?: any
}

interface UseSSEPostResourceOptions {
  enabled?: boolean
  onUpdate?: (resource: UIResource, changes?: string[]) => void
  onError?: (error: string) => void
  onConnect?: () => void
  onDisconnect?: () => void
  reconnectAttempts?: number
  reconnectDelay?: number
}

export function useSSEPostResource(
  postId: number, 
  options: UseSSEPostResourceOptions = {}
) {
  const {
    enabled = true,
    onUpdate,
    onError,
    onConnect,
    onDisconnect,
    reconnectAttempts = 3,
    reconnectDelay = 2000
  } = options
  
  const [resource, setResource] = useState<UIResource | null>(null)
  const [isConnected, setIsConnected] = useState(false)
  const [error, setError] = useState<string | null>(null)
  const [lastUpdate, setLastUpdate] = useState<Date | null>(null)
  
  const eventSourceRef = useRef<EventSource | null>(null)
  const reconnectTimeoutRef = useRef<NodeJS.Timeout | null>(null)
  const reconnectCountRef = useRef(0)
  
  const connect = useCallback(() => {
    if (!enabled || eventSourceRef.current) return
    
    const eventSource = new EventSource(`/api/sse-posts?postId=${postId}`)
    eventSourceRef.current = eventSource
    
    eventSource.onopen = () => {
      console.log(`🔌 SSE connected for post ${postId}`)
      setIsConnected(true)
      setError(null)
      reconnectCountRef.current = 0
      onConnect?.()
    }
    
    eventSource.onmessage = (event) => {
      try {
        const message: SSEMessage = JSON.parse(event.data)
        
        switch (message.type) {
          case 'initial':
          case 'update':
            if (message.resource) {
              setResource(message.resource)
              setLastUpdate(new Date())
              onUpdate?.(message.resource, message.changes)
            }
            break
            
          case 'error':
            setError(message.message || 'Unknown SSE error')
            onError?.(message.message || 'Unknown SSE error')
            break
            
          case 'broadcast':
            console.log('📡 Broadcast received:', message.data)
            // Handle broadcast updates
            break
            
          case 'ping':
            // Keep-alive ping, no action needed
            break
        }
      } catch (err) {
        console.error('Error parsing SSE message:', err)
        setError('Failed to parse server message')
      }
    }
    
    eventSource.onerror = () => {
      console.error(`❌ SSE error for post ${postId}`)
      setIsConnected(false)
      onDisconnect?.()
      
      // Attempt reconnection
      if (reconnectCountRef.current < reconnectAttempts) {
        reconnectCountRef.current++
        console.log(`🔄 SSE reconnect attempt ${reconnectCountRef.current}/${reconnectAttempts}`)
        
        reconnectTimeoutRef.current = setTimeout(() => {
          disconnect()
          connect()
        }, reconnectDelay * reconnectCountRef.current)
      } else {
        setError('Connection lost. Maximum reconnection attempts reached.')
      }
    }
  }, [enabled, postId, onUpdate, onError, onConnect, onDisconnect, reconnectAttempts, reconnectDelay])
  
  const disconnect = useCallback(() => {
    if (eventSourceRef.current) {
      eventSourceRef.current.close()
      eventSourceRef.current = null
    }
    
    if (reconnectTimeoutRef.current) {
      clearTimeout(reconnectTimeoutRef.current)
      reconnectTimeoutRef.current = null
    }
    
    setIsConnected(false)
  }, [])
  
  const forceReconnect = useCallback(() => {
    reconnectCountRef.current = 0
    disconnect()
    connect()
  }, [disconnect, connect])
  
  useEffect(() => {
    connect()
    return disconnect
  }, [connect, disconnect])
  
  return {
    resource,
    isConnected,
    error,
    lastUpdate,
    forceReconnect,
    disconnect
  }
}
```

### 3. Componente con SSE

```typescript
// src/components/mcp/RealTimeResourceViewer.tsx
import React, { useCallback } from 'react'
import { useSSEPostResource } from '../../hooks/useSSEPostResource'
import { UIResourceRenderer } from '@mcp-ui/client'
import type { UIResource } from '../../types/ui'

interface RealTimeResourceViewerProps {
  postId: number
  fallbackResource?: UIResource
  className?: string
}

export function RealTimeResourceViewer({ 
  postId, 
  fallbackResource,
  className = ''
}: RealTimeResourceViewerProps) {
  const handleUpdate = useCallback((resource: UIResource, changes?: string[]) => {
    if (changes?.length) {
      console.log(`📊 Resource updated for post ${postId}:`, changes)
      
      // Show toast notification for significant changes
      if (changes.includes('comments') || changes.includes('viewCount')) {
        // You could trigger a toast notification here
        console.log('🔔 Significant update detected')
      }
    }
  }, [postId])
  
  const handleError = useCallback((error: string) => {
    console.error(`❌ SSE error for post ${postId}:`, error)
  }, [postId])
  
  const {
    resource,
    isConnected,
    error,
    lastUpdate,
    forceReconnect
  } = useSSEPostResource(postId, {
    onUpdate: handleUpdate,
    onError: handleError
  })
  
  const displayResource = resource || fallbackResource
  
  return (
    <div className={`real-time-resource-viewer ${className}`}>
      {/* Connection Status */}
      <div className="connection-status">
        <div className={`status-indicator ${isConnected ? 'connected' : 'disconnected'}`}>
          <span className="status-dot"></span>
          <span className="status-text">
            {isConnected ? '🟢 Live' : '🔴 Disconnected'}
          </span>
        </div>
        
        {lastUpdate && (
          <div className="last-update">
            Last update: {lastUpdate.toLocaleTimeString()}
          </div>
        )}
        
        {error && (
          <div className="error-message">
            <span>⚠️ {error}</span>
            <button onClick={forceReconnect} className="retry-button">
              🔄 Retry
            </button>
          </div>
        )}
      </div>
      
      {/* Resource Content */}
      <div className="resource-content">
        {displayResource ? (
          <UIResourceRenderer 
            resource={displayResource}
            onMessage={(message) => {
              console.log('📨 Resource message:', message)
              
              // Handle real-time interactions
              if (message.type === 'intent' && message.payload?.action === 'request-update') {
                forceReconnect()
              }
            }}
          />
        ) : (
          <div className="loading-state">
            <div className="spinner"></div>
            <p>Loading real-time content...</p>
          </div>
        )}
      </div>
      
      <style jsx>{`
        .real-time-resource-viewer {
          border: 1px solid #e5e7eb;
          border-radius: 8px;
          overflow: hidden;
        }
        
        .connection-status {
          display: flex;
          justify-content: space-between;
          align-items: center;
          padding: 8px 16px;
          background: #f8fafc;
          border-bottom: 1px solid #e5e7eb;
          font-size: 12px;
        }
        
        .status-indicator {
          display: flex;
          align-items: center;
          gap: 6px;
        }
        
        .status-dot {
          width: 8px;
          height: 8px;
          border-radius: 50%;
          animation: pulse 2s infinite;
        }
        
        .status-indicator.connected .status-dot {
          background: #10b981;
        }
        
        .status-indicator.disconnected .status-dot {
          background: #ef4444;
        }
        
        .last-update {
          color: #6b7280;
        }
        
        .error-message {
          display: flex;
          align-items: center;
          gap: 8px;
          color: #dc2626;
        }
        
        .retry-button {
          padding: 2px 6px;
          font-size: 10px;
          border: 1px solid #dc2626;
          background: transparent;
          color: #dc2626;
          border-radius: 4px;
          cursor: pointer;
        }
        
        .retry-button:hover {
          background: #dc2626;
          color: white;
        }
        
        .resource-content {
          min-height: 200px;
        }
        
        .loading-state {
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          padding: 40px;
          color: #6b7280;
        }
        
        .spinner {
          width: 24px;
          height: 24px;
          border: 2px solid #e5e7eb;
          border-top: 2px solid #3b82f6;
          border-radius: 50%;
          animation: spin 1s linear infinite;
          margin-bottom: 16px;
        }
        
        @keyframes pulse {
          0%, 100% { opacity: 1; }
          50% { opacity: 0.5; }
        }
        
        @keyframes spin {
          0% { transform: rotate(0deg); }
          100% { transform: rotate(360deg); }
        }
      `}</style>
    </div>
  )
}
```

---

## Patrones de Arquitectura Avanzados

### 1. Resource Factory Pattern

```typescript
// src/services/resourceFactory.ts
interface ResourceConfig {
  type: 'dashboard' | 'card' | 'form' | 'chart' | 'widget'
  variant: 'default' | 'compact' | 'detailed' | 'interactive'
  theme: 'light' | 'dark' | 'auto'
  features: string[]
  customizations?: Record<string, any>
}

abstract class BaseResourceBuilder {
  protected config: ResourceConfig
  protected data: any
  
  constructor(config: ResourceConfig, data: any) {
    this.config = config
    this.data = data
  }
  
  abstract build(): UIResource
  
  protected generateBaseHTML(): string {
    return `
      <!DOCTYPE html>
      <html>
        <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width, initial-scale=1">
          ${this.generateThemeCSS()}
          ${this.generateCustomCSS()}
        </head>
        <body>
          ${this.generateContent()}
          ${this.generateScript()}
        </body>
      </html>
    `
  }
  
  protected abstract generateContent(): string
  protected abstract generateScript(): string
  
  protected generateThemeCSS(): string {
    const themes = {
      light: {
        primary: '#ffffff',
        secondary: '#f8fafc',
        text: '#1f2937',
        accent: '#3b82f6'
      },
      dark: {
        primary: '#1f2937',
        secondary: '#374151',
        text: '#f9fafb',
        accent: '#60a5fa'
      }
    }
    
    const theme = this.config.theme === 'auto' ? 'light' : this.config.theme
    const colors = themes[theme]
    
    return `
      <style>
        :root {
          --color-primary: ${colors.primary};
          --color-secondary: ${colors.secondary};
          --color-text: ${colors.text};
          --color-accent: ${colors.accent};
        }
        
        * {
          box-sizing: border-box;
          margin: 0;
          padding: 0;
        }
        
        body {
          background: var(--color-secondary);
          color: var(--color-text);
          font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
          line-height: 1.6;
        }
      </style>
    `
  }
  
  protected generateCustomCSS(): string {
    if (!this.config.customizations?.css) return ''
    
    return `<style>${this.config.customizations.css}</style>`
  }
}

class DashboardResourceBuilder extends BaseResourceBuilder {
  build(): UIResource {
    return {
      type: "resource",
      resource: {
        uri: `ui://dashboard/${this.data.id}` as `ui://${string}`,
        mimeType: "text/html",
        text: this.generateBaseHTML(),
      },
    }
  }
  
  protected generateContent(): string {
    const { post, user, comments } = this.data
    
    return `
      <div class="dashboard-container">
        <header class="dashboard-header">
          <h1>${this.escapeHtml(post.title)}</h1>
          <div class="meta">
            <span>By ${this.escapeHtml(user.name)}</span>
            <span>${comments.length} comments</span>
          </div>
        </header>
        
        <main class="dashboard-content">
          ${this.config.features.includes('analytics') ? this.generateAnalytics() : ''}
          ${this.config.features.includes('comments') ? this.generateComments() : ''}
          ${this.config.features.includes('actions') ? this.generateActions() : ''}
        </main>
      </div>
    `
  }
  
  protected generateScript(): string {
    return `
      <script>
        const data = ${JSON.stringify(this.data)};
        const config = ${JSON.stringify(this.config)};
        
        // Enhanced message sending with metadata
        const sendMessage = (type, payload) => {
          if (window.parent && window.parent !== window) {
            window.parent.postMessage({
              type,
              payload: {
                ...payload,
                resourceType: config.type,
                timestamp: new Date().toISOString(),
                sessionId: sessionStorage.getItem('sessionId') || 'anonymous'
              }
            }, '*');
          }
        };
        
        // Feature-specific event handlers
        ${this.generateFeatureScripts()}
        
        // Initialize
        sendMessage('notify', { 
          message: 'Dashboard resource initialized',
          features: config.features 
        });
      </script>
    `
  }
  
  private generateAnalytics(): string {
    return `
      <section class="analytics-section">
        <h2>Analytics</h2>
        <div class="metrics">
          <div class="metric">
            <span class="value">${this.data.comments.length}</span>
            <span class="label">Comments</span>
          </div>
          <div class="metric">
            <span class="value">${Math.floor(Math.random() * 1000)}</span>
            <span class="label">Views</span>
          </div>
        </div>
      </section>
    `
  }
  
  private generateComments(): string {
    return `
      <section class="comments-section">
        <h2>Recent Comments</h2>
        ${this.data.comments.slice(0, 3).map((comment: any) => `
          <div class="comment">
            <strong>${this.escapeHtml(comment.email.split('@')[0])}</strong>
            <p>${this.escapeHtml(comment.body.substring(0, 100))}...</p>
          </div>
        `).join('')}
      </section>
    `
  }
  
  private generateActions(): string {
    return `
      <section class="actions-section">
        <button id="feature-btn" class="action-btn primary">Feature Post</button>
        <button id="analytics-btn" class="action-btn secondary">View Analytics</button>
        <button id="export-btn" class="action-btn secondary">Export Data</button>
      </section>
    `
  }
  
  private generateFeatureScripts(): string {
    let scripts = ''
    
    if (this.config.features.includes('actions')) {
      scripts += `
        document.getElementById('feature-btn')?.addEventListener('click', () => {
          sendMessage('intent', {
            action: 'feature-post',
            params: { postId: data.post.id }
          });
        });
        
        document.getElementById('analytics-btn')?.addEventListener('click', () => {
          sendMessage('intent', {
            action: 'open-analytics',
            params: { postId: data.post.id }
          });
        });
        
        document.getElementById('export-btn')?.addEventListener('click', () => {
          sendMessage('intent', {
            action: 'export-data',
            params: { postId: data.post.id, format: 'json' }
          });
        });
      `
    }
    
    return scripts
  }
  
  private escapeHtml(text: string): string {
    const div = document.createElement('div')
    div.textContent = text
    return div.innerHTML
  }
}

// Factory function
export class ResourceFactory {
  static create(config: ResourceConfig, data: any): UIResource {
    switch (config.type) {
      case 'dashboard':
        return new DashboardResourceBuilder(config, data).build()
      case 'card':
        return new CardResourceBuilder(config, data).build()
      // Add more builders as needed
      default:
        throw new Error(`Unknown resource type: ${config.type}`)
    }
  }
  
  static createPostDashboard(postDetails: PostDetails, variant: ResourceConfig['variant'] = 'default'): UIResource {
    return this.create({
      type: 'dashboard',
      variant,
      theme: 'auto',
      features: ['analytics', 'comments', 'actions']
    }, postDetails)
  }
}
```

---

## Optimización de Performance

### 1. Resource Caching Strategy

```typescript
// src/services/resourceCache.ts
interface CacheEntry<T> {
  data: T
  timestamp: number
  ttl: number
  hits: number
  size: number
}

interface CacheOptions {
  ttl?: number // Time to live in milliseconds
  maxSize?: number // Maximum cache size in bytes
  maxEntries?: number // Maximum number of entries
  onEvict?: (key: string, entry: CacheEntry<any>) => void
}

class ResourceCache<T> {
  private cache = new Map<string, CacheEntry<T>>()
  private options: Required<CacheOptions>
  private currentSize = 0
  
  constructor(options: CacheOptions = {}) {
    this.options = {
      ttl: options.ttl ?? 5 * 60 * 1000, // 5 minutes default
      maxSize: options.maxSize ?? 50 * 1024 * 1024, // 50MB default
      maxEntries: options.maxEntries ?? 1000,
      onEvict: options.onEvict ?? (() => {})
    }
  }
  
  set(key: string, value: T): void {
    // Calculate approximate size
    const size = this.calculateSize(value)
    
    // Check if we need to evict entries
    this.ensureCapacity(size)
    
    // Remove existing entry if present
    if (this.cache.has(key)) {
      const existing = this.cache.get(key)!
      this.currentSize -= existing.size
    }
    
    // Add new entry
    const entry: CacheEntry<T> = {
      data: value,
      timestamp: Date.now(),
      ttl: this.options.ttl,
      hits: 0,
      size
    }
    
    this.cache.set(key, entry)
    this.currentSize += size
  }
  
  get(key: string): T | null {
    const entry = this.cache.get(key)
    
    if (!entry) return null
    
    // Check if expired
    if (Date.now() - entry.timestamp > entry.ttl) {
      this.delete(key)
      return null
    }
    
    // Update hit count
    entry.hits++
    
    return entry.data
  }
  
  delete(key: string): boolean {
    const entry = this.cache.get(key)
    if (!entry) return false
    
    this.cache.delete(key)
    this.currentSize -= entry.size
    this.options.onEvict(key, entry)
    
    return true
  }
  
  clear(): void {
    this.cache.forEach((entry, key) => {
      this.options.onEvict(key, entry)
    })
    this.cache.clear()
    this.currentSize = 0
  }
  
  // Get cache statistics
  getStats() {
    const entries = Array.from(this.cache.values())
    return {
      size: this.currentSize,
      entries: this.cache.size,
      maxSize: this.options.maxSize,
      maxEntries: this.options.maxEntries,
      hitRate: this.calculateHitRate(),
      oldestEntry: Math.min(...entries.map(e => e.timestamp)),
      averageSize: entries.length > 0 ? this.currentSize / entries.length : 0
    }
  }
  
  private ensureCapacity(newEntrySize: number): void {
    // Remove expired entries first
    this.removeExpired()
    
    // If still over capacity, use LRU eviction
    while (
      this.currentSize + newEntrySize > this.options.maxSize ||
      this.cache.size >= this.options.maxEntries
    ) {
      this.evictLRU()
    }
  }
  
  private removeExpired(): void {
    const now = Date.now()
    for (const [key, entry] of this.cache.entries()) {
      if (now - entry.timestamp > entry.ttl) {
        this.delete(key)
      }
    }
  }
  
  private evictLRU(): void {
    let oldestKey = ''
    let oldestTime = Infinity
    
    for (const [key, entry] of this.cache.entries()) {
      // Consider both age and hit count for smarter eviction
      const score = entry.timestamp - (entry.hits * 60000) // Hits worth 1 minute each
      if (score < oldestTime) {
        oldestTime = score
        oldestKey = key
      }
    }
    
    if (oldestKey) {
      this.delete(oldestKey)
    }
  }
  
  private calculateSize(value: T): number {
    try {
      return new Blob([JSON.stringify(value)]).size
    } catch {
      // Fallback estimation
      return JSON.stringify(value).length * 2
    }
  }
  
  private calculateHitRate(): number {
    const entries = Array.from(this.cache.values())
    if (entries.length === 0) return 0
    
    const totalHits = entries.reduce((sum, entry) => sum + entry.hits, 0)
    return totalHits / entries.length
  }
}

// Global resource cache instance
export const resourceCache = new ResourceCache<UIResource>({
  ttl: 10 * 60 * 1000, // 10 minutes
  maxSize: 100 * 1024 * 1024, // 100MB
  maxEntries: 500,
  onEvict: (key, entry) => {
    console.log(`🗑️ Evicted cache entry: ${key} (${entry.hits} hits, ${entry.size} bytes)`)
  }
})

// Cached resource service
export class CachedResourceService {
  static async getPostResource(postId: number, variant: string = 'default'): Promise<UIResource> {
    const cacheKey = `post-${postId}-${variant}`
    
    // Try cache first
    const cached = resourceCache.get(cacheKey)
    if (cached) {
      console.log(`💾 Cache hit for ${cacheKey}`)
      return cached
    }
    
    // Generate resource
    console.log(`🔄 Cache miss for ${cacheKey}, generating...`)
    const details = await fetchPostDetails(postId)
    const resource = ResourceFactory.createPostDashboard(details, variant as any)
    
    // Cache the result
    resourceCache.set(cacheKey, resource)
    
    return resource
  }
  
  static preloadResources(postIds: number[]): void {
    // Preload resources in background
    postIds.forEach(async (postId) => {
      try {
        await this.getPostResource(postId)
        console.log(`✅ Preloaded resource for post ${postId}`)
      } catch (error) {
        console.error(`❌ Failed to preload resource for post ${postId}:`, error)
      }
    })
  }
  
  static getCacheStats() {
    return resourceCache.getStats()
  }
}
```

### 2. Performance Monitoring Hook

```typescript
// src/hooks/usePerformanceMonitoring.ts
import { useEffect, useRef, useState } from 'react'

interface PerformanceMetrics {
  renderTime: number
  resourceSize: number
  memoryUsage: number
  timestamp: number
  componentName: string
}

interface UsePerformanceOptions {
  threshold?: number // Alert threshold in milliseconds
  onAlert?: (metrics: PerformanceMetrics) => void
  enabled?: boolean
}

export function usePerformanceMonitoring(
  componentName: string,
  options: UsePerformanceOptions = {}
) {
  const { threshold = 100, onAlert, enabled = true } = options
  
  const [metrics, setMetrics] = useState<PerformanceMetrics[]>([])
  const startTimeRef = useRef<number>(0)
  const observerRef = useRef<PerformanceObserver | null>(null)
  
  const startMeasurement = () => {
    if (!enabled) return
    startTimeRef.current = performance.now()
  }
  
  const endMeasurement = (resourceSize: number = 0) => {
    if (!enabled || !startTimeRef.current) return
    
    const renderTime = performance.now() - startTimeRef.current
    const memoryUsage = (performance as any).memory?.usedJSHeapSize || 0
    
    const newMetrics: PerformanceMetrics = {
      renderTime,
      resourceSize,
      memoryUsage,
      timestamp: Date.now(),
      componentName
    }
    
    setMetrics(prev => [...prev.slice(-19), newMetrics]) // Keep last 20 measurements
    
    // Alert if over threshold
    if (renderTime > threshold) {
      console.warn(`⚠️ Performance alert: ${componentName} took ${renderTime.toFixed(2)}ms to render`)
      onAlert?.(newMetrics)
    }
    
    startTimeRef.current = 0
  }
  
  useEffect(() => {
    if (!enabled) return
    
    // Monitor long tasks
    if ('PerformanceObserver' in window) {
      observerRef.current = new PerformanceObserver((list) => {
        for (const entry of list.getEntries()) {
          if (entry.duration > 50) {
            console.warn(`🐌 Long task detected: ${entry.duration.toFixed(2)}ms`)
          }
        }
      })
      
      try {
        observerRef.current.observe({ entryTypes: ['longtask'] })
      } catch (error) {
        console.warn('PerformanceObserver not supported for longtask')
      }
    }
    
    return () => {
      observerRef.current?.disconnect()
    }
  }, [enabled])
  
  const getAverageRenderTime = () => {
    if (metrics.length === 0) return 0
    return metrics.reduce((sum, m) => sum + m.renderTime, 0) / metrics.length
  }
  
  const getPerformanceReport = () => {
    if (metrics.length === 0) return null
    
    const renderTimes = metrics.map(m => m.renderTime)
    const memoryUsages = metrics.map(m => m.memoryUsage)
    
    return {
      componentName,
      measurements: metrics.length,
      averageRenderTime: getAverageRenderTime(),
      minRenderTime: Math.min(...renderTimes),
      maxRenderTime: Math.max(...renderTimes),
      averageMemoryUsage: memoryUsages.reduce((a, b) => a + b, 0) / memoryUsages.length,
      alertCount: metrics.filter(m => m.renderTime > threshold).length,
      lastMeasurement: metrics[metrics.length - 1]?.timestamp
    }
  }
  
  return {
    startMeasurement,
    endMeasurement,
    metrics,
    averageRenderTime: getAverageRenderTime(),
    getPerformanceReport
  }
}

// Usage in a component
export function PerformantResourceViewer({ resource }: { resource: UIResource }) {
  const { startMeasurement, endMeasurement, averageRenderTime, getPerformanceReport } = 
    usePerformanceMonitoring('ResourceViewer', {
      threshold: 50,
      onAlert: (metrics) => {
        // Send to analytics
        console.log('Performance alert:', metrics)
      }
    })
  
  useEffect(() => {
    startMeasurement()
    
    // Simulate resource processing time
    const resourceSize = new Blob([resource.resource.text]).size
    
    // End measurement after render
    setTimeout(() => {
      endMeasurement(resourceSize)
    }, 0)
  }, [resource, startMeasurement, endMeasurement])
  
  // Debug info in development
  useEffect(() => {
    if (process.env.NODE_ENV === 'development') {
      const report = getPerformanceReport()
      if (report && report.measurements % 5 === 0) {
        console.log('Performance Report:', report)
      }
    }
  }, [getPerformanceReport])
  
  return (
    <div className="performant-resource-viewer">
      <UIResourceRenderer resource={resource} />
      
      {process.env.NODE_ENV === 'development' && (
        <div className="perf-debug">
          Avg render: {averageRenderTime.toFixed(1)}ms
        </div>
      )}
    </div>
  )
}
```

---

## Seguridad y Sanitización

### 1. Advanced HTML Sanitization

```typescript
// src/utils/securityUtils.ts
interface SanitizationOptions {
  allowedTags?: string[]
  allowedAttributes?: Record<string, string[]>
  allowedSchemes?: string[]
  strictMode?: boolean
}

class HTMLSanitizer {
  private static readonly DEFAULT_ALLOWED_TAGS = [
    'div', 'span', 'p', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6',
    'button', 'input', 'textarea', 'select', 'option',
    'ul', 'ol', 'li', 'table', 'tr', 'td', 'th',
    'strong', 'em', 'b', 'i', 'u', 'br', 'hr',
    'img', 'a', 'form', 'label'
  ]
  
  private static readonly DEFAULT_ALLOWED_ATTRIBUTES: Record<string, string[]> = {
    '*': ['id', 'class', 'style', 'data-*'],
    'a': ['href', 'target'],
    'img': ['src', 'alt', 'width', 'height'],
    'button': ['type', 'disabled'],
    'input': ['type', 'name', 'value', 'placeholder', 'disabled', 'required'],
    'form': ['action', 'method'],
    'select': ['name', 'disabled', 'multiple'],
    'textarea': ['name', 'rows', 'cols', 'placeholder', 'disabled', 'required']
  }
  
  private static readonly DEFAULT_ALLOWED_SCHEMES = ['http', 'https', 'mailto', 'tel']
  
  static sanitize(html: string, options: SanitizationOptions = {}): string {
    const {
      allowedTags = this.DEFAULT_ALLOWED_TAGS,
      allowedAttributes = this.DEFAULT_ALLOWED_ATTRIBUTES,
      allowedSchemes = this.DEFAULT_ALLOWED_SCHEMES,
      strictMode = false
    } = options
    
    // Create temporary DOM to parse HTML
    const parser = new DOMParser()
    const doc = parser.parseFromString(html, 'text/html')
    
    this.sanitizeNode(doc.body, allowedTags, allowedAttributes, allowedSchemes, strictMode)
    
    return doc.body.innerHTML
  }
  
  private static sanitizeNode(
    node: Node,
    allowedTags: string[],
    allowedAttributes: Record<string, string[]>,
    allowedSchemes: string[],
    strictMode: boolean
  ): void {
    const nodesToRemove: Node[] = []
    
    for (const child of Array.from(node.childNodes)) {
      if (child.nodeType === Node.ELEMENT_NODE) {
        const element = child as Element
        const tagName = element.tagName.toLowerCase()
        
        // Check if tag is allowed
        if (!allowedTags.includes(tagName)) {
          if (strictMode) {
            nodesToRemove.push(child)
          } else {
            // Replace with span if not allowed
            const span = document.createElement('span')
            span.innerHTML = element.innerHTML
            element.parentNode?.replaceChild(span, element)
            this.sanitizeNode(span, allowedTags, allowedAttributes, allowedSchemes, strictMode)
          }
          continue
        }
        
        // Sanitize attributes
        this.sanitizeAttributes(element, allowedAttributes, allowedSchemes)
        
        // Recursively sanitize children
        this.sanitizeNode(child, allowedTags, allowedAttributes, allowedSchemes, strictMode)
      } else if (child.nodeType === Node.TEXT_NODE) {
        // Text nodes are generally safe, but check for script injection
        const textContent = child.textContent || ''
        if (this.containsScriptInjection(textContent)) {
          child.textContent = this.escapeText(textContent)
        }
      } else if (child.nodeType === Node.COMMENT_NODE) {
        // Remove comments in strict mode
        if (strictMode) {
          nodesToRemove.push(child)
        }
      }
    }
    
    // Remove flagged nodes
    nodesToRemove.forEach(nodeToRemove => {
      nodeToRemove.parentNode?.removeChild(nodeToRemove)
    })
  }
  
  private static sanitizeAttributes(
    element: Element,
    allowedAttributes: Record<string, string[]>,
    allowedSchemes: string[]
  ): void {
    const tagName = element.tagName.toLowerCase()
    const globalAttrs = allowedAttributes['*'] || []
    const tagAttrs = allowedAttributes[tagName] || []
    const allowedAttrs = [...globalAttrs, ...tagAttrs]
    
    const attributesToRemove: string[] = []
    
    for (let i = 0; i < element.attributes.length; i++) {
      const attr = element.attributes[i]
      const attrName = attr.name.toLowerCase()
      
      let isAllowed = false
      
      // Check against allowed attributes (including wildcards)
      for (const allowedAttr of allowedAttrs) {
        if (allowedAttr.endsWith('*')) {
          const prefix = allowedAttr.slice(0, -1)
          if (attrName.startsWith(prefix)) {
            isAllowed = true
            break
          }
        } else if (attrName === allowedAttr) {
          isAllowed = true
          break
        }
      }
      
      if (!isAllowed) {
        attributesToRemove.push(attrName)
        continue
      }
      
      // Special handling for href and src attributes
      if (['href', 'src'].includes(attrName)) {
        const url = attr.value.trim()
        if (!this.isValidURL(url, allowedSchemes)) {
          attributesToRemove.push(attrName)
          continue
        }
      }
      
      // Sanitize style attribute
      if (attrName === 'style') {
        attr.value = this.sanitizeStyle(attr.value)
      }
      
      // Check for javascript: or other dangerous schemes
      if (attr.value.toLowerCase().includes('javascript:')) {
        attributesToRemove.push(attrName)
      }
    }
    
    // Remove flagged attributes
    attributesToRemove.forEach(attrName => {
      element.removeAttribute(attrName)
    })
  }
  
  private static sanitizeStyle(style: string): string {
    // Remove potentially dangerous CSS
    const dangerousPatterns = [
      /expression\s*\(/gi,
      /javascript\s*:/gi,
      /vbscript\s*:/gi,
      /data\s*:/gi,
      /@import/gi,
      /binding\s*:/gi
    ]
    
    let sanitized = style
    dangerousPatterns.forEach(pattern => {
      sanitized = sanitized.replace(pattern, '')
    })
    
    return sanitized
  }
  
  private static isValidURL(url: string, allowedSchemes: string[]): boolean {
    try {
      const urlObj = new URL(url, window.location.origin)
      return allowedSchemes.includes(urlObj.protocol.slice(0, -1))
    } catch {
      // If URL parsing fails, check for relative URLs
      return url.startsWith('/') || url.startsWith('./') || url.startsWith('../')
    }
  }
  
  private static containsScriptInjection(text: string): boolean {
    const dangerousPatterns = [
      /<script/gi,
      /javascript:/gi,
      /on\w+\s*=/gi,
      /expression\s*\(/gi
    ]
    
    return dangerousPatterns.some(pattern => pattern.test(text))
  }
  
  private static escapeText(text: string): string {
    return text
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;')
  }
}

// Content Security Policy helper
export class CSPHelper {
  static generateCSP(options: {
    allowInlineScripts?: boolean
    allowInlineStyles?: boolean
    trustedDomains?: string[]
  } = {}): string {
    const {
      allowInlineScripts = false,
      allowInlineStyles = true,
      trustedDomains = []
    } = options
    
    const directives = [
      "default-src 'self'",
      `script-src 'self' ${allowInlineScripts ? "'unsafe-inline'" : ''} ${trustedDomains.join(' ')}`.trim(),
      `style-src 'self' ${allowInlineStyles ? "'unsafe-inline'" : ''} 'unsafe-hashes'`.trim(),
      "img-src 'self' data: https:",
      "connect-src 'self' https:",
      "font-src 'self' https:",
      "object-src 'none'",
      "media-src 'self'",
      "frame-src 'none'"
    ]
    
    return directives.join('; ')
  }
  
  static setCSPHeader(csp: string): void {
    const metaTag = document.createElement('meta')
    metaTag.httpEquiv = 'Content-Security-Policy'
    metaTag.content = csp
    document.head.appendChild(metaTag)
  }
}

// Usage in resource service
export function createSecureResource(html: string, options: SanitizationOptions = {}): string {
  // Sanitize HTML
  const sanitizedHTML = HTMLSanitizer.sanitize(html, {
    strictMode: true,
    ...options
  })
  
  // Add CSP
  const csp = CSPHelper.generateCSP({
    allowInlineScripts: false,
    allowInlineStyles: true,
    trustedDomains: ['https://jsonplaceholder.typicode.com']
  })
  
  return `
    <!DOCTYPE html>
    <html>
      <head>
        <meta http-equiv="Content-Security-Policy" content="${csp}">
        <meta charset="utf-8">
      </head>
      <body>
        ${sanitizedHTML}
      </body>
    </html>
  `
}
```

---

**Última actualización**: 14 de noviembre de 2025  
**Versión**: 1.0.0  
**Mantenedor**: [sebastianmartinez-tech](https://github.com/sebastianmartinez-tech)