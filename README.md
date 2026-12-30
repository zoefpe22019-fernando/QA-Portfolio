# Fernando Pérez | QA Engineer Portfolio

## Sobre mí

Soy QA Engineer con formación en TripleTen y experiencia práctica en pruebas manuales y automatizadas de software, diseño de casos de prueba, validación de funcionalidades, pruebas de API e identificación y documentación de defectos.

Mi objetivo profesional es contribuir a la calidad, funcionalidad y confiabilidad de los productos digitales mediante la aplicación de metodologías y herramientas de aseguramiento de calidad.

Este portafolio reúne proyectos académicos realizados durante mi formación profesional en Quality Assurance.

## Habilidades técnicas

### Software Testing

- Manual Testing
- Functional Testing
- Test Case Design
- Equivalence Partitioning
- Boundary Value Analysis
- Bug Reporting
- Mobile Application Testing

### API Testing

- REST API Testing
- Postman
- HTTP
- JSON

### Automatización de pruebas

- Python
- Selenium WebDriver
- pytest

### Bases de datos y sistemas

- SQL
- PostgreSQL
- Linux

### Herramientas de documentación

- Google Sheets
- GitHub

---

## Proyecto 1: Urban Routes – Manual & Functional Testing

### Contexto y objetivo

Proyecto desarrollado durante el Sprint 2 del programa de QA Engineering de TripleTen, enfocado en el diseño de pruebas funcionales de una aplicación web de transporte.

El objetivo fue diseñar pruebas para validar campos de entrada y comprobar el cálculo del tiempo y costo de los viajes bajo diferentes condiciones.

### Mi contribución

- Analicé los requisitos funcionales de la aplicación.
- Apliqué técnicas de partición de clases de equivalencia.
- Realicé análisis de valores límite.
- Diseñé datos de prueba válidos e inválidos.
- Diseñé pruebas para la validación de campos de nombre y apellido.
- Consideré escenarios con campos vacíos, números, espacios, signos de puntuación y caracteres especiales.
- Analicé diferentes distancias y rangos de horarios de salida.
- Diseñé casos de prueba para comprobar el cálculo del tiempo y costo de los viajes.
- Documenté identificadores de casos de prueba, precondiciones, pasos y resultados esperados.
- Organicé y optimicé los datos de prueba en hojas de cálculo.

### Herramientas y metodologías

- Google Sheets
- Manual Testing
- Functional Testing
- Test Case Design
- Equivalence Partitioning
- Boundary Value Analysis
- Test Documentation

### Resultados y entregables

Elaboré matrices de datos de prueba y casos de prueba estructurados para evaluar diferentes funcionalidades de Urban Routes, incluyendo la validación de campos de entrada y el cálculo del tiempo y costo de los viajes.

Este proyecto demuestra mi capacidad para analizar requisitos, identificar escenarios relevantes, aplicar técnicas de diseño de pruebas y documentar resultados esperados de manera organizada.

### Evidencias del proyecto

1. [Validación de campos de nombre y apellido](Urban-Routes.webp)
2. [Clases de equivalencia y valores límite de distancias y horarios](Urban-Routes.webp%202.PNG)
3. [Casos de prueba para el cálculo del tiempo y costo del viaje](Urban-Routes.webp%203.PNG)

---

## Proyecto 2: Urban Grocers – REST API Testing

### Contexto y objetivo

Proyecto desarrollado durante el Sprint 4 del programa de QA Engineering de TripleTen, enfocado en las pruebas funcionales de una API REST relacionada con la gestión de productos, kits de comestibles y servicios de entrega.

El objetivo fue verificar el comportamiento de la API ante solicitudes válidas e inválidas, identificar defectos y documentar los resultados obtenidos.

### Mi contribución

- Ejecuté solicitudes HTTP POST utilizando Postman.
- Realicé pruebas positivas y negativas.
- Validé códigos de estado HTTP y respuestas JSON.
- Evalué el comportamiento de la API al agregar productos existentes e inexistentes a un kit.
- Probé parámetros con valores vacíos, espacios y caracteres no válidos.
- Realicé pruebas relacionadas con la disponibilidad y el costo del servicio de entrega Order and Go.
- Comparé los resultados esperados con los resultados obtenidos.
- Identifiqué y documenté defectos.
- Recopilé evidencias mediante capturas de pantalla de las solicitudes y respuestas de la API.

### Herramientas y metodologías

- Postman
- REST API
- HTTP
- JSON
- API Testing
- Positive Testing
- Negative Testing
- Bug Reporting

### Resultados y entregables

Identifiqué y documenté un defecto de validación en el siguiente endpoint:

`POST /api/v1/kits/:id/products`

Al intentar agregar un producto inexistente a un kit, obtuve los siguientes resultados:

| Resultado esperado | Resultado obtenido |
| --- | --- |
| 400 Bad Request | 200 OK |

La API aceptó una solicitud que debía rechazar, lo que evidenció un problema en la validación de productos inexistentes.

Documenté el defecto incluyendo los pasos de reproducción, el resultado esperado, el resultado obtenido y las evidencias correspondientes.

Este proyecto demuestra mi capacidad para ejecutar pruebas de API, analizar respuestas HTTP, identificar comportamientos incorrectos y documentar defectos de software.

### Evidencias del proyecto

- [Documentación y evidencias de pruebas REST API](Urban-Grocers.pdf.pdf)

---

## Formación profesional

**QA Engineering – TripleTen**

Formación práctica en pruebas manuales, automatización de pruebas, pruebas de API, bases de datos y aseguramiento de calidad de software.

---

## Contacto

- **Nombre:** Fernando Pérez
- **Ubicación:** Mexicali, Baja California, México
- **LinkedIn:** [Fernando Pérez](https://www.linkedin.com/in/fernando-perez-bb4a1435a/)
- **GitHub:** [zoefpe22019-fernando](https://github.com/zoefpe22019-fernando)

---

*Portafolio profesional de Quality Assurance. Proyectos académicos realizados durante mi formación en TripleTen.*


---

Portafolio profesional de Quality Assurance en desarrollo.
Proyectos académicos realizados durante mi formación en TripleTen.
