# Instrucciones n8n-Antigravity para Agentes de IA

Este es un **proyecto de automatización de workflows n8n** para Carrillo Abogados (firma legal colombiana). El sistema usa agentes de IA para construir workflows de automatización de marketing que escalan la generación de leads de 20 a 300+ leads/mes.

## Contexto Crítico Primero

**SIEMPRE lee estos archivos antes de cualquier trabajo con workflows:**
- [02-context/technical/n8n_mcp_guide.md](02-context/technical/n8n_mcp_guide.md) - 35+ herramientas MCP para interactuar con la API de n8n
- [02-context/technical/NODE_STANDARDS.md](02-context/technical/NODE_STANDARDS.md) - Requisitos de tipos de nodos para n8n Cloud v1.120+
- [02-context/technical/arquitectura/00_ARQUITECTURA_GENERAL.md](02-context/technical/arquitectura/00_ARQUITECTURA_GENERAL.md) - Filosofía de arquitectura Hub & Spoke

**NUNCA asumas el estado de los workflows** - siempre verifica con comandos MCP como `n8n:n8n_get_workflow` o `n8n:n8n_workflows`.

## Arquitectura: Hub & Spoke (Obligatoria)

Este proyecto usa una **arquitectura Hub & Spoke** para todos los workflows. Nunca crees workflows monolíticos.

### Principio de Diseño
> "Agrupa por COHESIÓN funcional, separa por FRAGILIDAD técnica"

**Separa en sub-workflows cuando:**
- Tiene su propio webhook trigger (necesita endpoint dedicado)
- Puede fallar SIN detener procesos críticos
- Se ejecuta en horarios diferentes (ej: programado vs tiempo real)

**Mantén junto cuando:**
- Siempre se ejecuta en secuencia (sin condicionales complejos)
- Comparte contexto (mismo objeto de datos)
- Falla junto o pasa junto (alta cohesión)

### Estructura Actual
```
MEGA-WORKFLOW #1 (Lead Lifecycle)
├── WORKFLOW A (Orquestador Hub) - ID: bva1Kc1USbbITEAw
│   └── Webhook: /lead-events
└── SUB-A (Lead Intake Spoke) - ID: RHj1TAqBazxNFriJ
    └── Procesos: captura, enriquecimiento, clasificación, almacenamiento (Firestore + Gemini AI)
```

Ver [04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/STATUS.md](04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/STATUS.md) para el estado actual en producción.

## Estándares Críticos de Nodos (n8n Cloud 1.120+)

**Nodos de Google Gemini/IA:**
- ❌ NUNCA uses `n8n-nodes-base.googleGemini` (obsoleto, causa errores "Node not installed")
- ✅ SIEMPRE usa `@n8n/n8n-nodes-langchain.googleGemini` o `@n8n/n8n-nodes-langchain.lmChatGoogleGemini`
- Modelo: `gemini-1.5-pro-latest` o `gemini-1.5-flash`
- ID de Credencial: `jk2FHcbAC71LuRl2`

**Ejecución de Sub-workflows:**
- Usa `n8n-nodes-base.executeWorkflow`
- Siempre incluye la propiedad `workflowId` (estática o expresión dinámica)

Ver [02-context/technical/NODE_STANDARDS.md](02-context/technical/NODE_STANDARDS.md) para la lista completa.

## Sistema Multi-Agente

Este proyecto usa 5 agentes de IA especializados que trabajan secuencialmente:

1. **architect** - Diseña workflows, crea especificaciones y diagramas (specs/, workflow_spec.md, *.mermaid)
2. **engineer** - Implementa workflows según especificaciones (artifacts/, archivos *.json)
3. **qa-specialist** - Valida, prueba, genera reportes (testing/, test_report.md)
4. **optimizer** - Optimiza rendimiento y código (artifacts/v2)
5. **validator** - Validación final y despliegue a producción (06-outputs/)

**Activación:** Usa el comando `> /agents` para ver todos, o `> Actúa como el subagente architect` para activar uno.

Ver [03-agents/AGENTS.md](03-agents/AGENTS.md) para responsabilidades detalladas de cada agente.

## Estructura del Proyecto & Workflows

```
04-workflows/MEGA_WORKFLOW_X/
├── STATUS.md                    # Estado actual en producción - LEER PRIMERO
├── 01-orchestrator/
│   ├── specs/                   # Documentos de diseño del Arquitecto
│   │   ├── workflow_spec_v1.md
│   │   ├── workflow_diagram.mermaid
│   │   └── GUIA_TECNICA_*.md
│   └── artifacts/              # Implementaciones JSON del Ingeniero
│       └── ORQUESTADOR_PRODUCTION_*.json
└── 02-spokes/
    └── sub-a-lead-intake/
        ├── artifacts/          # Implementaciones de Spokes
        └── testing/            # Reportes de QA
```

**Convenciones de nomenclatura:**
- Orquestadores principales: `WORKFLOW A`, `WORKFLOW B`, etc.
- Sub-workflows: `SUB-A-nombre-descriptivo`, `SUB-D-nombre-descriptivo`, etc.
- Archivos de producción: `*_PRODUCTION_YYYY-MM-DD.json`

## Flujo de Desarrollo

1. **Antes de CUALQUIER trabajo:** Lee `STATUS.md` en la carpeta del workflow
2. **Verifica estado actual:** Usa herramientas MCP para revisar n8n Cloud (nunca asumas)
3. **Fase de diseño:** El Arquitecto crea specs con `n8n:search_nodes`, `n8n:get_node`, `n8n:search_templates`
4. **Implementación:** El Ingeniero usa `n8n:n8n_create_workflow`, `n8n:n8n_update_partial_workflow`, `n8n:validate_workflow`
5. **Pruebas:** QA usa `n8n:n8n_validate_workflow`, `n8n:n8n_test_workflow`, `n8n:n8n_executions`
6. **Nunca mover a 06-outputs/** sin validación completa de QA

## Herramientas MCP (Interacción con API de n8n)

Este proyecto tiene acceso a 35+ herramientas MCP de n8n. Comandos clave:

**Descubrimiento:**
- `n8n:search_nodes` - Buscar nodos n8n disponibles
- `n8n:get_node` - Obtener documentación detallada de un nodo
- `n8n:search_templates` - Explorar plantillas de n8n

**Operaciones de Workflow:**
- `n8n:n8n_workflows` - Listar todos los workflows
- `n8n:n8n_get_workflow` - Obtener detalles de un workflow específico
- `n8n:n8n_create_workflow` - Crear nuevo workflow
- `n8n:n8n_update_partial_workflow` - Actualizar workflow existente
- `n8n:validate_workflow` - Validar estructura del workflow

**Pruebas & Debugging:**
- `n8n:n8n_test_workflow` - Ejecutar workflow con datos de prueba
- `n8n:n8n_executions` - Obtener historial de ejecuciones
- `n8n:n8n_validate_workflow` - Validar workflow antes de despliegue

Documentación completa: [02-context/technical/n8n_mcp_guide.md](02-context/technical/n8n_mcp_guide.md)

## Puntos de Integración Clave

**Instancia n8n Cloud:**
- URL: https://carrilloabgd.app.n8n.cloud
- API: https://carrilloabgd.app.n8n.cloud/api/v1
- Versión: 1.120.4

**Servicios Externos (vía credenciales):**
- **Firestore** (almacenamiento de leads) - Credencial: `AAhdRNGzvsFnYN9O`
- **Gmail** (notificaciones/respuestas) - Credencial: `l2mMgEf8YUV7HHlK`
- **Google Gemini** (análisis IA) - Credencial: `jk2FHcbAC71LuRl2`
- **Mailersend** (email marketing)
- **Calendly** (agendamiento de reuniones)

## Errores Comunes a Evitar

1. ❌ **Usar tipo incorrecto de nodo Gemini** → Usa solo nodos `@n8n/n8n-nodes-langchain.*`
2. ❌ **Asumir estados de workflows** → Siempre verifica con comandos MCP primero
3. ❌ **Crear workflows monolíticos** → Usa el patrón Hub & Spoke
4. ❌ **Duplicar documentación** → Referencia archivos existentes, no los recrees
5. ❌ **Mover a producción sin QA** → Nunca omitas la fase de pruebas
6. ❌ **Olvidar leer STATUS.md** → Siempre verifica el estado actual primero

## Contexto de Negocio

- **Cliente:** Carrillo Abogados (PI, Marcas, Contratación Estatal)
- **Objetivo:** Escalar de 20 a 300+ leads/mes, adquirir 100+ clientes/año (~$350M COP ingresos)
- **Estrategia:** Modelo Flywheel - ciclo perpetuo de engagement con nurturing automatizado
- **Timeline:** Lanzamiento oficial Marzo 2026
- **Presupuesto:** 70.3M COP anual

Documentos de negocio: [02-context/business/](02-context/business/)

## Al Hacer Debugging

1. Revisa [04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/testing/](04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/testing/) para sesiones de debug recientes
2. Usa `n8n:n8n_executions` para obtener logs de ejecución
3. Verifica que las credenciales estén correctamente asignadas a los nodos
4. Revisa las conexiones de nodos en nodos IF (rutas true/false)
5. Valida que todos los nodos usen los typeVersions correctos

Ver [04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/testing/SESSION_2025-12-21_DEBUGGING_COMPLETO.md](04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/testing/SESSION_2025-12-21_DEBUGGING_COMPLETO.md) para patrones de debugging.

## Archivos Clave de Referencia

| Propósito | Ubicación |
|-----------|-----------|
| Guía Herramientas MCP | [02-context/technical/n8n_mcp_guide.md](02-context/technical/n8n_mcp_guide.md) |
| Estándares de Nodos | [02-context/technical/NODE_STANDARDS.md](02-context/technical/NODE_STANDARDS.md) |
| Arquitectura | [02-context/technical/arquitectura/00_ARQUITECTURA_GENERAL.md](02-context/technical/arquitectura/00_ARQUITECTURA_GENERAL.md) |
| Sistema de Agentes | [03-agents/AGENTS.md](03-agents/AGENTS.md) |
| Estado Actual | [04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/STATUS.md](04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/STATUS.md) |
| Guía Orquestador | [04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/01-orchestrator/specs/GUIA_TECNICA_WORKFLOW_A_ORQUESTADOR_HUB_SPOKE.md](04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/01-orchestrator/specs/GUIA_TECNICA_WORKFLOW_A_ORQUESTADOR_HUB_SPOKE.md) |
| Validación Arquitectura | [04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/01-orchestrator/specs/VALIDACION_ARQUITECTURA_ORQUESTADOR.md](04-workflows/MEGA_WORKFLOW_1_LEAD_LIFECYCLE/01-orchestrator/specs/VALIDACION_ARQUITECTURA_ORQUESTADOR.md) |
