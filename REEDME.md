# Proyecto Final de Programación: Formulario Web de Captura y Portafolio Digital

**Estudiante:** Kevin Alexander Dorante Alvarez  
**Institución:** Universidad Panamericana del Puerto (UNIPAP) – PROCASO Cagua  
**Año:** 2026  

---

## Descripción del Proyecto

Este repositorio consolida las entregas prácticas de la asignatura de Programación como parte de la evaluación sumativa final. Su objetivo es demostrar el uso de tecnologías web (`HTML5`, `CSS3`, `JavaScript`) y herramientas ofimáticas automatizadas (`Excel VBA`) para optimizar procesos administrativos, captura de datos y control de registros.

El proyecto principal (`index.html`) integra en una sola interfaz autónoma:
1. **Formulario Web Interactivo de Captura:** Registro de clientes y solicitudes de crédito comercial con validaciones nativas en HTML5 y verificación lógica en JavaScript.
2. **Base de Datos Local:** Almacenamiento persistente en el navegador mediante `localStorage`, visualización tabular en tiempo real y exportación directa a formato `.csv` compatible con Microsoft Excel.
3. **Portafolio Digital Indexado:** Acceso y resumen estructurado de los sistemas y prácticas desarrolladas durante la Unidad 1.

---

## Características Técnicas del Formulario

* **Campos de entrada y selección:** Tipo de persona, cédula/RIF, razón social, correo electrónico, teléfono, fecha de solicitud, línea de crédito, monto en USD, plazo de pago y observaciones.
* **Controles de validación:**
  * Campos obligatorios (`required`).
  * Expresiones regulares (`pattern`) para cédula/RIF (`V/E/J/G-########`) y formato telefónico (`04XX-XXXXXXX`).
  * Validación de rangos numéricos (`min="500"`, `max="500000"`).
  * Validación nativa de correo electrónico y confirmación de declaración jurada.
* **Gestión de datos:** Persistencia local sin requerir servidor backend, contador dinámico de registros y descarga instantánea de archivo `solicitudes_credito_export.csv`.

---

## Estructura del Repositorio

```text
proyecto-final-programacion/
├── index.html                  # Formulario web interactivo + portafolio indexado
├── README.md                   # Documentación principal del repositorio
├── unidad-1/
│   ├── practica-html-css/      # Maquetación web semántica, estilos CSS3 y multimedia
│   └── base-de-datos-excel/    # Control aduanero automatizado (.xlsm) y macros VBA
└── capturas/                   # Evidencias visuales de funcionamiento y validación