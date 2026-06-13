## Diagrama EDT
<img width="3425" height="210" alt="EDT" src="https://github.com/user-attachments/assets/b0cf6601-a2a1-4ac7-8ec7-f4e1ca04f689" />

## Tabla de Actividades del Proyecto

| Actividad | Descripción | Predecesores | Duración (días) | O | M | P |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | Documento de requisitos y alcance | - | 2 | 1 | 2 | 3 |
| 2 | Documento de gestión de riesgos | - | 2 | 1 | 2 | 3 |
| 3 | Dataset de normas de tránsito recopilados | - | 6 | 3 | 6 | 8 |
| 4 | Documento de limpieza y normalización de datos | 3 | 7 | 4 | 7 | 9 |
| 5 | Dataset segmentado (chunks) | 4 | 3 | 2 | 3 | 4 |
| 6 | Documento de selección del modelo LLM | 1 | 1 | 1 | 1 | 2 |
| 7 | Diseño de prompts documentado | 6 | 1 | 1 | 1 | 2 |
| 8 | Módulo de generación de embeddings | 5, 6 | 3 | 2 | 3 | 4 |
| 9 | Base de datos vectorial configurada | 8 | 2 | 2 | 2 | 3 |
| 10 | Servicio de búsqueda semántica | 9 | 2 | 2 | 2 | 3 |
| 11 | Módulo de construcción de contexto | 7, 10 | 2 | 1 | 2 | 3 |
| 12 | Pipeline RAG integrado | 11 | 3 | 2 | 3 | 4 |
| 13 | Configuración de generación de respuestas | 12 | 2 | 1 | 2 | 3 |
| 14 | Informe de evaluación de respuestas | 13 | 1 | 1 | 1 | 2 |
| 15 | Documento de arquitectura backend | 1 | 2 | 1 | 2 | 3 |
| 16 | API REST implementada | 15 | 8 | 6 | 8 | 10 |
| 17 | Servicio de orquestación RAG | 12, 16 | 4 | 3 | 4 | 5 |
| 18 | Módulo de gestión de sesiones | 17 | 10 | 7 | 10 | 12 |
| 19 | Test de backend implementados | 18 | 1 | 1 | 1 | 2 |
| 20 | Creación bot de telegram | 1 | 1 | 1 | 1 | 2 |
| 21 | Configuración recepción de mensajes | 20 | 6 | 4 | 6 | 7 |
| 22 | Integración del bot con API | 21 | 1 | 1 | 1 | 2 |
| 23 | Documento de arquitectura de despliegue | 1 | 1 | 1 | 1 | 2 |
| 24 | Entorno de bases de datos vectorial desplegado | 9, 23 | 1 | 1 | 1 | 1 |
| 25 | Backend desplegado | 19, 24 | 1 | 1 | 1 | 1 |
| 26 | Mostrar respuestas generadas por el RAG | 22 | 1 | 1 | 1 | 1 |
| 27 | Contenedores Docker configurados | 24, 25, 26 | 1 | 1 | 1 | 1 |
| 28 | Plan y casos de pruebas | 25, 26 | 3 | 2 | 3 | 4 |
| 29 | Informe de pruebas funcionales | 28 | 1 | 1 | 1 | 1 |
| 30 | Informe de evaluación de latencia | 28 | 1 | 1 | 1 | 1 |
| 31 | Informe de seguridad | 28 | 1 | 1 | 1 | 1 |

## Diagrama Ruta Critica
https://lucid.app/lucidspark/4284855d-bc80-4180-961c-890e4156e007/edit?viewport_loc=6806%2C-3700%2C12000%2C6081%2C0_0&invitationId=inv_d56d53c7-7172-42a1-bf1c-51bd7515233f

## Gestión de Riesgos
[Ver documento](<gestion_de_riesgos_rag.pdf>)

## Presupuesto EVM
[Ver documento](<Presupuesto-Proyecto-EVM.xlsx>)
