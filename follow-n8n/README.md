# 🚀 Proyecto de Transformación Digital - Follow

## 📋 Índice

- [Sobre el Proyecto](#sobre-el-proyecto)
- [Objetivos](#objetivos)
- [Estructura del Repositorio](#estructura-del-repositorio)
- [Cómo Colaborar](#cómo-colaborar)
- [Flujo de Trabajo](#flujo-de-trabajo)
- [Convenciones y Estándares](#convenciones-y-estándares)
- [Recursos y Documentación](#recursos-y-documentación)

---

## 🎯 Sobre el Proyecto

Este repositorio centraliza el desarrollo de la **transformación digital de Follow**, donde diseñamos, documentamos y gestionamos workflows de automatización construidos con **n8n**.

Nuestro entorno de n8n está alojado en un VPS dedicado donde realizamos pruebas, validaciones y eventualmente desplegamos los procesos productivos que optimizan las operaciones de la empresa.

### ¿Por qué este repositorio?

- **Control de versiones**: Cada workflow queda registrado históricamente
- **Colaboración ordenada**: Evitamos conflictos y trabajo duplicado
- **Documentación centralizada**: Todo el equipo tiene acceso a guías y contexto
- **Trazabilidad**: Sabemos quién cambió qué y cuándo

---

## 🎯 Objetivos

- Automatizar procesos manuales repetitivos
- Mejorar la comunicación entre sistemas internos
- Optimizar tiempos de respuesta en áreas críticas
- Centralizar la lógica de negocio en workflows mantenibles
- Fomentar la cultura de documentación y mejora continua

---

## 📁 Estructura del Repositorio

```
follow-n8n/
│
├── workflows/
│   ├── inbound/          # Flujos de captura de leads, formularios, webhooks
│   ├── outbound/         # Envíos masivos, notificaciones, emails
│   ├── internal/         # Procesos internos: CRM, reportes, sincronizaciones
│   └── testing/          # Workflows experimentales o en desarrollo
│
├── docs/
│   ├── instalacion.md    # Guía técnica de instalación de n8n
│   ├── arquitectura.md   # Diseño de sistemas y flujos de datos
│   └── casos-de-uso/     # Documentación específica por proceso
│
├── credenciales/
│   └── .gitkeep          # NO subir credenciales reales
│
└── README.md             # Este archivo
```

### Descripción de carpetas clave

| Carpeta | Propósito |
|---------|-----------|
| `workflows/` | Almacena todos los archivos `.json` exportados de n8n |
| `docs/` | Documentación técnica, manuales y guías de referencia |
| `credenciales/` | Carpeta para documentar *qué* credenciales se necesitan (sin valores reales) |

---

## 🤝 Cómo Colaborar

### 1. Clonar el repositorio

Cada miembro del equipo debe tener una copia local:

```bash
git clone https://github.com/Follow-Hub/follow-n8n.git
cd follow-n8n
```

### 2. Crear una rama personal

**Nunca trabajar directamente en `main`**. Siempre crear una rama:

```bash
git checkout -b nombre-usuario/descripcion-del-cambio
```

Ejemplos:

- `paula/workflow-envio-emails`
- `ramiro/integracion-crm-hubspot`
- `pedro/mejora-captura-leads`

### 3. Trabajar localmente

Crea o modifica workflows en tu entorno local de n8n (o en el VPS en modo prueba, pero siempre en workflows separados).

### 4. Exportar y documentar

Cuando tu workflow funcione:

1. **Exporta desde n8n** (botón "Export Workflow") → guarda el `.json`
2. **Colócalo en la carpeta correcta** dentro de `workflows/`
3. **Crea o actualiza documentación** en `docs/casos-de-uso/` explicando:
   - Qué problema resuelve
   - Qué nodos utiliza
   - Qué credenciales requiere
   - Cómo se activa (webhook, schedule, manual)

### 5. Hacer commit y push

```bash
git add workflows/nombre-del-workflow.json docs/casos-de-uso/nombre-del-proceso.md
git commit -m "Agrego workflow de [descripción breve]"
git push origin nombre-usuario/descripcion-del-cambio
```

### 6. Crear Pull Request

Ve a GitHub y crea un **Pull Request** desde tu rama hacia `main`.

- Describe qué hace el workflow
- Menciona qué problema resuelve
- Si es necesario, pide revisión de un compañero

### 7. Revisión y merge

Un responsable del equipo (DevOps o Lead) revisa el PR:

- Valida que el workflow esté documentado
- Verifica que no haya credenciales expuestas
- Comprueba que el archivo JSON sea válido

Si todo está bien, se hace **merge** a `main`.

---

## 🔄 Flujo de Trabajo

```
┌─────────────────┐
│ Desarrollador   │
│ crea workflow   │
│ localmente      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Exporta .json   │
│ desde n8n       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Documenta el    │
│ proceso         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Commit + Push   │
│ a rama personal │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Pull Request    │
│ a main          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Revisión por    │
│ equipo          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Merge a main    │
│ (producción)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Deploy al VPS   │
│ por DevOps      │
└─────────────────┘
```

---

## 📏 Convenciones y Estándares

### Nomenclatura de archivos

✅ **Correcto:**

- `captura_leads_formulario_web.json`
- `envio_email_bienvenida_clientes.json`
- `sync_crm_datos_diarios.json`

❌ **Incorrecto:**

- `workflow1.json`
- `test.json`
- `mi_flujo.json`

### Nomenclatura de nodos en n8n

- Usar nombres descriptivos en español
- Evitar nombres genéricos como "HTTP Request 1"
- Ejemplo: `Obtener_Leads_API`, `Enviar_Email_Cliente`, `Filtrar_Por_Fecha`

### Commits

Mensajes claros y concisos:

```bash
git commit -m "Agrego workflow de sincronización con CRM HubSpot"
git commit -m "Corrijo filtro de fechas en envío de reportes"
git commit -m "Documento proceso de captura de leads desde landing"
```

### Seguridad

🔒 **NUNCA subir:**

- API keys
- Contraseñas
- Tokens de acceso
- Credenciales de bases de datos

💡 **En su lugar:**

- Documentar *qué* credenciales se necesitan
- Usar variables de entorno en n8n
- Referenciar nombres de credenciales sin valores

---

### Comunicación del equipo

- **Slack/Discord/Teams**: Canal #transformacion-digital
- **Reuniones semanales**: Martes 10:00 AM - Revisión de avances
- **Pull Requests**: Revisión en 24-48 horas hábiles

### Soporte

Si tenés dudas o problemas:

1. Revisa la documentación en `/docs`
2. Pregunta en el canal del equipo
3. Abre un Issue en GitHub con el tag `[help]`

---

## 🌱 Estado del Proyecto

**Versión actual:** 1.0.0 - Fase inicial de transformación digital

## 📝 Notas finales

Este es un proyecto **colaborativo y en evolución**. Tu aporte es fundamental para mejorar los procesos de Follow.

**Recorda:**

- Documentar es tan importante como desarrollar
- La comunicación previene errores
- Cada workflow debe resolver un problema real
- La calidad sobre la cantidad

---

**¡Bienvenido al equipo de IA de Follow**

*Última actualización: Noviembre 2025*

