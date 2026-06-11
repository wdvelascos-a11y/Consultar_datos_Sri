# Consultas Datos SRI — Consulta de Identidad y Contribuyentes

Página web que consulta **datos públicos del SRI Ecuador** por **Cédula**, **RUC** o **Pasaporte**.
Proyecto: **Contador Dvs**.

- **Cédula** → nombres completos (solo si la persona tiene RUC en el SRI)
- **RUC** → razón social, estado, régimen, tipo de contribuyente, obligado a llevar contabilidad,
  agente de retención, contribuyente especial, actividad económica, representantes legales,
  fechas y establecimientos
- **Pasaporte** → sin fuente pública (requiere convenio DINARDAP/Migración)

---

## Arquitectura

```
Navegador (GitHub Pages)  →  Cloudflare Worker (proxy)  →  API REST pública del SRI
        index.html                  worker.js
```

El Worker es **necesario**: el SRI devuelve el header `Access-Control-Allow-Origin` duplicado,
lo que hace que el navegador bloquee la llamada directa. El proxy limpia los headers CORS.

---

## Despliegue

### 1. Cloudflare Worker
1. https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Worker**
2. Pega el contenido de [`worker.js`](worker.js) y publica.
3. (Opcional) En `ALLOWED_ORIGINS` reemplaza `"*"` por tu dominio `https://tu-usuario.github.io`.
4. Copia la URL del Worker (ej. `https://consultax-ec.tu-usuario.workers.dev`).

### 2. GitHub Pages
1. En [`index.html`](index.html) edita `const WORKER_URL = "..."` con la URL real del Worker.
2. Sube `index.html` y `logo.svg` a un repositorio.
3. Settings → Pages → Branch `main` / root.

---

## Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Página (frontend), marca Consultax Ec |
| `logo.svg` | Logo / favicon (globo azul) |
| `worker.js` | Proxy Cloudflare hacia el SRI |

---

## Notas legales

Datos de **acceso público** consumidos desde la API del propio SRI. El SRI puede modificar o
limitar estos endpoints sin previo aviso. Para uso institucional o de gran escala, considerar
el convenio de interoperabilidad con la DINARP o una API de terceros con convenio vigente.
