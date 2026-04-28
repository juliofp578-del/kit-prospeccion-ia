# Kit de Prospección de Clientes con Claude

Le dices un sector y una ubicación, y Claude busca negocios reales, analiza su presencia digital, puntúa la oportunidad y genera un informe con los mejores prospectos y sus datos de contacto.

---

## Requisitos

1. **Visual Studio Code** instalado (descarga en https://code.visualstudio.com)
2. **Extensión de Claude Code** instalada desde el marketplace de VS Code (busca "Claude Code" en extensiones)

---

## Cómo usarlo

### Paso 1 — Abrir el proyecto

1. Abre VS Code
2. Archivo → Abrir carpeta → selecciona esta carpeta (`kit-prospeccion`)
3. Abre Claude Code desde el panel lateral

### Paso 2 — Pedir la prospección

Escribe tu petición en lenguaje natural. Claude te preguntará si falta algún dato:

> "Busca 20 restaurantes en Barcelona que necesiten una web mejor"

> "Encuentra clínicas dentales en Madrid para ofrecerles SEO"

> "Quiero prospectar gimnasios en Valencia para venderles marketing digital"

Claude necesita saber:
- **¿Qué tipo de negocio?** — restaurantes, clínicas, gimnasios, abogados, tiendas...
- **¿En qué ciudad o zona?**
- **¿Qué servicio les vas a ofrecer?** — esto determina cómo se puntúa cada prospecto
- **¿Cuántos prospectos necesitas?** — 10, 25, 50...

### Paso 3 — Claude trabaja automáticamente

Claude realiza todo el proceso sin que tengas que hacer nada:

1. **Busca negocios reales** usando Google y directorios (Páginas Amarillas, Yelp, etc.)
2. **Analiza la presencia digital** de cada uno: web, HTTPS, SEO, velocidad, redes sociales
3. **Puntúa la oportunidad** (0-100) según el servicio que ofreces:
   - Si vendes **webs**: máxima puntuación a negocios sin web o con web antigua
   - Si vendes **SEO**: máxima puntuación a negocios sin meta tags, sin contenido
   - Si vendes **redes sociales**: máxima puntuación a negocios sin presencia social
4. **Genera el informe** y lo abre en el navegador

### Paso 4 — Ver el informe

Se genera un dashboard HTML con:

- **Resumen ejecutivo** — total de prospectos y distribución por nivel de oportunidad
- **Tabla de prospectos** — ordenada por puntuación, con teléfono, email, dirección y problemas detectados
- **Ficha detallada de los top 5-10** — análisis completo + propuesta de valor personalizada + mensaje de contacto en frío listo para enviar
- **Estadísticas del nicho** — % sin web, sin HTTPS, sin SEO, sin redes sociales
- **Datos exportables** — botón para copiar todos los contactos (compatible con Google Sheets / CRM)

También se guarda un archivo `.json` con todos los datos en bruto.

---

## Ejemplos de uso

```
"Busca 25 peluquerías en Sevilla para ofrecerles Instagram"
"Encuentra 15 clínicas veterinarias en Zaragoza sin web"
"Analiza estos 5 negocios: [url1] [url2] [url3]"
"Profundiza en el prospecto #3 del último informe"
"Exporta los contactos para Google Sheets"
```

---

## Importante

- **Solo datos reales** — Claude no inventa negocios ni contactos. Si no encuentra suficientes, te lo dice y pregunta cómo continuar.
- Los mensajes de contacto generados son personalizados con problemas reales detectados en cada negocio, no plantillas genéricas.

---

## Estructura del proyecto

```
kit-prospeccion/
├── CLAUDE.md                             <- Claude lo lee automáticamente
├── INSTRUCCIONES.MD                      <- Este archivo
└── .claude/
    └── skills/
        └── 06-prospeccion-firecrawl.md   <- La skill
```
