# Pinkeli Store — Catálogo Web

Catálogo web en línea para **Pinkeli Store** (Masaya, Nicaragua), conectado en tiempo real a un inventario gestionado en **Google Sheets** y **Google Drive** mediante **Google Apps Script**.

## 🌐 Sitio en vivo
- **URL:** [https://mars0305.github.io/pinkeli-catalogo/](https://mars0305.github.io/pinkeli-catalogo/)

## 📁 Estructura del proyecto

```text
pinkeli-catalogo/
├── index.html          # Página principal (Nueva Colección + collage diagonal)
├── catalogo.html       # Catálogo completo con filtros por categoría, talla y buscador
├── detallePrenda.html  # Vista de detalle, galería de fotos, tallas y pedido directo
├── quienes-somos.html  # Identidad de marca, servicios, alcance, misión, visión y valores
├── informacion.html    # Tarifas de envío, puntos céntricos y medios de pago
├── assets/
│   ├── fondo-001.jpeg
│   ├── hero-1.jpeg
│   ├── hero-2.jpeg
│   ├── hero-3.jpeg
│   ├── banproLogo.png  # Logo de Banpro para medios de pago
│   └── lafiseLogo.png  # Logo de Banco LAFISE para medios de pago
└── README.md
```

## ✨ Páginas y funcionalidades

- **`index.html` (Inicio):** Escaparate de la *Nueva Colección* con collage diagonal de 3 fotos, barra de categorías (menú desplegable en móvil), navegación unificada (`Inicio`, `Catálogo`, `Quiénes somos`, `Información`) y botones flotantes de WhatsApp e Instagram.
- **`catalogo.html` (Catálogo):** Consumo dinámico desde Google Apps Script, filtrado por categoría, talla, texto (nombre/color/código) y modo *Solo Nueva Colección*. Etiquetas de estado (*Nuevo* / *Agotada*) y botones flotantes de contacto.
- **`detallePrenda.html` (Detalle de Prenda):** Carrusel de fotos con miniaturas, selector de tallas, estado de disponibilidad, prendas relacionadas y botones grandes directos para pedir por **WhatsApp** o **Instagram** (sin botones flotantes redundantes). Incluye bloque informativo general de envíos con enlace a `informacion.html`.
- **`quienes-somos.html` (Quiénes somos):** Resumen de la tienda, servicios y alcance nacional junto con la historia, enfoque, misión, visión, objetivo y valores de **Pinkeli Store**.
- **`informacion.html` (Información):**
  - **Tarifas de envío:**
    - *Masaya:* puntos céntricos **Gratis** y servicio a domicilio **C$50**.
    - *Managua:* presencial o delivery **desde C$70** según distancia.
    - *Departamentos:* envíos vía **Cargo Trans** (cotización por chat).
  - **Puntos de encuentro frecuentes (tarjetas informativas):**
    - *Masaya:* La Estación, Plaza Paseo, Parque Central, Parque San Miguel y Parque San Jerónimo.
    - *Managua:* Metrocentro, Plaza Inter, Galerías Santo Domingo, Multicentro Las Américas y Centro Comercial Managua.
  - **Medios de pago:** transferencias bancarias (**Banco LAFISE** y **Banpro** con sus respectivos logos) y pago en efectivo (con aviso de pago directo al delivery en Managua).

## 🛠️ Tecnologías usadas
- HTML5, CSS3 (diseño responsivo para móvil, tablet y escritorio) y JavaScript vanilla.
- Google Fonts (*Great Vibes*, *Playfair Display* y *Poppins*).
- Google Sheets + Google Apps Script como API de inventario.
- GitHub Pages para despliegue estático.
