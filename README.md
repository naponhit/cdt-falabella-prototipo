# Prototipo CDT Digital · Banco Falabella

Prototipo interactivo de la apertura y seguimiento de un **Certificado de Depósito a Término (CDT)** digital, inspirado en la experiencia de Banco Falabella Colombia.

> **Aviso:** este es un prototipo de demostración. Tasas, montos, cuentas y textos legales son ilustrativos. No es un producto real ni permite invertir dinero.

## Demo

Disponible en GitHub Pages:

https://naponhit.github.io/cdt-falabella-prototipo/

## Características

- **Inicio:** acceso rápido a abrir un CDT, invitar a aportar y simular rendimientos. Muestra tus CDT activos con su progreso hacia el vencimiento.
- **Invertir:** total invertido, lista de CDT y configuración de renovaciones.
- **Simulador:** valor estimado al vencimiento, gráfico de crecimiento, deslizador de monto ($500.000 a $100.000.000) y selector de plazo (90, 180, 360 y 540 días). Desglosa rendimientos brutos, retención en la fuente (4%) y rendimientos netos.
- **Apertura en 3 pasos:**
  1. Monto y plazo.
  2. Pago de intereses (al vencimiento o mensual), qué hacer al vencer y cuenta de origen.
  3. Revisión, aceptación de términos y confirmación.
- **Invitar a aportar:** pantalla con código QR para que familiares o amigos contribuyan a un CDT meta.
- **Aprender:** guías rápidas sobre CDT, tasa efectiva anual y retención.

## Tecnología

- Un único archivo HTML (`index.html`) con CSS y JavaScript integrados.
- Sin dependencias externas ni procesos de compilación.
- Diseño móvil, con un contenedor de 390 px de ancho en escritorio.

## Cómo ejecutarlo

1. Descarga o clona el repositorio:
   ```bash
   git clone https://github.com/naponhit/cdt-falabella-prototipo.git
   ```
2. Abre `index.html` en tu navegador.
3. Para ver la vista móvil en escritorio, usa las herramientas de desarrollador (F12) y el modo de dispositivo.

## Marca

Se usa la paleta verde de Banco Falabella como referencia visual:

| Uso | Color |
|---|---|
| Verde Falabella | `#7AB317` |
| Verde oscuro | `#4E7F0E` / `#2F4A0B` |
| Lima | `#B5D334` |
| Fondo crema | `#F6F8EE` |
| Gris carbón | `#2B2F2A` |

El isotipo es provisional y no corresponde al logo oficial.

## Limitaciones

- Los CDT abiertos se guardan solo en memoria: se pierden al recargar la página.
- El código QR es decorativo y no codifica ningún enlace real.
- No hay conexión con sistemas bancarios, autenticación ni validación de datos.
- Los textos legales y de Fogafín son genéricos.

## Estructura del repositorio

```
.
├── index.html   # Prototipo completo
└── README.md    # Este archivo
```

## Licencia

Uso educativo y de demostración. Las marcas y logotipos de Banco Falabella pertenecen a sus titulares.
