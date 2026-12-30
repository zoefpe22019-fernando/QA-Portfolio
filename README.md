# Fernando Pérez | QA Engineer Portfolio

## Sobre mí

Soy estudiante de Quality Assurance (QA) en TripleTen, con formación práctica en pruebas de software, diseño de casos de prueba, validación de funcionalidades, pruebas de API e identificación y documentación de defectos.

Mi objetivo profesional es desarrollarme como QA Engineer y contribuir a la calidad, funcionalidad y confiabilidad de los productos digitales.

## Habilidades técnicas

- Manual Testing
- Functional Testing
- Test Case Design
- Equivalence Partitioning
- Boundary Value Analysis
- Bug Reporting
- REST API Testing
- HTTP y JSON
- Postman
- SQL y PostgreSQL
- Linux
- Mobile Application Testing
- Python
- Selenium WebDriver

---

## Proyecto 1: Urban Routes – Manual & Functional Testing

### Contexto y objetivo

Proyecto desarrollado durante el Sprint 2 del programa de QA Engineering de TripleTen, enfocado en el diseño de pruebas funcionales y la validación de campos de entrada de una aplicación web.

### Mi contribución

- Analicé los requisitos de los campos de nombre y apellido.
- Apliqué técnicas de partición de clases de equivalencia.
- Realicé análisis de valores límite.
- Diseñé datos de prueba válidos e inválidos.
- Consideré escenarios con campos vacíos, números, espacios, signos de puntuación y caracteres especiales.
- Organicé los escenarios y datos de prueba en una hoja de cálculo.

### Herramientas y metodologías

- Google Sheets
- Manual Testing
- Functional Testing
- Equivalence Partitioning
- Boundary Value Analysis

### Resultados

Elaboré una matriz de datos de prueba para evaluar las restricciones de longitud y los diferentes tipos de caracteres admitidos en los campos de nombre y apellido.

Este proyecto demuestra mi capacidad para analizar requisitos y diseñar pruebas estructuradas.

### Evidencia

[Ver matriz de datos de prueba](Urban-Routes.webp)

---

## Proyecto 2: Urban Grocers – REST API Testing

### Contexto y objetivo

Proyecto desarrollado durante el Sprint 4 del programa de QA Engineering de TripleTen, enfocado en validar el funcionamiento de una API REST relacionada con la gestión de productos y servicios de entrega.

### Mi contribución

- Ejecuté solicitudes HTTP POST utilizando Postman.
- Realicé pruebas positivas y negativas.
- Validé códigos de estado HTTP y respuestas JSON.
- Evalué el comportamiento de la API con productos existentes e inexistentes.
- Probé parámetros con valores vacíos y caracteres no válidos.
- Realicé pruebas relacionadas con la disponibilidad y el costo del servicio de entrega Order and Go.
- Documenté defectos mediante pasos de reproducción, resultados esperados, resultados actuales y capturas de pantalla.

### Herramientas y metodologías

- Postman
- REST API
- HTTP
- JSON
- API Testing
- Bug Reporting

### Resultados

Identifiqué y documenté un defecto en el endpoint:

POST /api/v1/kits/:id/products

Al intentar agregar un producto inexistente a un kit:

- Resultado esperado: 400 Bad Request.
- Resultado actual: 200 OK.

La API aceptó una solicitud que debía rechazar, lo que evidenció un problema de validación.

Este proyecto demuestra mi capacidad para ejecutar pruebas de API, analizar respuestas e identificar comportamientos incorrectos.

### Evidencia

- [Evidencia 1](Urban-Routes.webp)
- [Evidencia 2](Urban-Routes.webp%202.PNG)
- [Evidencia 3](Urban-Routes.webp%203.PNG)

### Evidencia

[Ver documentación y evidencias de pruebas API](Urban-Grocers.pdf.pdf)

---

## Formación profesional

- QA Engineering – TripleTen

## Contacto

- GitHub: https://github.com/zoefpe22019-fernando

---

Portafolio profesional de Quality Assurance en desarrollo.
Proyectos académicos realizados durante mi formación en TripleTen.
