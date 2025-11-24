# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-campaign-planner.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-campaign-planner.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-campaign-planner.state.mcp.create` - Criação de novo MCP
- `mcp-campaign-planner.state.mcp.update` - Atualização de MCP existente
- `mcp-campaign-planner.state.mcp.delete` - Exclusão de MCP
- `mcp-campaign-planner.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-campaign-planner.state.events.>` - Todos os eventos de estado
- `mcp-campaign-planner.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-campaign-planner.state.events.template` - Eventos relacionados a templates
- `mcp-campaign-planner.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-campaign-planner.state.cache.invalidate` - Invalidação de cache
- `mcp-campaign-planner.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-campaign-planner.mcp.generate` - Geração de projeto MCP
- `mcp-campaign-planner.mcp.validate` - Validação de projeto MCP
- `mcp-campaign-planner.mcp.deploy` - Deploy de projeto MCP
- `mcp-campaign-planner.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-campaign-planner.mcp.handlers.>` - Todos os handlers MCP
- `mcp-campaign-planner.mcp.handlers.tools` - Handlers de tools
- `mcp-campaign-planner.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-campaign-planner.ai.chat` - Requisições de chat
- `mcp-campaign-planner.ai.rag` - Operações de RAG
- `mcp-campaign-planner.ai.memory` - Operações de memória
- `mcp-campaign-planner.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-campaign-planner.ai.models.>` - Operações com modelos
- `mcp-campaign-planner.ai.models.load` - Carregamento de modelo
- `mcp-campaign-planner.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-campaign-planner.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-campaign-planner.infrastructure.storage.>` - Operações de storage
- `mcp-campaign-planner.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-campaign-planner.services.orchestration.>` - Operações de orquestração
- `mcp-campaign-planner.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-campaign-planner.monitoring.metrics.>` - Publicação de métricas
- `mcp-campaign-planner.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-campaign-planner.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-campaign-planner.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-campaign-planner.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-campaign-planner.<componente>.<evento>` ou `mcp-campaign-planner.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-campaign-planner-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-campaign-planner.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-campaign-planner.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-campaign-planner.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-campaign-planner.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

