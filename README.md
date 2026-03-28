# VulnScan — Web Security Analyzer

Escáner de vulnerabilidades web de análisis pasivo con interfaz hacker.

## ¿Qué analiza?

| Módulo | Descripción |
|--------|-------------|
| **HTTP Headers** | Verifica presencia de headers de seguridad (HSTS, CSP, X-Frame-Options, etc.) |
| **SSL/TLS** | Consulta crt.sh para validar certificados, fechas de vencimiento y emisor |
| **Tecnologías** | Detecta stack tecnológico desde headers HTTP (servidor, backend, CDN) |
| **Puertos** | Analiza servicios conocidos y marca los potencialmente riesgosos |
| **Vulnerabilidades** | Correlaciona hallazgos y genera un reporte con severidad y recomendaciones |

## Uso

Simplemente abre `index.html` en un navegador moderno. No requiere servidor, todo corre en el cliente.

Para análisis completo de headers (sin limitaciones CORS), se recomienda integrar con un backend como Next.js API routes o Vercel Serverless Functions.

## Integración con Next.js / Vercel

Para superar las limitaciones CORS, crear una API route en Next.js:

```js
// pages/api/scan.js
export default async function handler(req, res) {
  const { url } = req.query;
  const response = await fetch(url, { method: 'HEAD' });
  const headers = {};
  response.headers.forEach((v, k) => { headers[k] = v; });
  res.json({ status: response.status, headers });
}
```

## APIs públicas utilizadas

- `api.allorigins.win` — Proxy CORS para acceso a headers HTTP
- `crt.sh` — Base de datos pública de Certificate Transparency

## Aviso legal

Esta herramienta realiza **únicamente análisis pasivo** sobre información públicamente disponible. No realiza ataques activos ni explota vulnerabilidades. Úsela exclusivamente en sistemas propios o con autorización explícita del propietario.
