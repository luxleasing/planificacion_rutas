# Visor de recorridos de filmación 360 · Mendoza

Página estática: `index.html` + `viewer_data.json`. No usa claves ni servidor propio.
El pronóstico se pide a Open-Meteo (gratis, sin API key) desde el navegador al abrir la página y se actualiza cada hora.
El mapa base es OpenStreetMap y Leaflet se carga desde cdnjs.

## Mapas base
OSM estándar, satelital de Esri (World Imagery, con o sin nombres), topográfico de OpenTopoMap y CARTO claro. Ninguno pide clave.
