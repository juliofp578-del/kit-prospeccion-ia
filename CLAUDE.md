# Kit de Prospección IA

Este proyecto contiene una skill de Claude Code para buscar clientes potenciales, analizar su presencia digital y generar informes de prospección con datos de contacto reales.

## Cómo funciona

Cuando el usuario pide buscar clientes, prospectar un sector o encontrar leads, Claude activa automáticamente la skill de prospección ubicada en `.claude/skills/06-prospeccion-firecrawl.md`.

## Uso

Escribe en lenguaje natural:
- "Busca 20 restaurantes en Barcelona que necesiten una web"
- "Encuentra clínicas dentales en Madrid para ofrecerles SEO"
- "Prospecta gimnasios en Valencia para marketing digital"
- "Busca 10 clínicas en Málaga para ofrecerles consultoría de IA"

## Estructura

```
kit-prospeccion/
├── CLAUDE.md                             <- Este archivo (Claude lo lee automáticamente)
├── INSTRUCCIONES.MD                      <- Guía de uso para el usuario
└── .claude/
    └── skills/
        └── 06-prospeccion-firecrawl.md   <- La skill de prospección
```

## Output generado

- `prospeccion-[nicho]-[ciudad].html` — Dashboard visual con prospectos, scores y mensajes de contacto
- `prospeccion-[nicho]-[ciudad].json` — Datos en bruto para CRM o Google Sheets
