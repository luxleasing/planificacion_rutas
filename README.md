# Visor de recorridos de filmación 360 · Mendoza

Página estática: `index.html` + `viewer_data.json`. No usa claves ni servidor propio.
El pronóstico se pide a Open-Meteo (gratis, sin API key) desde el navegador al abrir la página y se actualiza cada hora.
El mapa base es OpenStreetMap y Leaflet se carga desde cdnjs.

## Publicar en GitHub Pages
1. Crear un repositorio (puede ser privado si la cuenta tiene Pages para privados; si no, público).
2. Subir `index.html` y `viewer_data.json` a la raíz (o a la carpeta `docs/`).
3. Settings → Pages → Source: "Deploy from a branch" → rama `main`, carpeta `/ (root)` o `/docs` → Save.
4. En uno o dos minutos queda en `https://<usuario>.github.io/<repositorio>/`.

Ojo: un repositorio público expone la red y el plan a cualquiera con el link.

## Probar en la compu
Abrir `index.html` con doble clic no funciona (el navegador bloquea leer `viewer_data.json` desde el disco).
Usar `python -m http.server` en esta carpeta y entrar a http://localhost:8000, o abrir `../visor_recorridos.html`, que trae todo adentro.

## Actualizar el plan
Correr los scripts de `../scripts` (ver `../README.md`) y reemplazar `viewer_data.json`.

## Mapas base
OSM estándar, satelital de Esri (World Imagery, con o sin nombres), topográfico de OpenTopoMap y CARTO claro. Ninguno pide clave.
Google no está incluido: sus términos no permiten cargar sus mosaicos directo en Leaflet. Para usarlo hay que sacar una API key (Map Tiles API, con facturación) y la clave quedaría expuesta en un repo público.
