# ♠ Blackjack 21

Un juego de **Blackjack (21)** contra el crupier, con apuestas y fichas. Hecho como
**aplicación web instalable (PWA)** con HTML, CSS y JavaScript puros —sin librerías ni
frameworks— y funciona **sin conexión a internet**.

## ✨ Características

- Mesa de casino con cartas dibujadas en CSS (sin imágenes) y animaciones al repartir.
- Apuestas con fichas y saldo inicial de **$1,000**.
- Reglas completas: pedir, plantarse, **doblar**, blackjack natural (paga 3:2) y el
  crupier juega solo (pide hasta 17).
- Guarda tus fichas y estadísticas en tu propio dispositivo (`localStorage`).
- Tres colores de mesa: esmeralda, azul y burdeos.
- Instalable en el celular y utilizable sin internet (service worker).

## 🎮 Cómo jugar

1. Toca las fichas para armar tu apuesta y pulsa **Repartir**.
2. **Pedir** = otra carta · **Plantarse** = te quedas · **Doblar** = duplicas la apuesta
   y recibes una sola carta.
3. Si te pasas de 21, pierdes. Acércate más que el crupier (sin pasarte) y ganas.

## 🚀 Correrlo en tu computadora

No necesita instalación ni compilación:

1. Abre la carpeta en **Visual Studio Code**.
2. Instala la extensión **Live Server**.
3. Clic derecho en `index.html` → **Open with Live Server**.

> También puedes abrir `index.html` directamente en el navegador, aunque así el modo
> sin conexión no se activa.

## 🌐 Publicarlo

Es un sitio estático: se despliega en **Netlify**, **GitHub Pages** o **Vercel** sin
configuración de build (deja el *build command* vacío). Para generar un **APK de Android**,
usa [PWABuilder](https://www.pwabuilder.com) con la URL del sitio ya publicado.

## 📁 Estructura

    blackjack/
    ├── index.html          # El juego completo (HTML + CSS + JavaScript)
    ├── manifest.json       # Datos de la PWA (nombre, icono, colores)
    ├── service-worker.js   # Caché para funcionar sin internet
    └── icons/              # Iconos de la app

## 🛠️ Hecho con

HTML · CSS · JavaScript (vanilla) · PWA

---

Proyecto personal. ¡Que ganes muchas manos! 🃏
