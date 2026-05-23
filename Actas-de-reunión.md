# Actas de Reunión — Challenge #3 IoT 2026-1

## Acta #1 — Planificación del Challenge 3

| Campo | Detalle |
|---|---|
| **Fecha** | 11 de mayo de 2026 |
| **Hora** | 5:00 p.m. – 7:00 p.m. |
| **Lugar** | Universidad de La Sabana – Chía, Cundinamarca |
| **Tema** | Planificación del Challenge 3: Arquitectura MQTT y Migración Cloud |
| **Elaboró** | Juanita Parra Suárez |

**Objetivo:** Definir los bloques arquitectónicos del Challenge #3, estableciendo el flujo de datos telemétricos mediante MQTT desde el nodo ESP32 hasta el Gateway local y la plataforma en la nube.

**Agenda:**
1. Revisión de los nuevos requerimientos y directrices del Challenge #3.
2. Diseño de la topología de red y mensajería MQTT (tópicos de publicación/suscripción).
3. Selección de la base de datos local para el Gateway y la plataforma IoT Cloud.
4. Asignación de responsabilidades iniciales dentro del equipo de trabajo.

**Desarrollo:** El equipo estructuró la transición del prototipo local a la arquitectura telemática global distribuida. Se acordó transmitir todos los datos (PM1.0, PM2.5, PM10, NH3, temperatura, humedad y presión) vía MQTT a un Gateway IoT local para almacenamiento y procesamiento antes de subir a la nube. Juanita coordinó los diagramas funcionales, Daniel analizó los recursos del broker de mensajería y Juan Sebastián estructuró el esquema JSON de variables ambientales.

**Acuerdos y Compromisos:**

| Actividad | Responsable | Fecha |
|---|---|---|
| Diseño del diagrama de arquitectura global | Juanita Parra Suárez | 14-05-2026 |
| Configuración inicial del Broker MQTT | Daniel Pallares Aguirre | 14-05-2026 |
| Definición de estructura JSON de sensores | Juan Sebastián Ulloa | 14-05-2026 |

---

## Acta #2 — Integración del Gateway IoT, Base de Datos y Dashboard Cloud

| Campo | Detalle |
|---|---|
| **Fecha** | 18 de mayo de 2026 |
| **Hora** | 5:00 p.m. – 7:00 p.m. |
| **Lugar** | Universidad de La Sabana – Chía, Cundinamarca |
| **Tema** | Integración del Gateway IoT, Base de Datos y Dashboard Cloud |
| **Elaboró** | Juanita Parra Suárez |

**Objetivo:** Establecer la persistencia de datos local en el Gateway IoT, realizar pruebas de conexión extremo a extremo y diseñar la interfaz gráfica del Dashboard en la plataforma IoT en la nube.

**Agenda:**
1. Despliegue de la base de datos en el dispositivo Gateway.
2. Conexión del cliente MQTT del ESP32 con el Broker y almacenamiento de registros.
3. Configuración del reenvío de datos del Gateway a la plataforma de visualización en la nube.
4. Verificación de comandos remotos (notificaciones y desactivación de alarmas físicas).

**Desarrollo:** Se revisó el flujo de comunicaciones. Juan Sebastián implementó con éxito la publicación de mensajes MQTT desde el ESP32 hacia el Gateway. Daniel configuró el script de escucha en Python del Gateway para almacenar consistentemente los datos en la base de datos local. Juanita desarrolló el diseño del tablero de control global en la nube con vistas responsive, histórico reciente y botones de silenciado remoto del buzzer protegidos por autenticación.

**Acuerdos y Compromisos:**

| Actividad | Responsable | Fecha |
|---|---|---|
| Maquetación final y estilización Cloud UI | Juanita Parra Suárez | 20-05-2026 |
| Optimización de queries de base de datos | Daniel Pallares Aguirre | 20-05-2026 |
| Pruebas de latencia en la publicación MQTT | Juan Sebastián Ulloa | 20-05-2026 |

---

## Acta #3 — Incorporación del Módulo de IA y Pruebas Globales

| Campo | Detalle |
|---|---|
| **Fecha** | 21 de mayo de 2026 |
| **Hora** | 5:00 p.m. – 7:00 p.m. |
| **Lugar** | Universidad de La Sabana – Chía, Cundinamarca |
| **Tema** | Incorporación del Módulo de Inteligencia Artificial y Pruebas Globales |
| **Elaboró** | Juanita Parra Suárez |

**Objetivo:** Integrar el componente de analítica avanzada/Inteligencia Artificial para la predicción de picos de contaminación y compilar el material final de entrega.

**Agenda:**
1. Implementación del módulo de IA de predicción/recomendación basado en el dataset histórico.
2. Integración de las salidas del modelo de IA con la interfaz de alertas del Dashboard.
3. Pruebas de estrés y fallos en la red (validación de reconexiones MQTT).
4. Preparación de las diapositivas de sustentación en inglés y empaquetado del proyecto (.zip).

**Desarrollo:** Daniel integró los parámetros offline y algoritmos predictivos en el backend para proyectar tendencias temporales y generar alertas preventivas ante picos de toxicidad por material particulado. Juan Sebastián ejecutó pruebas globales simulando humo e inyecciones de datos, confirmando propagación de alertas al dashboard global en menos de 2 segundos. Juanita estructuró el documento final de ingeniería y lideró la revisión del material visual de sustentación en inglés.

**Acuerdos y Compromisos:**

| Actividad | Responsable | Fecha |
|---|---|---|
| Redacción final del informe técnico | Juanita Parra Suárez | 25-05-2026 |
| Ajustes finos del script predictivo de IA | Daniel Pallares Aguirre | 23-05-2026 |
| Consolidación de código y empaquetado .zip | Juan Sebastián Ulloa | 24-05-2026 |