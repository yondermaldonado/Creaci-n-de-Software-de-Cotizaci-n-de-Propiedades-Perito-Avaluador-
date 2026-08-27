# 🏠 Creación de Software de Cotización de Propiedades (Perito Avaluador)

**ID de proyecto:** 355
**Ruta:** SCRUM y Metodologías Ágiles — Campuslands, Cúcuta
**Grupo:** M3 · **Docente:** Javier Cuadros Picón

Repositorio de documentación de planteamiento para el desarrollo de un software de **cotización y valoración comercial de propiedades**, dirigido a peritos avaluadores. Contiene el análisis del problema, el levantamiento de requerimientos y la planificación bajo la metodología **SCRUM**.

## 📌 Situación problema

El equipo de arquitectura del Distrito Metropolitano enfrenta ineficiencia operativa en la valoración comercial de predios en las 32 parroquias urbanas. El modelo actual, basado en atención presencial obligatoria, cálculos manuales y consulta analógica de bases de datos, genera:

- **Retrasos** en los tiempos de respuesta al ciudadano.
- **Margen de error humano** en los cálculos de avalúo.
- **Falta de integridad de datos**, dificultando la trazabilidad y actualización en tiempo real de los valores de mercado.

## 📋 Levantamiento de requerimientos

El documento incluye una tabla de preguntas guía respondidas por el equipo (problema actual, información a registrar, cálculos esperados, actores del sistema y restricciones de negocio — el sistema opera únicamente sobre las 32 parroquias del distrito).

### Requerimientos funcionales (extracto)
- Registro, lectura y edición de los datos básicos de una propiedad (ubicación, tipo de inmueble, área, antigüedad, estado general).
- Ingreso de variables de evaluación (estrato, zona, características físicas, factores de valorización).
- Gestión de usuarios (registro, edición, eliminación).
- Ingreso de nuevas propiedades y consulta del historial de valoraciones (últimas 10 por usuario, o el historial completo para el administrador).

### Requerimientos no funcionales (extracto)
- Interfaz clara y de fácil uso, sin necesidad de capacitación avanzada.
- Trazabilidad de los datos utilizados en cada cotización.
- Filtros de historial por tamaño, ubicación, características constructivas y edad de la construcción.

### Historias de usuario
Se documentan historias de usuario con formato de épica, prioridad, actor, descripción, funcionalidad, criterios de aceptación y restricciones (ver `Guia_SCRUM_asd.docx`).

## 🔄 Metodología

Se adopta el marco de trabajo **SCRUM**, dividiendo el proyecto en **Sprints de 1 semana**, con entregas funcionales constantes:

| Sprint | Objetivo |
|---|---|
| Sprint 1 | Gestión de usuarios |
| Sprint 2 | Gestión de propiedad |
| Sprint 3 | Gestión de valoraciones |
| Sprint 4 | Historial de valoraciones |

El seguimiento del trabajo se realiza en un tablero de Jira (ver enlace en `Guia_SCRUM_asd.docx`).

## 📁 Contenido del repositorio

```
Creacion-de-Software-de-Cotizacion-de-Propiedades-Perito-Avaluador/
└── Guia_SCRUM_asd.docx   # Documento de planteamiento: problema, requerimientos,
                            # historias de usuario, metodología SCRUM y conclusiones
```

> Este repositorio contiene actualmente la fase de **análisis y planeación** del proyecto (documento SCRUM). El desarrollo del software aún no está incluido.

## 👥 Equipo

- Kleiderson Jesús Salcedo Rico
- Ricardo José Vargas Gamboa
- Yonder Daniel Maldonado Pabón
- Brayan Rafael Medina Madiedo

## 📄 Licencia

Este proyecto se distribuye con fines educativos. Puedes usarlo y adaptarlo libremente citando la fuente.
