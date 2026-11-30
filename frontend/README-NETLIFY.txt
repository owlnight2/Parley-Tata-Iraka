PARLEY SMART MONEY · PAQUETE PARA NETLIFY
=========================================

Contiene los 4 HTML estáticos + configuración de Netlify.

ESTRUCTURA:
  index.html                                         ← página de inicio
  Parley_Linemate_2026-27.html                       ← Linemate (con panel live/fallback)
  Parley_Tata_Iraka_2026-27.html                     ← Tata Iraka
  Sistema_Dinero_Inteligente_Polymarket_2026-27.html ← Polymarket
  netlify.toml                                       ← config de build + headers
  _redirects                                         ← regla de 404
  _headers                                           ← cabeceras de seguridad

URL DEL BACKEND:
  Todos los HTML ya tienen window.SM_BACKEND_URL apuntando a:
    https://parley-smartmoney-backend.onrender.com
  Si tu backend tiene otra URL, busca y reemplaza en los 3 HTML:
    sed -i 's|parley-smartmoney-backend.onrender.com|TU-URL.onrender.com|g' *.html

CÓMO SUBIRLO A NETLIFY:

  Opción A (drag & drop, 30 segundos):
    1. Entra en https://app.netlify.com/drop
    2. Arrastra este ZIP (o la carpeta descomprimida)
    3. URL lista al instante

  Opción B (conectando GitHub, para deploys automáticos):
    1. Sube estos archivos a frontend/ de tu repo de GitHub
    2. Netlify → Add new site → Import from GitHub
    3. Publish directory: frontend/
    4. Cada git push hace redeploy automático
