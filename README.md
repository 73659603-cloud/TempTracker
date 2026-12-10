# 🌦️ TempTracker — Dashboard Meteorológico en Tiempo Real

Aplicación web desarrollada para practicar el consumo de APIs externas, geolocalización del navegador y despliegue serverless en **Vercel**, protegiendo las credenciales del servidor mediante variables de entorno.

🔗 **Demo en vivo:** [temp-tracker-seven-liart.vercel.app](https://temp-tracker-seven-liart.vercel.app)

---

## 📸 Vista Previa

| Pantalla de Inicio | Panel Meteorológico (Chupaca) |
| :---: | :---: |
| ![Inicio TempTracker](imagenes/preview-inicio.png) | ![Dashboard TempTracker](imagenes/preview-dashboard.png) |

---

## 🎯 Qué se aprendió y aplicó en este proyecto

* **Consumo seguro de APIs (Proxy Serverless):** En lugar de llamar a **WeatherAPI** directamente desde el navegador (lo que expondría la clave), se creó la ruta `/api/clima` en Vercel para consultar los datos desde el servidor usando `WEATHER_API_KEY`.
* **Geolocalización y Búsqueda:** Detección automática de coordenadas mediante `navigator.geolocation` con geocodificación inversa para identificar el distrito actual, además de buscador manual por ciudad.
* **Indicadores clave:** Visualización en tiempo real de temperatura, condición climática, precipitación en milímetros, índice UV, velocidad del viento y humedad.
* **Diseño Mobile-First:** Interfaz responsiva con estética *Glassmorphism* construida con HTML5, CSS3 (Grid y Flexbox) y JavaScript puro sin librerías pesadas.

---

## 🛠️ Tecnologías Utilizadas

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Backend / Despliegue:** Vercel Serverless Functions & GitHub
* **API Externa:** WeatherAPI

---

## 📁 Estructura del Proyecto

```text
/
├── api/
│   └── clima.js          # Endpoint serverless que consulta WeatherAPI de forma segura
├── imagenes/
│   ├── logo.jpg          # Isotipo de la aplicación
│   ├── buscar.jpg        # Ícono de búsqueda
│   ├── ubicacion.jpg     # Ícono de ubicación GPS
│   ├── lluvia.jpg        # Indicador de precipitación
│   ├── uv.jpg            # Indicador de radiación UV
│   ├── viento.jpg        # Indicador de velocidad del viento
│   ├── humedad.jpg       # Indicador de humedad
│   ├── preview-inicio.png
│   └── preview-dashboard.png
├── index.html            # Estructura principal
├── estilos.css           # Diseño responsivo y glassmorphism
└── codigo.js             # Lógica de interfaz, búsqueda y GPS
