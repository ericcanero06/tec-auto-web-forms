# 📋 TEC-Auto Web Forms — Portales Web de Consulta y Solicitud

Conjunto de formularios web interactivos desarrollados para la recepción, validación y gestión de solicitudes de taller (reparaciones de componentes, lectura de UCEs y optimizaciones de software).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 🚀 Funcionalidades y Características Técnicas

* **Generación de Referencia Única por Caso:** Algoritmo en JavaScript que genera dinámicamente una clave alfanumérica única (`TEC-XXXXX`) en la carga del documento para el rastreo y seguimiento del cliente.
* **Validación Dinámica en Cliente (Vanilla JS):**
  * Validación cruzada para exigir al menos la **Matrícula** o el **Chasis (VIN)** antes del envío.
  * Lógica condicional según el tipo de consulta (Vehículo vs. Pieza) ocultando o mostrando campos técnicos requeridos (Ref. Fabricante / Ref. OEM).
* **Gestor Dinámico de Archivos Adjuntos:** Manipulación del DOM en tiempo real para añadir o eliminar casillas de carga de archivos (lecturas de centralita, fotos de pegatinas) según las necesidades del usuario.
* **UI/UX Responsive con Tailwind CSS:** Diseño adaptativo para dispositivos móviles y escritorio con alertas de retroalimentación en pantalla y estados focus/hover optimizados.
* **Integración Endpoint Forminit:** Envío directo multipart (`multipart/form-data`) de datos y archivos adjuntos mediante servicio de procesamiento POST.

## 📁 Estructura del Proyecto

```text
tec-auto-forms/
├── consulta-reparacion.html     # Formulario de consulta técnica y piezas
├── optimizacion-software.html   # Formulario de lectura de centralitas (UCE)
└── README.md                    # Documentación del proyecto