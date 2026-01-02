# SUBAGENTES DE CLAUDE CODE PARA N8N ANTIGRAVITY

Este directorio contiene los **5 subagentes especializados** del sistema n8n Antigravity, configurados para funcionar con Claude Code.

## 📋 SUBAGENTES DISPONIBLES

### 1. **architect** - Diseñador y Planificador
- **Propósito**: Diseño de workflows, arquitectura Hub & Spoke, especificaciones técnicas
- **Cuándo usar**: Al inicio de cualquier proyecto de workflow nuevo
- **Output**: workflow_spec.md, diagramas Mermaid, análisis de viabilidad

### 2. **engineer** - Constructor e Implementador
- **Propósito**: Implementación de workflows según specs, construcción de nodos, código JavaScript/Python
- **Cuándo usar**: Después de aprobación de diseño del Arquitecto
- **Output**: workflow.json, código JavaScript, notas de implementación

### 3. **qa-specialist** - Especialista en Testing
- **Propósito**: Testing exhaustivo, validación de estructura, verificación de error handling
- **Cuándo usar**: Después de implementación del Ingeniero
- **Output**: test_report.md, bug_report.md, test_data.json

### 4. **optimizer** - Optimizador de Performance
- **Propósito**: Auto-fixes, optimización de código, mejoras de performance
- **Cuándo usar**: Después de validación QA exitosa
- **Output**: optimization_report.md, workflow_v2.json, performance_analysis.md

### 5. **validator** - Validador y Desplegador
- **Propósito**: Validación final, documentación completa, deployment a producción
- **Cuándo usar**: Como último paso antes de producción
- **Output**: technical_specification.md, user_guide.md, deployment_log.md

---

## 🚀 CÓMO USAR LOS SUBAGENTES

### Opción 1: Delegación Automática (Recomendada)

Claude Code detectará automáticamente cuándo usar cada subagente basándose en tu solicitud:

```
> Diseña un workflow para lead intake con AI scoring

[Claude automáticamente invocará el subagente "architect"]
```

```
> Implementa el workflow según la spec que acabas de crear

[Claude automáticamente invocará el subagente "engineer"]
```

### Opción 2: Invocación Explícita

Puedes solicitar específicamente un subagente:

```
> Usa el subagente architect para diseñar el MEGA_WORKFLOW_A
```

```
> Actúa como el subagente engineer e implementa el workflow
```

```
> Invoca el subagente qa-specialist para validar el workflow
```

---

## 📊 FLUJO DE TRABAJO COMPLETO

### Flujo Secuencial (Para workflows nuevos)

```
1. ARCHITECT
   > Diseña el workflow de lead intake con scoring AI
   
2. ENGINEER  
   > Implementa el workflow según la especificación
   
3. QA SPECIALIST
   > Valida el workflow implementado
   
4. OPTIMIZER
   > Optimiza el workflow validado
   
5. VALIDATOR
   > Prepara documentación y despliega a producción
```

### Flujo Paralelo (Para workflows modulares)

```
ARCHITECT diseña Hub + 3 Spokes
    ↓
    ├── ENGINEER implementa Spoke A → QA valida → OPTIMIZER optimiza
    ├── ENGINEER implementa Spoke B → QA valida → OPTIMIZER optimiza  
    └── ENGINEER implementa Spoke C → QA valida → OPTIMIZER optimiza
    
VALIDATOR integra todo y despliega
```

---

## 🎯 EJEMPLOS DE USO

### Ejemplo 1: Iniciar Proyecto Nuevo

```bash
# En Claude Code
cd C:\Automatizaciones\n8n-antigravity

# Comando para usuario
> Actúa como el subagente architect y diseña un workflow para automatizar 
> el proceso de lead intake de Carrillo Abogados con scoring AI usando Gemini,
> almacenamiento en Firestore y notificación por email
```

**Qué sucede**:
1. Claude Code activa automáticamente el subagente architect
2. Lee el contexto del proyecto en `02-context/`
3. Busca nodos apropiados con `n8n:search_nodes`
4. Genera especificación completa
5. Guarda archivos en `04-workflows/MEGA_WORKFLOW_A/specs/`

---

### Ejemplo 2: Implementar Diseño

```bash
# Después de que el Arquitecto termina
> Perfecto. Ahora actúa como el subagente engineer e implementa 
> el workflow según las especificaciones que acabas de crear
```

**Qué sucede**:
1. Claude Code activa el subagente engineer
2. Lee las specs del Arquitecto
3. Construye cada nodo con validación
4. Crea el workflow completo
5. Guarda JSON en `04-workflows/MEGA_WORKFLOW_A/artifacts/`

---

### Ejemplo 3: Validar Workflow

```bash
# Después de implementación
> Usa el subagente qa-specialist para validar el workflow que acabas de implementar
```

**Qué sucede**:
1. Claude Code activa el subagente qa-specialist
2. Valida estructura del workflow
3. Ejecuta tests funcionales
4. Verifica error handling
5. Genera reporte en `04-workflows/MEGA_WORKFLOW_A/testing/`

---

### Ejemplo 4: Optimizar

```bash
# Después de validación exitosa
> Invoca el subagente optimizer para mejorar el workflow validado
```

**Qué sucede**:
1. Claude Code activa el subagente optimizer
2. Aplica auto-fixes automáticos
3. Optimiza código JavaScript
4. Mejora performance
5. Genera workflow v2 optimizado

---

### Ejemplo 5: Desplegar

```bash
# Paso final
> Actúa como el subagente validator y prepara el workflow para producción
```

**Qué sucede**:
1. Claude Code activa el subagente validator
2. Validación final exhaustiva
3. Genera documentación completa
4. Prepara deployment plan
5. Mueve archivos a `06-outputs/`

---

## 🔧 GESTIÓN DE SUBAGENTES

### Ver Subagentes Disponibles

```bash
# En Claude Code
/agents
```

Esto abrirá una interfaz que muestra todos los subagentes disponibles.

### Editar Subagente

```bash
# Opción 1: Usar interfaz
/agents
# Selecciona el agente y edita

# Opción 2: Editar archivo directamente
# Los archivos están en:
.claude/agents/architect.md
.claude/agents/engineer.md
.claude/agents/qa-specialist.md
.claude/agents/optimizer.md
.claude/agents/validator.md
```

### Crear Nuevo Subagente

Si necesitas un subagente adicional (ej: documentador, monitor, etc):

```bash
/agents
# Selecciona "Create New Agent"
# Sigue el wizard
```

---

## 📁 ESTRUCTURA DE ARCHIVOS

```
.claude/
└── agents/
    ├── README.md (este archivo)
    ├── architect.md (Agente Diseñador)
    ├── engineer.md (Agente Constructor)
    ├── qa-specialist.md (Agente Testing)
    ├── optimizer.md (Agente Optimizador)
    └── validator.md (Agente Desplegador)
```

Cada archivo `.md` contiene:
- **YAML frontmatter** con configuración (name, description, tools, model)
- **System prompt** detallado con instrucciones del agente

---

## 🎓 MEJORES PRÁCTICAS

### 1. Respetar el Flujo Secuencial

No saltes fases. Cada agente depende del output del anterior:
- ✅ Arquitecto → Ingeniero → QA → Optimizador → Validador
- ❌ Ingeniero directamente (sin diseño previo)

### 2. Leer Outputs Antes de Continuar

Revisa lo que cada agente genera antes de pasar al siguiente:
```
> Muéstrame el archivo workflow_spec.md que generó el Arquitecto
```

### 3. Iterar Cuando Sea Necesario

Si el QA encuentra errores críticos, vuelve al Ingeniero:
```
> El QA encontró errores. Actúa como Ingeniero y corrígelos según el bug_report.md
```

### 4. Mantener Contexto

Los subagentes trabajan en contextos separados, así que proporciona referencias:
```
> Actúa como engineer e implementa el workflow especificado en 
> 04-workflows/MEGA_WORKFLOW_A/specs/workflow_spec.md
```

---

## 🔍 TROUBLESHOOTING

### Problema: "Subagente no se activa automáticamente"

**Solución**: Invócalo explícitamente
```
> Usa el subagente architect para [tarea]
```

### Problema: "Subagente no encuentra archivos"

**Solución**: Proporciona ruta completa
```
> Lee el archivo en C:\Automatizaciones\n8n-antigravity\04-workflows\...
```

### Problema: "Necesito modificar el comportamiento de un agente"

**Solución**: Edita el archivo .md del agente
```bash
# Editar system prompt
Edita: .claude/agents/architect.md

# O usa interfaz
/agents
```

---

## 📞 SOPORTE

**Documentación completa**: 
- README principal: `../README.md`
- Instrucciones Claude Code: `../CLAUDE_CODE_INSTRUCTIONS.md`
- Guía n8n MCP: `../02-context/technical/n8n_mcp_guide.md`

**Para issues específicos de agentes**:
- Revisar carpeta del agente: `../03-agents/[nombre]/`

---

## 🔄 ACTUALIZACIONES

Los subagentes pueden actualizarse editando sus archivos `.md`. Los cambios se cargan automáticamente en la próxima sesión de Claude Code.

Para actualizar un agente:
1. Edita el archivo correspondiente
2. Guarda los cambios
3. Los cambios estarán disponibles inmediatamente (no requiere reiniciar)

---

**Última Actualización**: Diciembre 16, 2024  
**Sistema**: n8n Antigravity Agent Ecosystem  
**Versión**: 1.0
