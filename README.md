<!-- =========================================================================
  GUÍA DE EDICIÓN RÁPIDA (Estos comentarios NO se ven en GitHub)
  - Cambia los enlaces de badges (shields.io) si agregas más redes o tecnologías.
  - En "Sobre la tienda", agrega horarios de atención, métodos de entrega en Masaya/Managua
    o políticas de cambio cuando tu novia defina esos detalles.
  - En "Estructura del proyecto", actualiza los archivos cuando agregues detalle.html o admin.html.
========================================================================= -->

<div align="center">

# 🎀 Pinkeli — Catálogo Digital 🎀

**Moda y estilo desde Masaya, Nicaragua**

[![Instagram](https://img.shields.io/badge/Instagram-%40pinkeli__store-580e13?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/pinkeli_store/)
[![WhatsApp](https://img.shields.io/badge/Pedidos-WhatsApp-3d070a?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/50582041460)
[![Catálogo en Vivo](https://img.shields.io/badge/Catálogo-En%20Vivo-8b1820?style=for-the-badge&logo=githubpages&logoColor=white)](https://mars0305.github.io/pinkeli-catalogo/)

</div>

---

## ✨ Sobre Pinkeli

Catálogo web oficial de **Pinkeli** (`@pinkeli_store`), diseñado con una estética limpia en tonos **rojo vino** y **crema** para explorar prendas disponibles en tiempo real y consultar disponibilidad directamente por WhatsApp sin intermediarios.

<!-- IDEA A FUTURO: Puedes agregar aquí una sección con:
### 📍 Entregas y Envíos
- Entregas personales en Masaya.
- Envíos a departamentos vía [nombre de agencia de envío].
- Métodos de pago: Efectivo / Transferencia bancaria (LAFISE, Banpro, BAC).
-->

---

## 🎨 Identidad Visual

| Elemento | Valor / Referencia | Uso en el catálogo |
| :--- | :--- | :--- |
| **Vino Principal** | `#580e13` | Fondo principal y acentos de marca |
| **Vino Profundo** | `#3d070a` | Degradados, tarjetas y contraste |
| **Vino Tarjeta** | `#2a0507` | Contenedor de prendas y selectores |
| **Crema Suave** | `#fff9f5` | Tipografía principal y bordes sutiles |
| **Tipografía** | Caligráfica + Serif editorial | Encabezado de marca y títulos de prendas |

<!-- IDEA A FUTURO: Si cambian la paleta por temporada (ej. colección navideña o verano),
actualiza aquí los códigos hexadecimales para mantener documentada la guía de estilo. -->

---

## ⚙️ Arquitectura del Sistema

El catálogo funciona con una arquitectura sin costo de servidor (**$0/mes**), conectando herramientas de Google directamente con GitHub Pages:

1. **Google Sheets (`Inventario`)**: Base de datos en tiempo real con control de `Stock`, categorías, tallas, precios en `C$` y prioridad para **Nuevo Drop**.
2. **Google Drive**: Almacenamiento de fotografías organizadas por código de prenda (`PK-XXX`).
3. **Google Apps Script**: API REST en formato JSON (`doGet`) y herramientas internas de gestión de inventario.
4. **GitHub Pages**: Interfaz web responsiva optimizada para dispositivos móviles desde el enlace de Instagram.

---

## 📂 Estructura del Repositorio

```text
pinkeli-catalogo/
├── index.html      # Catálogo principal con buscador, filtros y enlace directo a WhatsApp
└── README.md       # Documentación y guía visual del proyecto
```

<!-- IDEA A FUTURO: Cuando separes las vistas, documenta aquí los nuevos archivos:
├── detalle.html    # Ficha individual con galería de fotos (IMG_1, IMG_2...) y detalles
└── admin.html      # Panel privado para ajuste rápido de stock
-->

---

## 🚀 Flujo de Actualización de Inventario

1. Subir las fotografías de la prenda a su carpeta correspondiente en **Google Drive**.
2. Registrar la prenda en **Google Sheets** con su `ID`, categoría, talla, precio y cantidad en `Stock`.
3. Ejecutar **Catálogo > Sincronizar imágenes de Drive** desde la barra de menú de la hoja.
4. Si la prenda pertenece a un lanzamiento reciente, activar la casilla **Nuevo** para priorizarla al inicio.

---

<div align="center">
  <sub>Desarrollado para <strong>Pinkeli</strong> · Masaya, Nicaragua</sub>
</div>
