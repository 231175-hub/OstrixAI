# OstrixAI — Tu conocimiento crece contigo

**Aprendizaje más allá de la conectividad.**

Plataforma educativa offline-first con memoria de aprendizaje personalizada, cuentas locales cifradas e inteligencia artificial híbrida, diseñada para estudiantes de 1.º a 5.º de secundaria rural del Perú.

OstrixAI integra Firebase AI Logic, Gemini Nano y Gemini Cloud para ofrecer una experiencia educativa que se adapta a las condiciones de conectividad, las capacidades del dispositivo y las preferencias de privacidad del estudiante.

Desarrollado en Perú para la categoría Web/Chrome del hackathon **#BuildHybridAI 2026**.

## Estado del proyecto

- Inicio del desarrollo: 16 de noviembre de 2026.
- Presentación oficial: 28 de noviembre de 2026.
- Modalidad de participación: individual.
- Estado: prototipo funcional desplegado y presentado oficialmente en Devpost.
- Licencia: MIT.

## Enlaces oficiales

- [Aplicación web OstrixAI](https://ostrixai.web.app/)
- [Presentación oficial en Devpost](https://devpost.com/software/ostrixai)
- [Video de demostración](https://youtu.be/Y6dT9E6-Hbw)
- [README en inglés](README.md)
- [Licencia MIT](LICENSE)

## Motivación

La conectividad limitada representa una barrera para el acceso a recursos educativos digitales en diversas comunidades rurales del Perú.

OstrixAI nace con el propósito de explorar cómo la inteligencia artificial híbrida puede contribuir a la continuidad del aprendizaje, incluso cuando la conexión a internet es inestable o inexistente.

La propuesta no consiste únicamente en generar respuestas mediante inteligencia artificial, sino en construir un entorno de aprendizaje que permita comprender, practicar, investigar y conservar el conocimiento adquirido.

**El aprendizaje no debería detenerse cuando desaparece la conexión a internet.**

## Capacidades en una sola PWA

### 1. Modo Esencial Offline

Proporciona herramientas educativas que no requieren modelos generativos ni conexión permanente a internet después de la preparación inicial de la aplicación.

- Cuentas locales cifradas.
- Diario académico.
- Apuntes de clase.
- Libro de dudas.
- Libro Eureka.
- Ejercicios curriculares.
- Evaluación determinista.
- Repetición espaciada SM-2.
- Consulta de información previamente almacenada.
- Asistencia pedagógica no generativa para tareas compatibles.

### 2. Inteligencia artificial local

Integración de Gemini Nano mediante Firebase AI Logic para ejecutar inferencias directamente en dispositivos compatibles.

Estrategias utilizadas:

- ONLY_ON_DEVICE.
- PREFER_ON_DEVICE.

La aplicación verifica response.inferenceSource e identifica las respuestas generadas localmente mediante la etiqueta ON_DEVICE.

### 3. Inteligencia artificial en la nube

Integración de Gemini Cloud mediante Firebase AI Logic para consultas que pueden beneficiarse de mayores capacidades de razonamiento.

Características:

- Consentimiento explícito del estudiante.
- Estrategia ONLY_IN_CLOUD.
- Enrutamiento híbrido según la complejidad de la consulta.
- Identificación de respuestas IN_CLOUD.
- Protección mediante Firebase App Check y ReCaptchaEnterpriseProvider.
- Cancelación mediante AbortSignal.
- Control de tiempos de espera.
- Manejo de errores HTTP 403, 404, 429, 500 y 503.

## Validación técnica de Gemini Nano 4

El 28 de noviembre de 2026 se realizó una comprobación adicional de la configuración del modelo local mediante las herramientas internas de Google Chrome.

| Componente | Resultado observado |
|---|---|
| Versión de Chrome | 158.0.8127.37 |
| Componente Gemma 4 | 2026.11.3.1140 |
| Estado de instalación | Ready |
| Progreso de instalación | 100 % |
| Gemma 4 for Built-in AI | Enabled |
| prompt_api_gemma4 | Requested y Available |
| Errores de instalación | Ninguno |
| Inferencia local mediante Firebase AI Logic | ON_DEVICE demostrada |
| Inferencia en la nube | IN_CLOUD demostrada |

Las comprobaciones realizadas mediante chrome://on-device-internals/ y chrome://flags/ respaldan que Gemma 4 se encuentra instalado, habilitado y disponible para la Prompt API de Chrome.

OstrixAI ha demostrado inferencia local mediante Firebase AI Logic en este entorno configurado. Las respuestas individuales no exponen directamente la versión exacta del modelo subyacente.

La inferencia generativa local requiere un dispositivo compatible, Chrome de escritorio, la configuración correspondiente y un modelo previamente descargado.

## Tutor virtual Ostrix

El tutor incorpora cuatro modalidades pedagógicas:

| Modalidad | Propósito |
|---|---|
| Explícame | Comprender conceptos mediante explicaciones y ejemplos. |
| Guíame | Descubrir soluciones mediante pistas y orientación progresiva. |
| Practiquemos | Reforzar conocimientos mediante ejercicios y retroalimentación. |
| Exploremos | Investigar preguntas, relacionar conceptos y desarrollar curiosidad científica. |

El tutor puede utilizar el contexto académico autorizado por el estudiante y permite guardar contenido de sus conversaciones en el diario académico.

## Diario académico

La información se organiza mediante la siguiente estructura:

**Fecha → Asignatura → Sesión → Contenido**

El diario integra:

- Apuntes originales.
- Apuntes enriquecidos mediante inteligencia artificial.
- Dudas académicas.
- Descubrimientos Eureka.
- Actividades de repaso.
- Ejercicios y prácticas académicas.

La gestión de dudas sigue un ciclo pedagógico estructurado:

**Pendiente → En análisis → Explicada → Comprendida**

## Ciclo pedagógico central

**APUNTE → DUDA → TUTOR OSTRIX → EXPLICACIÓN → EJERCICIO → RESULTADO → REPASO SM-2 → PROGRESO**

OstrixAI busca integrar el aprendizaje en un proceso continuo, en lugar de limitar la experiencia educativa a conversaciones aisladas con un modelo generativo.

## Evaluación y seguimiento académico

- Prácticas académicas interactivas.
- Preguntas de selección múltiple.
- Evaluación mediante claves de respuesta.
- Resultados de las prácticas.
- Retroalimentación pedagógica por pregunta.
- Repetición espaciada mediante el algoritmo SM-2.
- Calendario de actividades.
- Seguimiento del progreso por asignatura.
- Recomendaciones pedagógicas.

## Recuperación y verificación del conocimiento

La arquitectura incorpora mecanismos complementarios a la inteligencia artificial generativa:

- Recuperación de conocimiento curricular mediante RAG.
- Optimización de instrucciones y contexto.
- Verificación determinista de operaciones matemáticas seleccionadas.
- Identificación del origen de las respuestas.
- Estrategias de asistencia no generativa.

Estos mecanismos buscan mejorar la confiabilidad educativa, sin asumir que los modelos generativos producen respuestas infalibles.

## Autenticación, privacidad y sincronización

OstrixAI integra mecanismos de protección de la información y gestión individual de cuentas:

- Firebase Authentication.
- Vinculación de cuentas con Google.
- Firebase App Check.
- Almacenamiento local mediante IndexedDB.
- Derivación de claves PBKDF2-SHA256.
- Cifrado AES-GCM-256.
- Separación de información por cuenta.
- Autorización explícita del procesamiento en la nube.
- Sincronización académica mediante Flask y MySQL.
- Exportación local del cuaderno académico.

Los estudiantes pueden continuar utilizando las herramientas locales y autorizar la sincronización de su información académica cuando recuperan la conectividad y disponen de una identidad vinculada.

## Accesibilidad lingüística

OstrixAI incorpora opciones de idioma en español, inglés y quechua.

La plataforma dispone de entradas de glosario quechua chanka utilizables offline. Las traducciones automáticas del español al quechua requieren autorización y revisión lingüística.

El soporte del quechua es experimental y constituye una línea de mejora orientada a una mayor inclusión educativa.

## Arquitectura tecnológica

| Componente | Tecnología |
|---|---|
| Frontend | Angular 20, TypeScript y PrimeNG |
| Aplicación progresiva | PWA y Service Workers |
| Inteligencia artificial híbrida | Firebase AI Logic |
| Inferencia local | Gemini Nano |
| Inferencia en la nube | Gemini Cloud |
| Recuperación de conocimiento | RAG curricular |
| Persistencia local | IndexedDB |
| Seguridad criptográfica | Web Crypto, PBKDF2-SHA256 y AES-GCM-256 |
| Autenticación | Firebase Authentication |
| Protección de servicios | Firebase App Check |
| Backend | Python y Flask |
| Base de datos | MySQL |
| Repetición espaciada | SM-2 |
| Despliegue frontend | Firebase Hosting |
| Despliegue backend | Railway |
| Control de versiones | Git y GitHub |

## Cómo probar OstrixAI

1. Acceder a https://ostrixai.web.app/.
2. Crear una cuenta local de estudiante.
3. Registrar una asignatura y una sesión académica.
4. Guardar apuntes, dudas y descubrimientos Eureka.
5. Abrir el tutor Ostrix y probar sus cuatro modalidades pedagógicas.
6. Comprobar la disponibilidad de Gemini Nano desde Configuración.
7. Realizar una consulta local y verificar la etiqueta ON_DEVICE cuando se utilice inferencia local.
8. Autorizar Gemini Cloud y realizar una consulta compleja mediante Exploremos.
9. Verificar la etiqueta IN_CLOUD cuando se utilice inferencia en la nube.
10. Generar una práctica académica y revisar los resultados.
11. Explorar los repasos SM-2 y el seguimiento del progreso.
12. Desconectar internet después de la preparación inicial y comprobar las funcionalidades offline disponibles.
13. Recuperar la conexión, vincular una cuenta de Google, autorizar la sincronización y comprobar su estado.

No se requieren credenciales compartidas. Cada evaluador puede crear su propia cuenta local de prueba.

Para reproducir la compilación, configuración y despliegue del sistema, consultar el [README técnico en inglés](README.md).

## Desafíos del desarrollo

El desarrollo de OstrixAI implicó superar diferentes dificultades técnicas:

- Disponibilidad y compatibilidad de modelos locales.
- Requisitos de almacenamiento y recursos computacionales.
- Latencia de inferencia.
- Respuestas científicas incorrectas o inconsistentes.
- Optimización de instrucciones.
- Recuperación de conocimiento curricular.
- Validación de operaciones matemáticas.
- Configuración de Firebase AI Logic y App Check.
- Autenticación y vinculación de cuentas.
- Persistencia y sincronización de información.
- Despliegue de la aplicación y del backend.

Las dificultades fueron abordadas mediante experimentación, pruebas de regresión, correcciones progresivas y revisión de las decisiones de arquitectura.

El proyecto demuestra que una aplicación de inteligencia artificial requiere comprender las capacidades y limitaciones de los modelos, además de implementar mecanismos complementarios de ingeniería de software.

## Limitaciones actuales

OstrixAI es un prototipo educativo funcional.

- La inferencia generativa local depende de la compatibilidad del dispositivo y navegador.
- Las respuestas generadas mediante inteligencia artificial pueden contener errores.
- Los tiempos de inferencia varían según los recursos disponibles y la complejidad de la consulta.
- El soporte del quechua requiere validación lingüística adicional.
- Los resultados de aprendizaje todavía no han sido evaluados mediante estudios formales con estudiantes de comunidades rurales.

## Trabajo futuro

- Mejorar la precisión y velocidad de la inferencia local.
- Ampliar los recursos educativos curriculares verificados.
- Mejorar la accesibilidad lingüística en quechua.
- Optimizar el funcionamiento en dispositivos con recursos limitados.
- Fortalecer la accesibilidad y seguridad.
- Realizar pruebas piloto con estudiantes y docentes.
- Evaluar el impacto educativo en comunidades rurales.

## Historial del proyecto

| Fecha | Hito |
|---|---|
| 16/11/2026 | Inicio del desarrollo de OstrixAI. |
| 16–28/11/2026 | Desarrollo, integración de IA híbrida, experimentación, pruebas y despliegue. |
| 28/11/2026 | Presentación oficial en Devpost. |
| 28/11/2026 | Comprobación adicional de la configuración y disponibilidad de Gemma 4. |

## Documentación del proyecto

### Documentación técnica

- [README en inglés — Hackathon](README.md)
- [Arquitectura del sistema](docs/ARQUITECTURA.md)
- [Configuración y despliegue](docs/CONFIGURATION.md)
- [Seguridad y privacidad](docs/SEGURIDAD.md)
- [Decisiones técnicas](docs/DECISIONES-TECNICAS.md)

### Historial de desarrollo y evaluación

Los siguientes documentos conservan las evaluaciones, dificultades y resultados registrados durante las diferentes etapas del desarrollo. Algunas observaciones pueden corresponder a versiones anteriores del sistema.

- [Auditoría técnica de OstrixAI](AUDITORIA-OSTRIXAI-20-PUNTOS.md)
- [Registro del estado de desarrollo](docs/ESTADO-OSTRIXAI.md)
- [Checklist 20/20](docs/CHECKLIST-20-PUNTOS.md)
- [Evidencias de pruebas](docs/PRUEBAS-EVIDENCIAS.md)
- [Bloqueadores externos](docs/BLOQUEADORES.md)
- [Plan del hackathon y guion del video](docs/PLAN-HACKATHON.md)
- [Evaluación estricta de jurado](docs/REPORTE-JURADO.md)

## Licencia

OstrixAI es un proyecto de código abierto distribuido bajo la [licencia MIT](LICENSE).

---

**OstrixAI — Tu conocimiento crece contigo.**

**Learning beyond connectivity.**

Desarrollado en Perú para #BuildHybridAI 2026.
