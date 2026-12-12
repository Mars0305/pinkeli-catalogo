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
[App Escritorio Python / Panel Web Móvil]
        │
        ├──► Sube y optimiza fotos (IMG_001.jpg...) ──► Google Drive
        ├──► Crea/actualiza fila de inventario ───────► Google Sheets
        └──► Dispara ?accion=sincronizar ───────────► Google Apps Script (API JSON)
                                                               │
                                                               ▼
                                                 [Catálogo Web (GitHub Pages)]
```

## Estructura de Datos (Google Sheets)

La hoja `Inventario` utiliza las siguientes columnas (`A:I`):

| Columna | Campo | Descripción |
| :--- | :--- | :--- |
| **A** | `Código` | Identificador único correlativo (ej. `PK-001`) |
| **B** | `Nombre` | Nombre comercial de la prenda |
| **C** | `Categoría` | Clasificación en el catálogo |
| **D** | `Color` | Variante o combinación de color |
| **E** | `Talla` | Tallas disponibles separadas por coma (`S, M`) |
| **F** | `Precio` | Precio en Córdobas (`C$`) |
| **G** | `Stock` | Unidades disponibles (`0` oculta la prenda) |
| **H** | `Portada` | URL directa de `IMG_001.jpg` |
| **I** | `Nuevo` | Booleano (`TRUE` / `FALSE`) para insignia de novedad |

## Despliegue

El sitio es 100% estático y se despliega automáticamente desde la rama `main` mediante **GitHub Pages**. Cualquier cambio en inventario o fotografías se refleja sin necesidad de volver a hacer `commit` en este repositorio.