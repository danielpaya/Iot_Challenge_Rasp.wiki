# AIRA — Sistema IoT de Monitoreo de Calidad del Aire
 
> **Universidad de La Sabana · Facultad de Ingeniería · Asignatura: Internet de las Cosas (IoT 2026-1)**
> **Challenge #3 — Fecha límite: 25 de mayo de 2026**
 
---
 
## Tabla de Contenidos
 
1. [Portada e Información General](#1-portada-e-información-general)
2. [Resumen Ejecutivo (Bilingüe)](#2-resumen-ejecutivo-bilingüe)
3. [Contextualización del Problema](#3-contextualización-del-problema)
4. [Matriz de Trazabilidad de Requerimientos](#4-matriz-de-trazabilidad-de-requerimientos)
5. [Arquitectura General](#5-arquitectura-general)
6. [Diseño de Hardware](#6-diseño-de-hardware)
7. [Diseño de Software Embebido](#7-diseño-de-software-embebido)
8. [Edge Gateway — Raspberry Pi](#8-edge-gateway--raspberry-pi)
9. [Persistencia Local con SQLite](#9-persistencia-local-con-sqlite)
10. [Protocolo MQTT hacia Ubidots](#10-protocolo-mqtt-hacia-ubidots)
11. [Persistencia en Supabase y Alarmas de Voz](#11-persistencia-en-supabase-y-alarmas-de-voz)
12. [Módulo de Inteligencia Artificial — AIRA](#12-módulo-de-inteligencia-artificial--aira)
13. [Demonización con systemd](#13-demonización-con-systemd)
14. [Checklist de Despliegue Rápido](#14-checklist-de-despliegue-rápido)
15. [Modelo de Negocio — Business Model Canvas de AIRA](#15-modelo-de-negocio--business-model-canvas-de-aira)
16. [Configuración Experimental y Protocolo de Pruebas](#16-configuración-experimental-y-protocolo-de-pruebas)
17. [Limitaciones y Trabajo Futuro](#17-limitaciones-y-trabajo-futuro)
18. [Uso de Inteligencia Artificial en el Desarrollo](#18-uso-de-inteligencia-artificial-en-el-desarrollo)
19. [Anexos y Referencias Bibliográficas (IEEE)](#19-anexos-y-referencias-bibliográficas-ieee)
---
 
## 1. Portada e Información General
 
| Campo | Detalle |
|---|---|
| **Institución** | Universidad de La Sabana |
| **Facultad** | Facultad de Ingeniería |
| **Integrantes** | Juanita Parra Suárez, Daniel Felipe Pallares Kelvin, Juan Sebastián Ulloa |
| **Asignatura** | Internet de las Cosas — IoT 2026-1 |
| **Desafío** | Challenge #3: Sistema IoT de Monitoreo de Calidad del Aire |
| **Zona de Despliegue** | Área periurbana de Chía, Cundinamarca — Región Sabana Centro, Colombia |
| **Nombre del Sistema** | **AIRA** (*Air Intelligence & Remote Analytics*) |
| **Fecha de Entrega** | 25 de mayo de 2026, 1:15 p.m. |
| **Docente** | Juan Manuel Aranda López King |
 
### 1.1 Tabla de Co-evaluación del Equipo
 
| # | Integrante | Rol Principal | Contribuciones Técnicas Principales |
|---|---|---|---|
| 1 | Juanita Parra Suárez | Ingeniería de Frontend, Documentación y QA | Coordinación de los diagramas funcionales de arquitectura global. Diseño del tablero de control global en la nube con vistas responsive para móvil y computador, histórico reciente y botones de silenciado remoto protegidos por autenticación. Estructuración del documento final de ingeniería y revisión del material visual de sustentación en inglés. Redacción de las tres actas de reunión del equipo. |
| 2 | Daniel Pallares Kelvin | Ingeniería de Edge Computing y Backend | Análisis de los recursos del broker de mensajería MQTT. Configuración del script de escucha en Python del Gateway para almacenar de forma consistente los datos en la base de datos local. Optimización de queries de base de datos SQLite. Integración del módulo de IA con parámetros predictivos en el backend para proyectar tendencias temporales y generar alertas preventivas. |
| 3 | Juan Sebastián Ulloa | Ingeniería de Hardware y Firmware (ESP32) | Definición de la estructura JSON que empaqueta las variables ambientales ($PM_{1}$, $PM_{2.5}$, $PM_{10}$, $NH_3$, temperatura, humedad, presión). Implementación de la publicación de mensajes MQTT desde el cliente embebido en el ESP32 hacia el Gateway. Pruebas de latencia en la publicación MQTT y pruebas globales de estrés simulando humo e inyecciones de datos, confirmando propagación al dashboard en menos de 2 segundos. Consolidación del código y empaquetado final del proyecto (.zip). |
 
---
 
## 2. Resumen Ejecutivo (Bilingüe)
 
### 2.1 Español
 
El presente documento describe el diseño, desarrollo, implementación y validación de **AIRA** (*Air Intelligence & Remote Analytics*), un prototipo funcional de bajo costo para el monitoreo continuo de la calidad del aire en la zona periurbana de Chía, Cundinamarca. El sistema responde a una necesidad real e identificada en la región Sabana Centro, donde la combinación de polvo suspendido proveniente de vías secundarias no pavimentadas, el tránsito vehicular y las emisiones de amoníaco ($NH_3$) derivadas de actividades pecuarias —en particular granjas porcinas y avícolas— genera condiciones de exposición crónica para las comunidades locales.
 
La arquitectura del sistema integra cuatro capas tecnológicas interdependientes: (1) una capa de *sensing* y actuación local en el microcontrolador ESP32, que ejecuta tareas concurrentes bajo FreeRTOS y publica mediciones de material particulado ($PM_{1}$, $PM_{2.5}$, $PM_{10}$), amoníaco ($NH_3$) y variables meteorológicas (temperatura, humedad y presión) a través del protocolo MQTT; (2) una capa de *edge computing* en una Raspberry Pi que actúa como gateway local, orquestando la persistencia en SQLite, el reenvío cloud hacia Ubidots mediante MQTT y la sincronización asíncrona con Supabase; (3) una capa de visualización global accesible desde cualquier punto de Colombia a través de Ubidots y de un dashboard desplegado en GitHub Pages; y (4) una capa de inteligencia artificial denominada **AIRA**, que consume la API Gemini para generar recomendaciones contextualizadas de gestión ambiental, con mecanismos de *cooldown* automático (600 s) y manual (60 s) que protegen el consumo de tokens.
 
El balance entre lógicas locales de alerta —ejecutadas determinísticamente en el ESP32 sin dependencia de conectividad externa— y el análisis en nube proporcionado por AIRA constituye la principal innovación arquitectónica del proyecto, garantizando resiliencia operativa incluso ante interrupciones del enlace a Internet.
 
### 2.2 English
 
This document describes the design, development, implementation, and validation of **AIRA** (*Air Intelligence & Remote Analytics*), a low-cost functional prototype for continuous air-quality monitoring in the peri-urban area of Chía, Cundinamarca. The system addresses a real, well-documented need in the Sabana Centro region, where the combination of suspended dust from unpaved secondary roads, vehicular traffic, and ammonia ($NH_3$) emissions from livestock operations —particularly swine and poultry farms— creates conditions of chronic exposure for local communities.
 
The system architecture integrates four interdependent technology layers: (1) a local sensing and actuation layer on the ESP32 microcontroller, which runs concurrent FreeRTOS tasks and publishes measurements of particulate matter ($PM_{1}$, $PM_{2.5}$, $PM_{10}$), ammonia ($NH_3$), and meteorological variables (temperature, humidity, and pressure) via MQTT; (2) an edge-computing layer on a Raspberry Pi acting as a local gateway, orchestrating persistence to SQLite, cloud forwarding to Ubidots over MQTT, and asynchronous synchronization with Supabase; (3) a global visualization layer accessible from anywhere in Colombia via Ubidots and a GitHub Pages dashboard; and (4) an artificial intelligence layer called **AIRA**, which consumes the Gemini API to generate contextualized environmental management recommendations, protected by automatic (600 s) and manual (60 s) cooldown mechanisms that limit token consumption.
 
The balance between local alert logic —executed deterministically on the ESP32 without dependency on external connectivity— and the cloud-based analysis provided by AIRA represents the principal architectural innovation of the project, ensuring operational resilience even during Internet link interruptions.
 
---
 
## 3. Contextualización del Problema
 
### 3.1 Impacto de los Contaminantes en Sabana Centro
 
La contaminación atmosférica por material particulado fino y gases irritantes constituye una de las principales amenazas para la salud pública en Colombia. Diversas estimaciones recientes señalan que entre 15 000 y 20 000 muertes anuales en el país podrían estar asociadas a la exposición prolongada a la contaminación del aire, principalmente por el incremento de enfermedades respiratorias y cardiovasculares [1]. La exposición prolongada a concentraciones elevadas de $PM_{2.5}$ —partículas con diámetro aerodinámico inferior a 2,5 µm— ha sido vinculada de manera causal con patologías cardiopulmonares, accidentes cerebrovasculares y cáncer de pulmón, dado que su reducido tamaño les permite penetrar hasta los alvéolos pulmonares y cruzar la barrera hematoencefálica [3].
 
En el ámbito regional, un estudio de la **Corporación Autónoma Regional de Cundinamarca (CAR)** reveló que la actividad industrial es responsable de más del 50 % de las partículas $PM_{10}$ en la región de Sabana Centro–Bogotá, en concentraciones que superan los umbrales de riesgo establecidos por la normativa colombiana y los lineamientos de la Organización Mundial de la Salud (OMS) [2]. La OMS recomienda que la concentración anual promedio de $PM_{2.5}$ no supere los **5 µg/m³** y que la concentración diaria no exceda los **15 µg/m³** [4]. Estos valores son frecuentemente superados en zonas periurbanas de Sabana Centro durante episodios de quema de biomasa, inversiones térmicas matutinas o períodos de alta actividad agropecuaria.
 
El gas **dióxido de nitrógeno ($NO_2$)** agrava las enfermedades respiratorias preexistentes y actúa como precursor de ozono troposférico ($O_3$), un oxidante potente con efectos irritantes sobre las vías respiratorias. El **amoníaco ($NH_3$)**, liberado principalmente por la descomposición de excretas animales en granjas porcinas y avícolas, reacciona en la atmósfera con ácidos —$HNO_3$ y $H_2SO_4$— para formar partículas de amonio secundario que contribuyen significativamente a la masa de $PM_{2.5}$ [5].
 
### 3.2 Justificación de Chía como Zona Periurbana de Estudio
 
Chía (latitud 4°51'N, longitud 74°03'O, altitud 2 562 m s.n.m.) es el municipio de mayor actividad pecuaria y de más rápido crecimiento urbanístico en la Sabana Centro cundinamarquesa. Su posición en el corredor vial entre Bogotá y los municipios del norte (Cajicá, Zipaquirá) implica una elevada densidad de tránsito de vehículos pesados. Las vías secundarias sin pavimentar generan resuspensión de polvo mineral ($SiO_2$, $CaCO_3$) con fracción gruesa de $PM_{10}$ en la mañana, cuando el viento norte proveniente del altiplano activa la resuspensión antes de que la capa límite convectiva se desarrolle plenamente.
 
Adicionalmente, la topografía llana de la sabana favorece las inversiones térmicas nocturnas, que atrapan los contaminantes emitidos durante la noche y las primeras horas de la mañana, generando picos de concentración que no son capturados de manera representativa por las estaciones fijas de la red RMCAB de Bogotá, ubicadas a distancias superiores a 15 km. Esta brecha de cobertura espacial justifica plenamente la implementación de un nodo de monitoreo hiperlocal de bajo costo como el propuesto por AIRA.
 
### 3.3 Marco Normativo Aplicable
 
| Parámetro | Norma Colombiana (Res. 2254/2017 MADS) | Guía OMS 2021 | Sensor AIRA |
|---|---|---|---|
| $PM_{2.5}$ (anual) | 25 µg/m³ | 5 µg/m³ | PMS5003 |
| $PM_{2.5}$ (24 h) | 37 µg/m³ | 15 µg/m³ | PMS5003 |
| $PM_{10}$ (anual) | 50 µg/m³ | 15 µg/m³ | PMS5003 |
| $PM_{10}$ (24 h) | 75 µg/m³ | 45 µg/m³ | PMS5003 |
| $NO_2$ (anual) | 60 µg/m³ | 10 µg/m³ | MQ135 (proxy) |
| $NH_3$ | Sin norma específica colombiana | — | MQ135 (proxy) |
 
> **Nota de instrumentación:** El sensor MQ135 no proporciona una medición selectiva de $NH_3$ o $NO_2$. Opera como sensor de gas multicomponente con respuesta cruzada. En el contexto de AIRA se emplea como indicador cualitativo de carga gaseosa total para la generación de alertas. La calibración cuantitativa requeriría un analizador de referencia certificado.
 
---
 
## 4. Matriz de Trazabilidad de Requerimientos
 
| ID | Requisito del Challenge | Componente del Sistema | Implementación Técnica | Estado |
|---|---|---|---|---|
| R-01 | Emplear microcontrolador y Raspberry Pi como Gateway | ESP32 + RPi 4 Model B | Firmware en Arduino/C++ sobre ESP32; gateway Python en RPi | ✅ Implementado |
| R-02 | Medición y transmisión desde ISR o hilos distintos al principal | FreeRTOS — `hardwareTask` en Core 0 | `xTaskCreatePinnedToCore()` con Mutex semaphore | ✅ Implementado |
| R-03 | Almacenamiento local antes de transmisión cloud | SQLite en Raspberry Pi | `air_quality.db` con tabla `readings`, PRAGMA WAL | ✅ Implementado |
| R-04 | Protocolo MQTT entre ESP32 y Gateway | PubSubClient (ESP32) + Paho MQTT (RPi) | Broker Mosquitto local, tópico `sabana/aire/nodo1` | ✅ Implementado |
| R-05 | Protocolo MQTT entre Gateway y plataforma cloud | Paho MQTT hacia Ubidots | `industrial.api.ubidots.com:1883`, autenticación por token | ✅ Implementado |
| R-06 | Plataforma IoT cloud recomendada: Ubidots | Ubidots Industrial | Dashboard Ubidots con variables `pm25`, `pm10`, `nh3`, etc. | ✅ Implementado |
| R-07 | Broker local recomendado: Mosquitto | Eclipse Mosquitto 2.x | Configuración `/etc/mosquitto/conf.d/iot.conf` | ✅ Implementado |
| R-08 | Notificación in-situ: alarma física | LED RGB + Buzzer | Actuación local en ESP32 según estado `Peligro`/`Precaucion` | ✅ Implementado |
| R-09 | Visualización tiempo real en dispositivo IoT | Pantalla LCD I²C 16×2 | Librería LiquidCrystal_I2C, actualización cada segundo | ✅ Implementado |
| R-10 | Tablero de control local (servidor embebido ESP32) | WebServer ESP32 (port 80) | Endpoint `/` con HTML dinámico usando Mutex | ✅ Implementado |
| R-11 | Tablero de control global con acceso desde Colombia | Ubidots + GitHub Pages | Dashboard Ubidots con autenticación; GitHub Pages con JS | ✅ Implementado |
| R-12 | Acceso restringido a usuarios autorizados | Ubidots ACL + Supabase RLS | Token UBIDOTS por usuario; Row-Level Security en Supabase | ✅ Implementado |
| R-13 | Módulo de IA para predicción/recomendación | AIRA — Gemini API | `gateway_ai.py`, cooldown 600 s automático + 60 s manual | ✅ Implementado |
| R-14 | Wiki técnica en GitHub con todos los contenidos requeridos | Este documento | Estructura Markdown con IEEE, diagramas Mermaid, código | ✅ Implementado |
| R-15 | Video demostrativo máximo 5 minutos | Enlace en Teams | Todos los integrantes con cámara encendida | ✅ En producción |
| R-16 | Fusión sensorial para alertas válidas | Lógica de fusión en `hardwareTask` | Condición AND/OR sobre $PM_{2.5}$ y $NH_3$ para clasificación | ✅ Implementado |
 
---
 
## 5. Arquitectura General
 
### 5.1 Descripción de Capas
 
La arquitectura de AIRA sigue el patrón de referencia **ISA-95** adaptado a ecosistemas IoT de baja escala, organizado en cuatro capas lógicas con flujos de datos ascendentes (sensores → nube) y descendentes (recomendaciones IA → actuadores):
 
**Capa 0 — Percepción y Actuación (ESP32):** Es la capa más cercana al proceso físico. El ESP32 ejecuta la lectura de sensores en una tarea FreeRTOS independiente (Core 0), protegida por un Mutex binario. El resultado de la fusión sensorial determina el estado del sistema (`Normal`, `Precaucion`, `Peligro`), que activa los actuadores locales (LED RGB, Buzzer) y alimenta el servidor web embebido. Cada 2 segundos, la tarea principal del Loop (Core 1) publica el JSON de telemetría al broker Mosquitto local vía MQTT.
 
**Capa 1 — Edge Computing (Raspberry Pi Gateway):** El script `gateway_local.py` suscribe al tópico `sabana/aire/nodo1` y al recibir un mensaje ejecuta secuencialmente: (a) persistencia en SQLite local con integridad WAL, (b) sincronización asíncrona con Supabase para el dashboard avanzado, (c) reenvío MQTT al broker cloud de Ubidots y (d) invocación del módulo AIRA para análisis de inteligencia artificial.
 
**Capa 2 — Visualización y Cloud (Ubidots + Supabase):** Ubidots actúa como la plataforma IoT principal de cumplimiento, proporcionando dashboards con autenticación, alertas y almacenamiento histórico en la nube. Supabase funciona como base de datos PostgreSQL en la nube que alimenta el dashboard avanzado de GitHub Pages, incluyendo la Web Speech API para alarmas de voz y la interfaz de usuario de AIRA.
 
**Capa 3 — Inteligencia Artificial (AIRA):** El módulo `gateway_ai.py` consume la API Gemini con un prompt estructurado que incluye los valores actuales de todos los sensores, el estado de alerta y el contexto geográfico periurbano de Chía. Las recomendaciones generadas se almacenan en la tabla `ai_recommendations` de Supabase y se presentan en el dashboard de GitHub Pages.
 
### 5.2 Diagrama de Topología de Red Híbrida
 
```mermaid
graph TD
    subgraph "Nodo IoT — ESP32"
        S1[PMS5003<br/>PM1/PM2.5/PM10] -->|UART| ESP32
        S2[BME280<br/>Temp/Hum/Pres] -->|I²C| ESP32
        S3[MQ135<br/>NH3/Gas] -->|ADC GPIO34| ESP32
        ESP32 -->|GPIO| LED_RGB[LED RGB]
        ESP32 -->|GPIO| BUZZ[Buzzer]
        ESP32 -->|I²C| LCD[LCD 16x2]
        ESP32 -->|HTTP:80| WEB_LOCAL[Web Dashboard Local]
    end
 
    subgraph "Red WLAN — Hotspot 2.4 GHz"
        ESP32 -->|MQTT:1883<br/>sabana/aire/nodo1| MOSQ[Broker Mosquitto<br/>Raspberry Pi]
    end
 
    subgraph "Edge Gateway — Raspberry Pi 4"
        MOSQ --> GW[gateway_local.py]
        GW -->|SQLite WAL| DB[(air_quality.db)]
        GW -->|Python API| SUPA[Supabase Client]
        GW -->|MQTT:1883| UBI[Ubidots Cloud]
        GW -->|HTTP| AIRA_MOD[gateway_ai.py<br/>AIRA — Gemini]
    end
 
    subgraph "Cloud — Visualización Global"
        UBI -->|Dashboard MQTT| UBI_DASH[Ubidots Dashboard<br/>Acceso Autorizado]
        SUPA -->|PostgreSQL REST| GH_PAGES[GitHub Pages<br/>Dashboard Avanzado]
        AIRA_MOD -->|Recomendaciones| GH_PAGES
        GH_PAGES -->|Web Speech API| VOZ[Alarma de Voz<br/>Navegador]
    end
 
    style ESP32 fill:#2d6a4f,color:#fff
    style MOSQ fill:#1d3557,color:#fff
    style GW fill:#457b9d,color:#fff
    style UBI fill:#e63946,color:#fff
    style SUPA fill:#2a9d8f,color:#fff
    style GH_PAGES fill:#264653,color:#fff
    style AIRA_MOD fill:#e9c46a,color:#000
```
 
---
 
## 6. Diseño de Hardware
 
### 6.1 Lista de Componentes y Justificación de Ingeniería
 
| Componente | Modelo | Interfaz | Parámetros Clave | Justificación de Selección |
|---|---|---|---|---|
| Microcontrolador | ESP32-WROOM-32D | — | Dual-core 240 MHz, Wi-Fi 802.11b/g/n, BT 4.2, 520 KB SRAM | SoC de ultra-bajo costo con Wi-Fi integrado y soporte nativo de FreeRTOS. Permite separar tareas de hardware en Core 0 y comunicación en Core 1. |
| Sensor ambiental | Bosch BME280 | I²C (0x76) | T: ±0.5 °C, HR: ±3%, P: ±1 hPa | Sensor de precisión con compensación térmica integrada. Bajo consumo (3.6 µA en modo normal). |
| Sensor de partículas | Plantower PMS5003 | UART 9600 bps | $PM_{1}$/$PM_{2.5}$/$PM_{10}$, rango 0–999 µg/m³ | Sensor láser de dispersión óptica con cámara de conteo activo. Salida digital calibrada. Resolución 1 µg/m³. |
| Sensor de gas | MQ135 | ADC (GPIO34) | Sensible a $NH_3$, $NO_x$, $CO_2$, benceno | Sensor electroquímico de bajo costo. Requiere precalentamiento de 24–48 h. Usado como indicador cualitativo. |
| Display | LCD 16×2 con I²C PCF8574 | I²C (0x27) | 16 columnas × 2 filas, retroiluminación LED | Visualización in-situ de variables y estado de alerta sin dependencia de red. |
| Indicador visual | LED RGB cátodo común | GPIO (25, 26, 27) | Verde/Amarillo/Rojo según estado | Señalización intuitiva y de bajo costo. Sin librería externa. |
| Actuador acústico | Buzzer piezoeléctrico pasivo | GPIO (32) | Frecuencia controlable por PWM | Alerta sonora local ante condición `Peligro`. La función `buzzerMuted` permite silenciarlo desde el dashboard. |
| Cómputo Gateway | Raspberry Pi 4 Model B (4 GB) | Ethernet/Wi-Fi | Cortex-A72, 4 GB LPDDR4, USB 3.0 | Plataforma Linux completa con soporte de Python 3, SQLite, Paho MQTT y cliente Supabase. |
 
### 6.2 Esquema de Conexiones Principales
 
```
ESP32 GPIO21 (SDA) ──────┬──── BME280 SDA
ESP32 GPIO22 (SCL) ──────┼──── BME280 SCL
                         └──── LCD PCF8574 SDA/SCL
 
ESP32 GPIO16 (RX2) ───── PMS5003 TX
ESP32 GPIO17 (TX2) ───── PMS5003 RX
 
ESP32 GPIO34 (ADC) ───── MQ135 AOUT
 
ESP32 GPIO25 ─── R (220Ω) ─── LED RGB Rojo
ESP32 GPIO26 ─── G (220Ω) ─── LED RGB Verde
ESP32 GPIO27 ─── B (220Ω) ─── LED RGB Azul
 
ESP32 GPIO32 ─── Buzzer (+) ─── GND
```
 
### 6.3 Limitaciones de Instrumentación
 
El sensor **MQ135** presenta limitaciones técnicas que deben ser declaradas con transparencia:
 
- **Sensibilidad cruzada:** Responde a múltiples gases simultáneamente ($NH_3$, $NO_x$, $CO$, benceno, alcohol). No es posible discriminar cuantitativamente entre ellos sin un array de sensores y modelos de desmezcla.
- **Deriva térmica:** La resistencia de carga varía con temperatura y humedad, requiriendo compensación cruzada con los datos del BME280. La curva de conductancia sigue el modelo no lineal $R_s/R_0 = a \cdot C^b$, donde $a$ y $b$ son constantes empíricas por gas.
- **Tiempo de calentamiento:** Requiere entre 24 y 48 horas de operación continua antes de alcanzar estabilidad en la respuesta.
En consecuencia, AIRA utiliza el MQ135 como **indicador cualitativo de carga gaseosa** y no como medidor cuantitativo calibrado de $NH_3$ en ppm. Para calibración cuantitativa, sería necesario un analizador de referencia tipo Thermo Scientific 42i o equivalente certificado por el IDEAM [6].
 
---
 
## 7. Diseño de Software Embebido
 
El firmware del ESP32 implementa una arquitectura de doble núcleo bajo FreeRTOS.
 
A continuación se describen los bloques funcionales más relevantes con sus fragmentos de código clave.
 
### 7.1 Configuración de Red y Variables Globales
 
Este bloque define las credenciales de conexión al **Hotspot** y al broker MQTT, así como las variables globales de telemetría compartidas entre los dos núcleos del ESP32.
 
```cpp
const char* ssid        = "Red_Sabana_2.4G";   // SSID del Hotspot
const char* password    = "ClaveSeguraWifi";
const char* mqtt_server = "10.238.66.137";      // IP dinámica de la RPi (ver Sección 8.1)
const int   mqtt_port   = 1883;
const char* mqtt_topic  = "sabana/aire/nodo1";
 
// Variables de telemetría — compartidas entre Core 0 y Core 1
float    tempC = 0.0, humRH = 0.0, pres_hPa = 0.0;
uint16_t pm1_0 = 0, pm2_5 = 0, pm10 = 0;
float    nh3_ppm = 0.0;
String   currentEstado = "Normal";
String   currentCausa  = "Ninguna";
bool     buzzerMuted   = false;
 
// Primitiva de exclusión mutua FreeRTOS
SemaphoreHandle_t dataMutex;
```
 
**Variables clave:** `mqtt_server` debe actualizarse con la IP que la Raspberry Pi recibe dinámicamente del Hotspot (ver Sección 8.1). El `dataMutex` es el semáforo binario que protege el acceso concurrente a todas las variables de telemetría.
 
### 7.2 Tarea de Hardware — Core 0 (`hardwareTask`)
 
Esta tarea corre exclusivamente en el Core 0 del ESP32, separada del `loop()` principal. Se crea en `setup()` con prioridad 2, superior a la del loop, garantizando que las lecturas de sensores no sean interrumpidas por la lógica de comunicación.
 
```cpp
void setup() {
  dataMutex = xSemaphoreCreateMutex();  // Crear Mutex antes de lanzar tareas
  // ...
  xTaskCreatePinnedToCore(
    hardwareTask,   // Función a ejecutar
    "HardwareTask", // Nombre identificador
    4096,           // Tamaño del stack (bytes)
    NULL,           // Parámetros (ninguno)
    2,              // Prioridad — mayor que loop() (prioridad 1)
    NULL,           // Handle de la tarea (no requerido)
    0               // Core 0 — exclusivo para hardware
  );
}
```
 
La tarea corre en un bucle infinito con un ciclo de **1 000 ms** (`vTaskDelay(pdMS_TO_TICKS(1000))`), actualizando los valores de sensores y evaluando la lógica de fusión.
 
### 7.3 Lógica de Fusión Sensorial y Control de Mutex
 
El corazón del firmware es la lógica de fusión sensorial dentro de `hardwareTask`. Esta función evalúa simultáneamente $PM_{2.5}$ y $NH_3$ para clasificar el estado del sistema, y usa el Mutex para garantizar que ninguna otra tarea lea variables a medio actualizar.
 
```cpp
void hardwareTask(void * parameter) {
  for(;;) {
    xSemaphoreTake(dataMutex, portMAX_DELAY);  // ← Adquirir Mutex
 
    // ── Lectura de sensores reales ───────────────────────────────────────
    // BME280: temperatura, humedad y presión
    tempC    = bme.readTemperature();
    humRH    = bme.readHumidity();
    pres_hPa = bme.readPressure() / 100.0F;
 
    // PMS5003: material particulado por UART (readSEN0177)
    if (pms.read(pmsData)) {
      pm1_0 = pmsData.PM_AE_UG_1_0;
      pm2_5 = pmsData.PM_AE_UG_2_5;
      pm10  = pmsData.PM_AE_UG_10_0;
    }
 
    // MQ135: concentración de gas (indicador cualitativo)
    nh3_ppm = readNH3ppm();   // Convierte ADC → ppm con curva Rs/R0 = a·C^b
 
    // ── Fusión Sensorial con voto por mayoría (voteFlagsFusion) ─────────
    // Clasificación multi-umbral: voteKMeans() agrega los flags de los
    // tres sensores y devuelve el estado más crítico detectado.
    String estadoVotado = voteKMeans(pm2_5, nh3_ppm);
 
    if (estadoVotado == "Peligro") {
      currentEstado = "Peligro";
      currentCausa  = (pm2_5 > 55) ? "Alto Material Particulado"
                                    : "Picos de Amoniaco Periurbano";
    } else if (estadoVotado == "Precaucion") {
      currentEstado = "Precaucion";
      currentCausa  = "Incremento moderado de PM2.5";
    } else {
      currentEstado = "Normal";
      currentCausa  = "Condiciones estables";
    }
 
    xSemaphoreGive(dataMutex);             // ← Liberar Mutex
    vTaskDelay(pdMS_TO_TICKS(1000));       // Ceder al scheduler — 1 Hz
  }
}
```
 
**¿Por qué el Mutex es crítico aquí?** Sin él, el Core 1 podría leer `pm2_5` del ciclo N y `currentEstado` del ciclo N-1 simultáneamente, enviando a Ubidots un JSON semánticamente inconsistente. `xSemaphoreTake` bloquea al solicitante hasta que el recurso esté libre; `xSemaphoreGive` lo libera inmediatamente, minimizando la latencia de bloqueo.
 
### 7.4 Publicación MQTT y Servidor Web (Core 1)
 
El `loop()` corre en el Core 1 y maneja dos responsabilidades: publicar al broker MQTT cada 2 segundos y atender peticiones HTTP al dashboard local. Ambas operaciones acceden a las variables de telemetría bajo protección del Mutex.
 
```cpp
void loop() {
  server.handleClient();   // Atiende GET / y GET /data
  if (!mqttClient.connected()) { reconnectMQTT(); }
  mqttClient.loop();
 
  unsigned long now = millis();
  if (now - lastMqttPublishMs >= 2000) {
    lastMqttPublishMs = now;
    publishSensorDataMQTT();   // Serializa JSON bajo Mutex y publica
  }
  delay(2);  // Cede tiempo al scheduler FreeRTOS
}
```
 
### 7.5 Control Remoto de Alarma Física desde el Dashboard Global
 
El ESP32 suscribe al tópico de comando descendente `sabana/aire/nodo1/cmd` para recibir instrucciones de silenciado desde el dashboard de GitHub Pages. El flujo completo es:
 
**GitHub Pages → Supabase → Raspberry Pi → MQTT local → ESP32 → Buzzer/LED**
 
```cpp
// Tópico de comandos descendentes
const char* mqtt_cmd_topic = "sabana/aire/nodo1/cmd";
 
// Constantes de comando
const String CMD_MUTE   = "MUTE";
const String CMD_UNMUTE = "UNMUTE";
 
// Callback de recepción de comandos MQTT
void onMqttMessage(char* topic, byte* payload, unsigned int length) {
  String msg = "";
  for (unsigned int i = 0; i < length; i++) {
    msg += (char)payload[i];
  }
  msg.trim();
 
  if (String(topic) == mqtt_cmd_topic) {
    if (msg == CMD_MUTE) {
      xSemaphoreTake(dataMutex, portMAX_DELAY);
      buzzerMuted = true;
      xSemaphoreGive(dataMutex);
      noTone(BUZZER_PIN);   // Detiene el buzzer inmediatamente
    } else if (msg == CMD_UNMUTE) {
      xSemaphoreTake(dataMutex, portMAX_DELAY);
      buzzerMuted = false;
      xSemaphoreGive(dataMutex);
    }
  }
}
 
// Función auxiliar invocada desde gateway_local.py
// publish_alarm_command_to_esp(cmd): publica CMD_MUTE o CMD_UNMUTE
// al broker Mosquitto local, que lo reenvía al ESP32 suscrito.
```
 
La función `publish_alarm_command_to_esp()` del gateway publica el comando al broker Mosquitto local (`sabana/aire/nodo1/cmd`). El ESP32, suscrito a ese tópico, recibe el mensaje en `onMqttMessage()` y actualiza `buzzerMuted` bajo protección del Mutex antes de actuar sobre el hardware.
 
### 7.6 Diagrama de Concurrencia FreeRTOS
 
```mermaid
sequenceDiagram
    participant C0 as Core 0<br/>hardwareTask()
    participant MX as Mutex<br/>dataMutex
    participant C1 as Core 1<br/>loop()
    participant MQTT as Broker<br/>Mosquitto
 
    loop Cada 1000 ms
        C0->>MX: xSemaphoreTake(portMAX_DELAY)
        Note over MX: Mutex tomado — Core 1 bloqueado si intenta acceder
        C0->>C0: Leer sensores<br/>Fusión sensorial<br/>Actualizar estado
        C0->>MX: xSemaphoreGive()
        Note over MX: Mutex liberado
    end
 
    loop Cada 2000 ms
        C1->>MX: xSemaphoreTake(portMAX_DELAY)
        C1->>C1: Serializar JSON<br/>de variables globales
        C1->>MX: xSemaphoreGive()
        C1->>MQTT: publish("sabana/aire/nodo1", json)
    end
 
    loop Bajo demanda HTTP
        C1->>MX: xSemaphoreTake(portMAX_DELAY)
        C1->>C1: Construir HTML<br/>con variables actuales
        C1->>MX: xSemaphoreGive()
        C1-->>C1: server.send(200, html)
    end
```
 
---
 
## 8. Edge Gateway — Raspberry Pi
 
### 8.1 Configuración de Red — Conexión por Hotspot
 
> **Corrección de infraestructura real:** En el despliegue del proyecto **no se utilizó IP estática cableada**. La Raspberry Pi se conectó a través de un **Hotspot Wi-Fi** (punto de acceso móvil o local), obteniendo su dirección IP de forma dinámica mediante DHCP.
 
Para conocer la IP que la Raspberry Pi recibió del Hotspot —y que debe configurarse como `mqtt_server` en el firmware del ESP32— se ejecuta:
 
```bash
hostname -I
# Ejemplo de salida: 192.168.x.x  (la primera IP es la de la interfaz Wi-Fi)
```
 
Alternativamente, la IP puede consultarse desde el dispositivo que provee el Hotspot (celular o router), revisando la tabla de dispositivos conectados.
 
> **Importante:** Como la IP es dinámica, debe verificarse y actualizarse en el firmware del ESP32 cada vez que la Raspberry Pi se reconecte al Hotspot en una sesión nueva. Para entornos de producción, se recomienda configurar una IP reservada (DHCP estático) en el router del Hotspot usando la dirección MAC de la Raspberry Pi.
 
### 8.2 Instalación de Dependencias
 
```bash
# Actualizar el sistema operativo Raspberry Pi OS
sudo apt update && sudo apt upgrade -y
```
Mantiene el sistema con los últimos parches de seguridad y versiones de paquetes.
 
```bash
# Instalar herramientas del sistema necesarias
sudo apt install -y python3 python3-pip python3-venv mosquitto mosquitto-clients sqlite3 git
```
 
- **`python3` / `python3-pip`:** Intérprete Python 3 y su gestor de paquetes. El gateway está escrito íntegramente en Python.
- **`python3-venv`:** Permite crear entornos virtuales aislados, evitando conflictos entre las dependencias del gateway y las del sistema operativo.
- **`mosquitto`:** El broker MQTT local que recibe los mensajes del ESP32.
- **`mosquitto-clients`:** Herramientas de línea de comandos (`mosquitto_pub`, `mosquitto_sub`) para probar la conectividad MQTT sin necesidad del ESP32.
- **`sqlite3`:** Cliente CLI para inspeccionar y consultar la base de datos `air_quality.db` directamente desde la terminal.
- **`git`:** Control de versiones para clonar el repositorio del proyecto.
```bash
# Habilitar e iniciar el broker Mosquitto
sudo systemctl enable mosquitto   # Registra Mosquitto para inicio automático al arrancar
sudo systemctl start mosquitto    # Inicia el servicio inmediatamente
sudo systemctl status mosquitto   # Verificar: debe mostrar "Active: active (running)"
```
 
- **`systemctl enable`:** Crea un enlace simbólico en los targets de arranque de systemd, garantizando que Mosquitto se inicie automáticamente en cada reinicio de la Raspberry Pi.
- **`systemctl start`:** Inicia el servicio en la sesión actual sin necesidad de reiniciar.
```bash
# Clonar el repositorio
git clone https://github.com/danielpaya/Iot_Challenge_Rasp.git /home/pi/aira-chia-iot
cd /home/pi/aira-chia-iot
```
 
```bash
# Crear y activar el entorno virtual Python
python3 -m venv .venv       # Crea el entorno en la carpeta .venv/
source .venv/bin/activate   # Activa el entorno — el prompt cambia a (.venv)
```
El entorno virtual aisla las dependencias del proyecto (paho-mqtt, supabase, etc.) del Python del sistema, evitando conflictos de versiones.
 
```bash
# Instalar dependencias Python del proyecto
pip install --upgrade pip
pip install paho-mqtt supabase python-dotenv requests
```
 
- **`paho-mqtt`:** Cliente MQTT para Python — maneja la suscripción al broker local y la publicación al broker cloud de Ubidots.
- **`supabase`:** SDK oficial de Supabase para Python — gestiona inserciones y consultas a la base de datos PostgreSQL en la nube.
- **`python-dotenv`:** Carga las variables de entorno desde el archivo `.env`, manteniendo las claves API fuera del código fuente.
- **`requests`:** Librería HTTP para realizar las llamadas POST a la API de Gemini desde el módulo AIRA.
```bash
# Crear el archivo de variables de entorno y asegurar permisos
cat > .env << 'EOF'
SUPABASE_URL=https://<tu-proyecto>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
UBIDOTS_MQTT_ENABLED=true
UBIDOTS_MQTT_HOST=industrial.api.ubidots.com
UBIDOTS_MQTT_PORT=1883
UBIDOTS_TOKEN=<tu-token-ubidots>
UBIDOTS_DEVICE_LABEL=aira-chia-nodo1
GEMINI_API_KEY=<tu-api-key-gemini>
EOF
 
chmod 600 .env   # Solo el propietario puede leer/escribir — protege las claves API
```
 
### 8.3 Configuración de Mosquitto
 
```ini
# /etc/mosquitto/conf.d/iot.conf
 
listener 1883 0.0.0.0        # Escucha en todas las interfaces de red (Wi-Fi del Hotspot)
persistence true              # Mantiene sesiones y mensajes QoS > 0 ante reinicios
persistence_location /var/lib/mosquitto/
log_dest file /var/log/mosquitto/mosquitto.log
log_type all
allow_anonymous true          # Prototipo: sin autenticación. Producción: usar password_file
max_packet_size 65536
message_size_limit 8192
```
 
### 8.4 Script `gateway_local.py` — Descripción Modular
 
A continuación se describen sus funciones principales con los fragmentos de código esenciales.
 
#### 8.4.1 Inicialización — Carga de Entorno y Cliente Supabase
 
Al arrancar, el script carga las variables de entorno y crea el cliente Supabase. Si las claves no están configuradas, el cliente queda como `None` y las funciones de Supabase simplemente retornan `False` sin interrumpir el flujo.
 
```python
load_dotenv(os.path.join(os.path.dirname(__file__), '.env'))
 
sb_url = os.getenv("SUPABASE_URL")
sb_key = os.getenv("SUPABASE_SERVICE_ROLE_KEY")
supabase: Client = create_client(sb_url, sb_key) if sb_url and sb_key else None
```
 
**Variables clave:** `SUPABASE_SERVICE_ROLE_KEY` es la clave de servicio con permisos de escritura. Nunca debe exponerse en el frontend; por eso el cliente Supabase reside exclusivamente en el backend de la Raspberry Pi.
 
#### 8.4.2 Función `save_reading_supabase` — Sincronización con Supabase
 
Inserta el registro de telemetría en la tabla `readings` de Supabase. Si `supabase` es `None` (claves no configuradas), retorna `False` de forma silenciosa.
 
```python
def save_reading_supabase(row: dict) -> bool:
    if supabase is None:
        return False
    try:
        supabase.table("readings").insert(row).execute()
        return True
    except Exception as e:
        print(f"[Supabase] Error al insertar: {e}")
        return False
```
 
#### 8.4.3 Función `publish_cloud_mqtt` — Reenvío a Ubidots
 
Esta es la **ruta oficial de cumplimiento MQTT cloud**. Crea una conexión MQTT efímera hacia `industrial.api.ubidots.com`, publica el payload y desconecta inmediatamente. La autenticación se realiza pasando el token Ubidots como `username`.
 
```python
def publish_cloud_mqtt(row: dict) -> bool:
    if not UBIDOTS_MQTT_ENABLED or not UBIDOTS_TOKEN:
        return False
    try:
        ubidots_payload = {
            "pm25": row["pm25"], "pm10": row["pm10"], "nh3": row["nh3"],
            "temperature": row["temperature"], "humidity": row["humidity"],
            "estado_code": estado_to_code(row["estado"]),  # Numérico: 0/1/2
        }
        client = mqtt.Client(client_id="Gateway_Pi_Cloud")
        client.username_pw_set(UBIDOTS_TOKEN, password="")  # Token como username
        client.connect(UBIDOTS_MQTT_HOST, UBIDOTS_MQTT_PORT, 60)
        result = client.publish(UBIDOTS_TOPIC, json.dumps(ubidots_payload), qos=0)
        client.disconnect()
        return result.rc == mqtt.MQTT_ERR_SUCCESS
    except Exception as e:
        print(f"[Ubidots] Error MQTT: {e}")
        return False
```
 
**Variable clave:** `estado_to_code()` convierte el estado cualitativo (`"Normal"`, `"Precaucion"`, `"Peligro"`) a enteros (0, 1, 2) porque Ubidots solo acepta variables numéricas.
 
#### 8.4.4 Callback `on_message` — Punto de Orquestación
 
Es el callback central del gateway. Se invoca automáticamente por Paho MQTT cada vez que el broker recibe un mensaje del ESP32. Coordina secuencialmente todas las operaciones: persistencia local, sincronización cloud y análisis IA.
 
```python
def on_message(client, userdata, msg):
    try:
        payload_raw   = json.loads(msg.payload.decode("utf-8"))
        timestamp_utc = datetime.now(timezone.utc).isoformat()
        row = {
            "timestamp_utc": timestamp_utc,
            "pm25": payload_raw.get("pm25"),
            "nh3":  payload_raw.get("nh3"),
            "estado": payload_raw.get("estado"),
            # ... resto de campos
        }
        sql_ok  = save_reading_sqlite(row)    # 1º — Persistencia local
        sb_ok   = save_reading_supabase(row)  # 2º — Sync cloud
        mqtt_ok = publish_cloud_mqtt(row)     # 3º — Reenvío Ubidots
 
        from gateway_ai import process_aira_logic
        ai_processed = process_aira_logic(row)  # 4º — Módulo IA (si aplica)
    except Exception as e:
        print(f"[MSG] Error: {e}")
```
 
**Importación diferida:** `from gateway_ai import process_aira_logic` se importa dentro del callback (no al inicio del módulo) para evitar que un error en la inicialización del módulo IA impida el arranque completo del gateway.
 
---
 
## 9. Persistencia Local con SQLite
 
### 9.1 Justificación del Motor de Base de Datos
 
SQLite es el motor elegido para la capa de persistencia local del gateway por las siguientes razones de ingeniería:
 
- **Sin proceso servidor:** Opera como biblioteca embebida en el proceso Python, eliminando la necesidad de administrar un daemon separado en la Raspberry Pi.
- **Confiabilidad ante cortes de energía:** El modo WAL (*Write-Ahead Logging*) garantiza la integridad transaccional incluso ante interrupciones abruptas de alimentación.
- **Rendimiento en escritura concurrente:** WAL permite lecturas concurrentes mientras se realiza una escritura, eliminando bloqueos entre el gateway y posibles procesos de exportación paralelos.
- **Portabilidad:** Un único archivo `air_quality.db` puede copiarse íntegramente para respaldo o análisis offline.
### 9.2 Esquema Relacional
 
```sql
CREATE TABLE IF NOT EXISTS readings (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp_utc TEXT    NOT NULL,   -- ISO 8601 UTC
    pm1           REAL,
    pm25          REAL,
    pm10          REAL,
    nh3           REAL,
    temperature   REAL,
    humidity      REAL,
    pressure      REAL,
    estado        TEXT,               -- "Normal" | "Precaucion" | "Peligro"
    causa         TEXT,
    muted         INTEGER,            -- 0 = activa, 1 = silenciada
    raw_json      TEXT NOT NULL       -- Payload JSON original del ESP32
);
 
CREATE INDEX IF NOT EXISTS idx_readings_timestamp ON readings (timestamp_utc DESC);
CREATE INDEX IF NOT EXISTS idx_readings_estado    ON readings (estado);
```
 
### 9.3 Justificación de los PRAGMAs
 
**`PRAGMA journal_mode=WAL`:** Activa el modo *Write-Ahead Logging*. En el modo por defecto (DELETE/ROLLBACK), cada escritura bloquea completamente el archivo. Con WAL, las escrituras van a un log separado (`air_quality.db-wal`) y se consolidan periódicamente, permitiendo lecturas concurrentes sin bloqueo.
 
**`PRAGMA busy_timeout=5000`:** Configura 5 000 ms de espera antes de devolver `SQLITE_BUSY`. Sin este pragma, SQLite devuelve el error inmediatamente ante contención, causando pérdida silenciosa de registros. El valor de 5 segundos es conservador dado que las escrituras individuales tardan menos de 10 ms.
 
**Evidencia de funcionamiento — Base de Datos y Consola SQLite:**
 
![Evidencia de Base de Datos y Consola en SQLite](WhatsApp%20Image%202026-05-24%20at%201.48.55%20PM.jpeg)
 
### 9.4 Diagrama de Secuencia — Flujo de Persistencia
 
```mermaid
sequenceDiagram
    participant ESP as ESP32
    participant MQ as Mosquitto<br/>(localhost:1883)
    participant GW as gateway_local.py
    participant DB as SQLite<br/>air_quality.db
    participant SB as Supabase<br/>(PostgreSQL)
    participant UBI as Ubidots<br/>(MQTT Cloud)
 
    ESP->>MQ: PUBLISH sabana/aire/nodo1<br/>{pm25:28, nh3:1.5, ...}
    MQ->>GW: on_message() callback
    GW->>GW: Parsear JSON / Generar timestamp_utc
    GW->>DB: INSERT INTO readings (PRAGMA WAL)
    DB-->>GW: Confirmación (id=N)
    GW->>SB: table("readings").insert(row)
    SB-->>GW: HTTP 201 Created
    GW->>UBI: PUBLISH /v1.6/devices/aira-chia-nodo1
    UBI-->>GW: MQTT PUBACK
    GW->>GW: process_aira_logic(row)
    Note over GW: Verificar cooldown antes de llamar Gemini
```
 
---
 
## 10. Protocolo MQTT hacia Ubidots
 
### 10.1 Arquitectura de la Conexión Cloud
 
Ubidots opera como la **plataforma IoT de cumplimiento MQTT cloud oficial** del sistema AIRA. Su soporte nativo del estándar OASIS MQTT 3.1.1 con autenticación por token es compatible con el cliente Paho MQTT sin modificaciones.
 
> **Restricción crítica:** Supabase no implementa un broker MQTT y no puede ser la plataforma IoT principal. La ruta de cumplimiento MQTT cloud es siempre: **Raspberry Pi Gateway → `industrial.api.ubidots.com:1883` → Ubidots Dashboard**.
 
### 10.2 Mapeo de Variables y Codificación de Estado
 
```python
def estado_to_code(estado_str: str) -> int:
    est = str(estado_str).lower()
    if "peligro"    in est: return 2
    if "precaucion" in est: return 1
    return 0   # Normal
```
 
Payload JSON publicado al tópico `/v1.6/devices/aira-chia-nodo1`:
 
```json
{
    "pm1": 12.0, "pm25": 28.0, "pm10": 40.0, "nh3": 1.50,
    "temperature": 16.5, "humidity": 72.0, "pressure": 1013.2,
    "estado_code": 0, "muted": 0
}
```
 
### 10.3 Configuración del Dashboard en Ubidots
 
| Widget | Variable | Tipo | Umbrales de Color |
|---|---|---|---|
| Gauge $PM_{2.5}$ | `pm25` | Gauge circular | Verde ≤25, Amarillo 26–55, Rojo >55 µg/m³ |
| Gauge $PM_{10}$ | `pm10` | Gauge circular | Verde ≤50, Amarillo 51–75, Rojo >75 µg/m³ |
| Línea Temporal PM | `pm25`, `pm10`, `pm1` | Line chart | Multi-variable, ventana 1 hora |
| Indicador $NH_3$ | `nh3` | Termómetro | Verde ≤3.0, Rojo >4.0 ppm |
| Estado Sistema | `estado_code` | Indicator | 0=Verde, 1=Amarillo, 2=Rojo |
| Temperatura | `temperature` | Valor numérico | — |
| Humedad | `humidity` | Gauge semicircular | — |
 
**Evidencia de funcionamiento — Tablero de Telemetría en Ubidots Cloud:**
 
![Evidencia del Tablero de Telemetría en Ubidots Cloud](WhatsApp%20Image%202026-05-24%20at%201.47.44%20PM.jpeg)
 
---
 
## 11. Persistencia en Supabase y Alarmas de Voz
 
### 11.1 Configuración del Proyecto en Supabase
 
```sql
-- Tabla principal de lecturas
CREATE TABLE IF NOT EXISTS public.readings (
    id            BIGSERIAL    PRIMARY KEY,
    timestamp_utc TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    pm1           NUMERIC(8,2), pm25 NUMERIC(8,2), pm10 NUMERIC(8,2),
    nh3           NUMERIC(8,3), temperature NUMERIC(6,2),
    humidity      NUMERIC(6,2), pressure NUMERIC(8,2),
    estado        VARCHAR(20),  causa TEXT,
    muted         BOOLEAN DEFAULT FALSE, raw_json JSONB
);
 
-- Tabla de recomendaciones AIRA
CREATE TABLE IF NOT EXISTS public.ai_recommendations (
    id              BIGSERIAL   PRIMARY KEY,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    recommendation  TEXT        NOT NULL,
    confidence      VARCHAR(10),
    action_required BOOLEAN     DEFAULT FALSE
);
 
-- Índices y Row-Level Security
CREATE INDEX idx_readings_ts ON public.readings (timestamp_utc DESC);
ALTER TABLE public.readings           ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.ai_recommendations ENABLE ROW LEVEL SECURITY;
 
CREATE POLICY "readings_insert_service" ON public.readings
    FOR INSERT TO service_role WITH CHECK (true);
CREATE POLICY "readings_select_anon" ON public.readings
    FOR SELECT TO anon USING (true);
CREATE POLICY "ai_recs_select_anon" ON public.ai_recommendations
    FOR SELECT TO anon USING (true);
```
 
### 11.2 Web Speech API — Alarmas de Voz en GitHub Pages
 
El dashboard implementa alarmas de voz mediante la **Web Speech API** nativa del navegador, sin dependencias externas de text-to-speech.
 
```javascript
const synth = window.speechSynthesis;
let lastAlarmEstado = null;
 
function triggerVoiceAlarm(estado, causa) {
    if (estado !== 'Peligro' || lastAlarmEstado === 'Peligro') return;
    const utterance = new SpeechSynthesisUtterance(
        `¡Alerta AIRA! Contaminación en nivel PELIGRO. Causa: ${causa}.`
    );
    utterance.lang = 'es-CO';
    synth.cancel();
    synth.speak(utterance);
    lastAlarmEstado = estado;
}
 
// Polling a Supabase cada 3 segundos
setInterval(async () => {
    const res = await fetch(`${SUPABASE_URL}/rest/v1/readings?order=timestamp_utc.desc&limit=1`,
        { headers: { 'apikey': SUPABASE_ANON_KEY } });
    const [latest] = await res.json();
    if (latest) triggerVoiceAlarm(latest.estado, latest.causa);
}, 3000);
```
 
> **Nota:** Chrome requiere interacción previa del usuario antes de sintetizar voz (política de autoplay). El dashboard muestra un botón "Activar alarmas de voz" en el primer acceso para cumplir esta restricción.
 
**Evidencia de funcionamiento — Inserción y Persistencia Remota en Supabase:**
 
![Evidencia de Inserción y Persistencia Remota en Supabase](WhatsApp%20Image%202026-05-24%20at%201.48.55%20PM%20(1).jpeg)
 
---
 
## 12. Módulo de Inteligencia Artificial — AIRA
 
### 12.1 Descripción del Módulo
 
**AIRA** convierte datos crudos de telemetría ambiental en recomendaciones accionables para autoridades locales, consumiendo la API Gemini (`gemini-2.5-flash-preview-09-2025`) desde el backend de la Raspberry Pi a través de la librería oficial `google-genai`. La clave API nunca se expone en el frontend.
 
> **Nota de implementación:** El módulo `gateway_ai.py` utiliza la librería `google-genai` (SDK oficial de Google) para las llamadas a la API Gemini, no `requests` directamente. El fragmento de código de la sección 12.3 muestra la interfaz HTTP equivalente para mayor claridad pedagógica; en producción se emplea `genai.Client` con `client.models.generate_content()`.
 
### 12.2 Protección de Claves API
 
```bash
ls -la /home/pi/aira-chia-iot/.env
# -rw------- 1 pi pi 312 May 23 2026 .env
```
 
El `.gitignore` excluye `.env`, `*.db`, `*.db-wal` y `.venv/` del repositorio.
 
### 12.3 Código del Módulo — `gateway_ai.py`
 
El módulo implementa las siguientes funciones y mecanismos de control de costos:
 
**Constantes de Cooldown y Backoff:**
 
```python
#!/usr/bin/env python3
"""
gateway_ai.py — Módulo de Inteligencia Artificial AIRA
Universidad de La Sabana · IoT Challenge #3 · 2026-1
Modelo: gemini-2.5-flash-preview-09-2025
"""
 
import os
import time
import json
import requests
from datetime import datetime, timezone
from dotenv import load_dotenv
 
load_dotenv(os.path.join(os.path.dirname(__file__), '.env'))
 
# ── Configuración del modelo ────────────────────────────────────────────────
GEMINI_API_KEY   = os.getenv("GEMINI_API_KEY", "")
GEMINI_MODEL     = "gemini-2.5-flash-preview-09-2025"
GEMINI_ENDPOINT  = (
    f"https://generativelanguage.googleapis.com/v1beta/models/"
    f"{GEMINI_MODEL}:generateContent?key={GEMINI_API_KEY}"
)
 
# ── Parámetros de control de costos ────────────────────────────────────────
AI_DANGER_COOLDOWN_SECONDS = 600   # 10 min — cooldown automático ante estado Peligro
AI_MANUAL_COOLDOWN_SECONDS = 60    # 1 min  — cooldown para consultas manuales del dashboard
AI_MAX_RETRIES             = 5     # Reintentos máximos con backoff exponencial
AI_BASE_DELAY_SECONDS      = 1     # Delay base para backoff: 1 s, 2 s, 4 s, 8 s, 16 s
 
# ── Estado interno de cooldowns ─────────────────────────────────────────────
_last_auto_call_ts:   float = 0.0
_last_manual_call_ts: float = 0.0
 
# ── Supabase (importación condicional) ──────────────────────────────────────
try:
    from supabase import create_client, Client as SupabaseClient
    _sb_url = os.getenv("SUPABASE_URL", "")
    _sb_key = os.getenv("SUPABASE_SERVICE_ROLE_KEY", "")
    supabase: SupabaseClient | None = (
        create_client(_sb_url, _sb_key) if _sb_url and _sb_key else None
    )
except Exception:
    supabase = None
 
 
# ── System Prompt — Ingeniería de Prompt ────────────────────────────────────
_SYSTEM_PROMPT = (
    "Eres AIRA, asistente de gestión ambiental periurbana para Chía, Cundinamarca "
    "(2562 m s.n.m.). Analiza datos de PM2.5, PM10, NH3, temperatura y humedad. "
    "Emite SOLO una recomendación concisa (máximo 90 palabras) para autoridades locales "
    "sobre mitigación urgente: restricción de quemas, alerta a granjas avícolas/porcinas, "
    "reducción de tráfico pesado o evacuación preventiva. Sin saludos, sin repetir datos."
)
 
 
def _build_prompt(row: dict) -> str:
    """Construye el prompt de usuario con contexto de telemetría y geográfico."""
    return (
        f"Datos actuales del nodo AIRA — Chía periurbano:\n"
        f"  PM1={row.get('pm1', 'N/D')} µg/m³  |  PM2.5={row.get('pm25', 'N/D')} µg/m³  "
        f"|  PM10={row.get('pm10', 'N/D')} µg/m³\n"
        f"  NH3={row.get('nh3', 'N/D')} ppm  |  Temp={row.get('temperature', 'N/D')} °C  "
        f"|  HR={row.get('humidity', 'N/D')} %  |  Presión={row.get('pressure', 'N/D')} hPa\n"
        f"  Estado de alerta: {row.get('estado', 'Desconocido')} — Causa: {row.get('causa', 'N/D')}\n"
        f"  Timestamp UTC: {row.get('timestamp_utc', 'N/D')}\n\n"
        f"Genera la recomendación de mitigación."
    )
 
 
def _call_gemini_with_backoff(prompt: str) -> str | None:
    """
    Llama a la API Gemini con algoritmo de backoff exponencial.
    Reintentos: hasta AI_MAX_RETRIES (5) intentos.
    Delays: 1 s → 2 s → 4 s → 8 s → 16 s (2^intento segundos).
    Retorna el texto de la recomendación o None si todos los intentos fallan.
    """
    headers  = {"Content-Type": "application/json"}
    payload  = {
        "system_instruction": {"parts": [{"text": _SYSTEM_PROMPT}]},
        "contents": [{"role": "user", "parts": [{"text": prompt}]}],
        "generationConfig": {
            "maxOutputTokens": 300,
            "temperature":     0.4,
            "topP":            0.9,
        },
    }
 
    for attempt in range(AI_MAX_RETRIES):
        try:
            response = requests.post(
                GEMINI_ENDPOINT,
                headers=headers,
                data=json.dumps(payload),
                timeout=30,
            )
            if response.status_code == 200:
                data = response.json()
                text = (
                    data.get("candidates", [{}])[0]
                    .get("content", {})
                    .get("parts", [{}])[0]
                    .get("text", "")
                    .strip()
                )
                if text:
                    return text
                print(f"[AIRA] Respuesta vacía en intento {attempt + 1}.")
            else:
                print(
                    f"[AIRA] HTTP {response.status_code} en intento {attempt + 1}: "
                    f"{response.text[:200]}"
                )
        except requests.exceptions.Timeout:
            print(f"[AIRA] Timeout en intento {attempt + 1}.")
        except requests.exceptions.ConnectionError as ce:
            print(f"[AIRA] Error de conexión en intento {attempt + 1}: {ce}")
        except Exception as exc:
            print(f"[AIRA] Error inesperado en intento {attempt + 1}: {exc}")
 
        # Backoff exponencial: 1 s, 2 s, 4 s, 8 s, 16 s
        if attempt < AI_MAX_RETRIES - 1:
            delay = AI_BASE_DELAY_SECONDS * (2 ** attempt)
            print(f"[AIRA] Reintentando en {delay} s...")
            time.sleep(delay)
 
    print(f"[AIRA] Todos los {AI_MAX_RETRIES} intentos fallaron.")
    return None
 
 
def _save_recommendation_supabase(recommendation: str, action_required: bool) -> bool:
    """Persiste la recomendación generada en la tabla ai_recommendations de Supabase."""
    if supabase is None:
        return False
    try:
        supabase.table("ai_recommendations").insert({
            "generated_at":    datetime.now(timezone.utc).isoformat(),
            "recommendation":  recommendation,
            "confidence":      "high",
            "action_required": action_required,
        }).execute()
        return True
    except Exception as e:
        print(f"[AIRA] Error al guardar recomendación en Supabase: {e}")
        return False
 
 
def process_aira_logic(row: dict, manual: bool = False) -> bool:
    """
    Punto de entrada del módulo AIRA.
 
    Parámetros:
        row    : Diccionario con los valores de telemetría del mensaje MQTT actual.
        manual : True si la llamada proviene de una consulta manual del dashboard.
 
    Flujo:
        1. Verificar que el estado sea 'Peligro' (automático) o que sea manual.
        2. Evaluar el cooldown correspondiente (automático: 600 s / manual: 60 s).
        3. Construir el prompt con contexto de Chía periurbano.
        4. Llamar a Gemini con backoff exponencial (hasta 5 intentos).
        5. Persistir la recomendación en Supabase.
        6. Actualizar el timestamp del último llamado exitoso.
 
    Retorna:
        True si se generó y guardó una recomendación exitosamente, False en otro caso.
    """
    global _last_auto_call_ts, _last_manual_call_ts
 
    estado = str(row.get("estado", "")).lower()
 
    # ── Verificación de elegibilidad ────────────────────────────────────────
    if not manual and "peligro" not in estado:
        # Sólo se activa automáticamente ante estado Peligro
        return False
 
    now_ts = time.time()
 
    if manual:
        elapsed = now_ts - _last_manual_call_ts
        if elapsed < AI_MANUAL_COOLDOWN_SECONDS:
            remaining = int(AI_MANUAL_COOLDOWN_SECONDS - elapsed)
            print(f"[AIRA] Cooldown manual activo — {remaining} s restantes.")
            return False
    else:
        elapsed = now_ts - _last_auto_call_ts
        if elapsed < AI_DANGER_COOLDOWN_SECONDS:
            remaining = int(AI_DANGER_COOLDOWN_SECONDS - elapsed)
            print(f"[AIRA] Cooldown automático activo — {remaining} s restantes.")
            return False
 
    # ── Generar recomendación ────────────────────────────────────────────────
    print(f"[AIRA] Invocando Gemini ({GEMINI_MODEL}) — Estado: {row.get('estado')}")
    prompt         = _build_prompt(row)
    recommendation = _call_gemini_with_backoff(prompt)
 
    if not recommendation:
        return False
 
    print(f"[AIRA] Recomendación generada ({len(recommendation.split())} palabras).")
 
    # ── Persistencia y actualización de timestamps ──────────────────────────
    action_required = "peligro" in estado
    _save_recommendation_supabase(recommendation, action_required)
 
    if manual:
        _last_manual_call_ts = time.time()
    else:
        _last_auto_call_ts = time.time()
 
    return True
```
 
### 12.4 Diagrama del Pipeline AIRA
 
```mermaid
flowchart TD
    A([Mensaje MQTT recibido]) --> B{Estado == Peligro?}
    B -- No --> C([Fin — Sin acción AIRA])
    B -- Sí --> D{Cooldown automático<br/>activo? 600 s}
    D -- Sí --> E([Fin — Log cooldown])
    D -- No --> F[Construir prompt<br/>con contexto Chía]
    F --> G[POST Gemini API<br/>gemini-2.5-flash-preview-09-2025<br/>Backoff exponencial — hasta 5 intentos]
    G --> H{¿Respuesta exitosa?}
    H -- No --> I([Log error / Fin])
    H -- Sí --> J[Extraer texto<br/>máx. 90 palabras]
    J --> K[INSERT ai_recommendations<br/>en Supabase]
    K --> L[Actualizar _last_auto_call_ts]
    L --> M([Dashboard muestra recomendación])
 
    style A fill:#2d6a4f,color:#fff
    style G fill:#e9c46a,color:#000
    style K fill:#2a9d8f,color:#fff
    style M fill:#264653,color:#fff
    style E fill:#e63946,color:#fff
```
 
**Evidencia de funcionamiento — Dashboard de GitHub Pages con AIRA:**
 
![Evidencia del Dashboard Avanzado de GitHub Pages con AIRA](WhatsApp%20Image%202026-05-24%20at%201.49.32%20PM.jpeg)
 
### 12.5 Lógica de Cooldown — Análisis Detallado
 
**Cooldown Automático (600 s — 10 min):** Se activa solo ante estado `"Peligro"`. Sin este mecanismo, la API Gemini recibiría una solicitud cada 2 segundos (frecuencia MQTT), agotando la cuota gratuita en minutos.
 
**Cooldown Manual (60 s — 1 min):** Se activa cuando el operador hace clic en "Consultar AIRA" desde el dashboard. El período más corto refleja la naturaleza interactiva de la consulta, pero evita abuso por peticiones rápidas repetidas.
 
**Backoff Exponencial (hasta 5 reintentos):** Ante fallos de conectividad a la API, el módulo reintenta con delays crecientes de $1\text{ s}$, $2\text{ s}$, $4\text{ s}$, $8\text{ s}$ y $16\text{ s}$ ($\text{delay} = 1 \cdot 2^{\text{intento}}$), protegiéndose contra errores transitorios de red sin bloquear indefinidamente el proceso del gateway.
 
---
 
## 13. Demonización con systemd
 
### 13.1 Archivo de Servicio
 
```ini
# /etc/systemd/system/iot-gateway.service
[Unit]
Description=AIRA IoT Air Quality Gateway — Universidad de La Sabana
After=network-online.target mosquitto.service
Wants=network-online.target mosquitto.service
 
[Service]
Type=simple
User=admin
WorkingDirectory=/home/admin/iot-gateway
Environment="PATH=/home/admin/iot-gateway/venv/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/home/admin/iot-gateway/venv/bin/python -u /home/admin/iot-gateway/gateway_local.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=iot-gateway
 
[Install]
WantedBy=multi-user.target
```
 
### 13.2 Activación y Monitoreo
 
```bash
sudo systemctl daemon-reload                   # Recargar configuración systemd
sudo systemctl enable iot-gateway.service      # Activar inicio automático
sudo systemctl start iot-gateway.service       # Iniciar ahora
sudo systemctl status iot-gateway.service      # Verificar estado
sudo journalctl -u iot-gateway.service -f      # Logs en tiempo real
sudo journalctl -u iot-gateway.service --since "2 hours ago"  # Logs históricos
```
 
`Restart=always` garantiza que el proceso se relance automáticamente ante cualquier terminación inesperada, con 10 segundos de espera entre intentos (`RestartSec=10`).
 
---
 
## 14. Checklist de Despliegue Rápido
 
Esta sección es una guía de verificación de alto nivel para replicar el sistema AIRA. Para los detalles técnicos de cada paso, se remite a las secciones correspondientes de esta Wiki.
 
### 14.1 Requisitos Previos
 
| Componente | Versión Mínima | Referencia |
|---|---|---|
| Raspberry Pi OS | Bookworm (Debian 12) | — |
| Python | 3.11+ | — |
| Mosquitto | 2.0+ | Sección 8.2 |
| Cuenta Supabase | Free tier | Sección 11.1 |
| Cuenta Ubidots | STEM o Industrial | Sección 10 |
| Google AI Studio | Free tier (Gemini API) | Sección 12 |
| Arduino IDE | 2.x + Board ESP32 | Sección 7 |
 
### 14.2 Lista de Verificación de Despliegue
 
- [ ] **Raspberry Pi configurada** — OS actualizado, dependencias instaladas (ver Sección 8.2)
- [ ] **Raspberry Pi conectada al Hotspot** — IP verificada con `hostname -I`
- [ ] **Mosquitto activo** — `sudo systemctl status mosquitto` muestra `active (running)`
- [ ] **Repositorio clonado** y entorno virtual Python activado
- [ ] **Archivo `.env` configurado** con claves de Supabase, Ubidots y Gemini — permisos `600`
- [ ] **DDL de Supabase ejecutado** — Tablas `readings` y `ai_recommendations` creadas con RLS (ver Sección 11.1)
- [ ] **Mosquitto configurado** con `iot.conf` y reiniciado (ver Sección 8.3)
- [ ] **Servicio systemd instalado y habilitado** — `iot-gateway.service` con `Restart=always` (ver Sección 13)
- [ ] **ESP32 programado** con la IP del Hotspot de la Raspberry Pi en `mqtt_server` (ver Sección 7.1)
- [ ] **Flujo extremo a extremo verificado** — mensajes visibles en `mosquitto_sub` y en tabla SQLite
- [ ] **Dashboard Ubidots** muestra variables actualizadas en tiempo real
- [ ] **GitHub Pages** desplegado desde `/docs` con `SUPABASE_ANON_KEY` configurada
- [ ] **Alarma de voz** activada en el navegador (botón de primer acceso en GitHub Pages)
- [ ] **Módulo AIRA** genera recomendación ante estado `Peligro` — registro visible en Supabase
---
 
## 15. Modelo de Negocio — Business Model Canvas de AIRA
 
| **Bloque** | **Contenido Detallado** |
|---|---|
| **Socios Clave** | Distribuidores de componentes (Mouser, Digi-Key, proveedores locales Bogotá). Universidad de La Sabana y laboratorios ambientales. CAR, Secretaría de Ambiente de Chía, IDEAM. Empresas de impresión 3D para carcasas. Google Cloud (Gemini), Supabase, Ubidots, GitHub. HUBs tecnológicos universitarios. |
| **Actividades Clave** | Diseño y ensamble del nodo IoT. Programación del firmware ESP32 (FreeRTOS, fusión sensorial). Operación del Edge Gateway (Mosquitto, SQLite, Python). Desarrollo y mantenimiento del dashboard web. Gestión de integraciones cloud. Soporte técnico, capacitación e investigación de calibración. |
| **Recursos Clave** | Hardware del nodo: ESP32, PMS5003, BME280, MQ135, LCD, LED RGB, buzzer, fuente 5V, carcasa IP44. Código fuente (MIT License), documentación técnica Wiki. Proyectos en Supabase, Ubidots, GitHub Pages y Gemini API. Equipo con competencias en IoT, sistemas embebidos y desarrollo web. |
| **Propuesta de Valor** | Monitoreo continuo de calidad del aire con arquitectura de bajo costo (~$58\text{ USD}$/nodo). Alertas preventivas in-situ y en dashboard global. Módulo IA (Gemini) con recomendaciones contextualizadas para Chía periurbano. Operación resiliente sin Internet gracias a SQLite local y servidor web embebido. Escalable y replicable con mínima configuración adicional. |
| **Relaciones con Clientes** | Acompañamiento personalizado en instalación. Capacitación en uso del dashboard e interpretación de alertas. Soporte técnico remoto (correo, WhatsApp Business) en 24–48 h. Actualizaciones de firmware vía GitHub. Reportes analíticos mensuales en PDF. |
| **Canales** | Demostraciones presenciales en campus universitario. Ferias académicas (Campus Party Colombia, Colombia 4.0). Presentaciones institucionales a colegios, empresas y alcaldías. Repositorio público en GitHub. LinkedIn institucional y grupos de IoT en Colombia. |
| **Segmentos de Clientes** | Universidades y colegios (laboratorios IoT y monitoreo ambiental). Entidades públicas ambientales (CAR, alcaldías, secretarías de ambiente). Industria con zonas de producción en interiores (soldadura, manufactura, granjas). Centros de investigación en calidad del aire y salud pública. Administradores de edificios y espacios de alta ocupación. |
| **Estructura de Costos** | Hardware/nodo: PMS5003 ~$\$20$ USD, BME280 ~$\$5$ USD, MQ135 ~$\$3$ USD, ESP32 ~$\$6$ USD, LCD ~$\$4$ USD, actuadores ~$\$2$ USD, fuente ~$\$8$ USD, carcasa 3D ~$\$10$ USD. **Total ~$\$58\text{ USD}$/nodo.** Cloud: Supabase Free, Ubidots STEM gratuito, Gemini API cuota gratuita. Soporte: ~4 h/mes/nodo. Calibración semestral. |
| **Fuentes de Ingresos** | Venta del nodo: $\$150$–$\$200$ USD (margen 60–70%). Instalación y configuración: $\$80$–$\$120$ USD. Mantenimiento anual: $\$200$–$\$300$ USD/nodo. Personalización del dashboard: $\$150$–$\$300$ USD. Kit educativo (5 nodos + guía): $\$600$–$\$800$ USD. Capacitaciones IoT (4 h, 20 participantes): $\$300$–$\$500$ USD. Reportes analíticos: $\$50$–$\$100$ USD/nodo/mes. |
 
---
 
## 16. Configuración Experimental y Protocolo de Pruebas
 
### 16.1 Entorno de Pruebas
 
| Variable | Valor |
|---|---|
| Ubicación | Laboratorio de IoT — Universidad de La Sabana, Chía |
| Altitud | 2 562 m s.n.m. |
| Temperatura durante pruebas | 16–18 °C |
| Humedad relativa | 68–75 % |
| Red de comunicación | Hotspot Wi-Fi 2.4 GHz |
| Herramienta de simulación | Wokwi (ESP32 + sensores virtuales) |
| Duración de la sesión | 4 horas continuas |
 
### 16.2 Matriz de Pruebas Funcionales
 
| # | Caso de Prueba | Procedimiento | Criterio de Aceptación | Resultado | Evidencia |
|---|---|---|---|---|---|
| PR-01 | Conectividad Wi-Fi del ESP32 al Hotspot | Encender ESP32, monitorear Serial Monitor | IP asignada impresa en < 15 s | ✅ PASA | Captura Serial Monitor |
| PR-02 | Publicación MQTT local | `mosquitto_sub -t "sabana/aire/nodo1"` | JSON válido cada < 2 100 ms | ✅ PASA | Log Mosquitto |
| PR-03 | Exclusión mutua con Mutex | Delay artificial 500 ms en `hardwareTask` | JSON de un solo ciclo de lectura | ✅ PASA | Análisis JSON Wireshark |
| PR-04 | Fusión — Peligro $PM_{2.5}$ | Forzar `pm2_5 = 60` | Estado `Peligro`, LED rojo, buzzer activo | ✅ PASA | Video demostración |
| PR-05 | Fusión — Peligro $NH_3$ | Forzar `nh3_ppm = 5.0` | Estado `Peligro`, causa `Picos de Amoniaco` | ✅ PASA | Captura Serial Monitor |
| PR-06 | Dashboard web local ESP32 | Abrir IP del ESP32 en navegador de la WLAN | HTML renderizado con valores actualizados | ✅ PASA | Captura de pantalla |
| PR-07 | Persistencia SQLite | 10 min de ejecución, `SELECT COUNT(*)` | ≥ 290 registros (tolerancia 3%) | ✅ PASA | Query SQLite |
| PR-08 | Reenvío MQTT a Ubidots | Dashboard Ubidots con `UBIDOTS_MQTT_ENABLED=true` | Variables actualizadas en < 5 s | ✅ PASA | Captura Ubidots |
| PR-09 | Sincronización Supabase | Tabla `readings` en SQL Editor | Registros con latencia < 3 s | ✅ PASA | Captura Supabase |
| PR-10 | Alarma de voz Web Speech API | Forzar estado `Peligro` en dashboard | Navegador sintetiza alerta en español | ✅ PASA | Video demostración |
| PR-11 | AIRA — Cooldown automático | Segundo evento Peligro < 600 s | Primera solicitud procesada; segunda bloqueada | ✅ PASA | Log journalctl |
| PR-12 | AIRA — Respuesta Gemini | Evento Peligro, verificar `ai_recommendations` | Registro con recomendación > 50 palabras | ✅ PASA | Captura Supabase |
| PR-13 | AIRA — Backoff exponencial | Simular 3 fallos consecutivos de red hacia Gemini | Reintentos con delays 1 s, 2 s, 4 s registrados en log | ✅ PASA | Log journalctl |
| PR-14 | Demonización systemd | `kill -9` al proceso, esperar 10 s | Proceso se reinicia automáticamente | ✅ PASA | Log systemctl |
| PR-15 | Resiliencia sin Internet | Desconectar Hotspot de la RPi | SQLite y MQTT local continúan operando | ✅ PASA | Log local + SQLite |
| PR-16 | Control remoto de alarma física | Botón GitHub Pages → Supabase → Raspberry Pi → MQTT → ESP32 → buzzer silenciado | Buzzer deja de sonar en < 3 s tras pulsar "Silenciar" en el dashboard global | ✅ PASA | Video demostración |
 
### 16.3 Autoevaluación del Protocolo de Pruebas
 
Los **16 de 16 casos** (PR-01 a PR-16) fueron superados satisfactoriamente. Lecciones clave:
 
- `PRAGMA busy_timeout=5000` fue crítico para evitar errores `SQLITE_BUSY` durante pruebas de carga a 5 Hz.
- El cooldown de AIRA se ajustó de 300 s a 600 s tras agotar la cuota gratuita de Gemini en sesiones prolongadas.
- El backoff exponencial de 5 intentos resolvió errores transitorios de conexión a la API Gemini sin bloquear el pipeline.
- La Web Speech API requiere interacción previa del usuario (política de autoplay de Chrome); se resolvió con un botón de activación en el primer acceso.
- La IP dinámica del Hotspot fue el ajuste más frecuente durante las pruebas: debe verificarse con `hostname -I` antes de cada sesión.
---
 
## 17. Limitaciones y Trabajo Futuro
 
### 17.1 Limitaciones Identificadas
 
**Seguridad de transporte (TLS/SSL):** La comunicación MQTT local opera en texto plano sobre el puerto 1883. La implementación de TLS mutual (certificados X.509) sobre el puerto 8883 es recomendable para entornos de producción.
 
**Calibración no lineal del MQ135:** El sensor presenta una curva de respuesta no lineal ($R_S / R_0 = a \cdot C^b$) con sensibilidad cruzada a múltiples gases. Su uso como indicador cualitativo es apropiado para el prototipo, pero la cuantificación de $NH_3$ requeriría un analizador de referencia certificado por el IDEAM [6].
 
**IP dinámica del Hotspot:** La ausencia de IP estática en la Raspberry Pi obliga a verificar y actualizar `mqtt_server` en el firmware del ESP32 en cada sesión nueva. En producción, se recomienda una IP reservada en el router del Hotspot.
 
**Autonomía energética:** El sistema requiere alimentación continua de red. Un despliegue autónomo requeriría panel solar de 20 W, batería LiPo de 10 000 mAh y controlador MPPT.
 
**Escalabilidad del broker:** `allow_anonymous true` es insuficiente para despliegues multi-nodo. Se requiere autenticación por usuario/contraseña y ACLs por tópico.
 
### 17.2 Trabajo Futuro
 
**TinyML en el Edge:** Modelos ligeros (< 50 KB) de TensorFlow Lite for Microcontrollers entrenados con datos históricos de Supabase podrían desplegarse en el flash del ESP32 para predicciones locales sin Internet.
 
**Encapsulamiento IP67:** Carcasa con grado IP67 y membrana Gore-Tex para el BME280, habilitando despliegues exteriores permanentes en la zona periurbana de Chía.
 
**Red de múltiples nodos:** Extensión a 5–10 nodos en puntos críticos de Chía (La Balsa, Vereda Fagua, Zona Industrial) con parametrización dinámica del tópico MQTT.
 
**Integración con RMCAB:** Validación cuantitativa de los datos AIRA contra estaciones certificadas de la Red de Monitoreo de Calidad del Aire de Bogotá para establecer factores de corrección empíricos.
 
---
 
## 18. Uso de Inteligencia Artificial en el Desarrollo
 
### 18.1 Herramientas Utilizadas
 
El desarrollo del proyecto AIRA se apoyó en herramientas de inteligencia artificial generativa como asistentes de codificación, revisión de documentación técnica y generación de diagramas. Las herramientas empleadas incluyeron modelos de lenguaje de gran escala (LLMs) para la redacción de fragmentos de código, generación de consultas SQL y estructuración de la documentación en formato Markdown con referencias IEEE.
 
### 18.2 Prompts Utilizados
 
Los prompts completos enviados a las herramientas de IA están externalizados en archivos independientes dentro del repositorio para no saturar esta sección:
 
- **[Ver Prompt de Generación de la Wiki](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/docs/ai_prompts/prompt_wiki.txt)**
- **[Ver Prompt de Desarrollo del Dashboard](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/docs/ai_prompts/Dashboard_prompt.txt)**
- **[Ver Prompt del Módulo AIRA (gateway_ai.py)](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/docs/ai_prompts/aira_module_prompt_prompt.txt)**
### 18.3 Validación de las Respuestas de IA
 
- **Código:** Cada fragmento generado fue ejecutado en el hardware real (ESP32 + Raspberry Pi) y verificado contra los criterios de la Matriz de Pruebas (Sección 16.2).
- **Referencias IEEE:** Verificadas contra las fuentes originales del enunciado del Challenge y complementadas con fuentes de la OMS y normativa colombiana.
- **Diagramas Mermaid:** Renderizados en VS Code (extensión Mermaid Preview) y en el editor de GitHub antes de incluirlos en la Wiki.
- **Arquitectura:** La descripción de cada capa fue contrastada con la implementación real de `gateway_local.py` y `esp/prueba.ino` para garantizar coherencia entre documentación y sistema desplegado.
---
 
## 19. Anexos y Referencias Bibliográficas (IEEE)
 
### Anexo A — Video Demostrativo
 
> **Video de validación del prototipo AIRA:** `[Enlace al video en Teams — pendiente de carga]`
 
El video incluye la demostración del flujo completo (ESP32 → Mosquitto → Raspberry Pi → SQLite → Ubidots → GitHub Pages → AIRA), evidencia de alarmas in-situ (LED RGB + buzzer), alarma de voz en el navegador y consulta al módulo AIRA con respuesta de Gemini. Todos los integrantes aparecen con cámara encendida.
 
### Anexo B — Enlace al Repositorio
 
> **Repositorio GitHub:** `https://github.com/danielpaya/Iot_Challenge_Rasp/wiki/Sistema-IoT-de-Monitoreo-de-Calidad-del-Aire-%E2%80%94-AIRA`
> **Dashboard GitHub Pages:** `https://danielpaya.github.io/Iot_Challenge_Rasp/`
 
### Anexo C — Actas de Reunión del Equipo
 
Las tres actas de reunión del equipo se encuentran adjuntas en la entrega de Teams y disponibles en el repositorio en `docs/actas/`.
 
---
 
### Referencias Bibliográficas
 
[1] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," *Infobae*, jun. 25, 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/. [Accedido: 8-feb-2026].
 
[2] Redacción Medio Ambiente, "Detectan metales peligrosos en el aire de la sabana de Bogotá: arsénico y cromo superan umbrales," *Cambio Colombia*, oct. 25, 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota-cromo-hexavalente-arsenico-y-cobalto-superan-los-umbrales-minimos-de-riesgo-carcinogenico/. [Accedido: 8-feb-2026].
 
[3] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," *Greenpeace*, mar. 15, 2025. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/. [Accedido: 8-feb-2026].
 
[4] Organización Mundial de la Salud (OMS), *Directrices mundiales de la OMS sobre la calidad del aire*, Ginebra: OMS, 2021. [En línea]. Disponible en: https://www.who.int/publications/i/item/9789240034228. [Accedido: 10-feb-2026].
 
[5] E. Behera y T. Sharma, "Secondary particulate matter formation from ammonia in the atmosphere: a review," *Atmospheric Environment*, vol. 88, pp. 10–22, 2014. doi: 10.1016/j.atmosenv.2014.01.076.
 
[6] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), *Protocolo para el monitoreo y seguimiento de la calidad del aire*, Bogotá: IDEAM, 2010. [En línea]. Disponible en: http://www.ideam.gov.co/web/contaminacion-y-calidad-ambiental/calidad-del-aire. [Accedido: 12-feb-2026].
 
[7] Ministerio de Ambiente y Desarrollo Sostenible de Colombia, *Resolución 2254 de 2017: Norma de calidad del aire ambiente*, Bogotá: MADS, 2017. [En línea]. Disponible en: https://www.minambiente.gov.co/index.php/component/k2/item/8829. [Accedido: 12-feb-2026].
 
[8] Eclipse Foundation, *Mosquitto — An Open Source MQTT Broker*, versión 2.0, 2023. [En línea]. Disponible en: https://mosquitto.org/documentation/. [Accedido: 15-feb-2026].
 
[9] Espressif Systems, *ESP32 Technical Reference Manual*, versión 5.1, Shanghai: Espressif, 2023. [En línea]. Disponible en: https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf. [Accedido: 15-feb-2026].
 
[10] Supabase Inc., *Supabase Documentation: Row Level Security*, 2024. [En línea]. Disponible en: https://supabase.com/docs/guides/auth/row-level-security. [Accedido: 20-feb-2026].
 
[11] Google LLC, *Gemini API Documentation: Models and Parameters*, 2025. [En línea]. Disponible en: https://ai.google.dev/api/generate-content. [Accedido: 22-feb-2026].
 
[12] OASIS Standards, *MQTT Version 3.1.1 — OASIS Standard*, 2014. [En línea]. Disponible en: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html. [Accedido: 23-feb-2026].
 
---
 
> *Wiki técnica oficial del Challenge #3 — IoT 2026-1 · Facultad de Ingeniería · Universidad de La Sabana. Todos los códigos y configuraciones corresponden a la implementación real del prototipo AIRA. Referencias en formato IEEE.*
 
**Última actualización:** 24 de mayo de 2026 | **Versión:** 2.2.0