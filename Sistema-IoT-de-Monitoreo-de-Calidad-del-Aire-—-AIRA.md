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
| R-01 | Emplear un microcontrolador y una Raspberry Pi como Gateway IoT | ESP32 + Raspberry Pi | La ESP32 actúa como nodo sensor y la Raspberry Pi como Gateway local encargado de recibir, almacenar y reenviar la telemetría | Implementado |
| R-02 | Medición y transmisión desde una tarea diferente al hilo principal | ESP32 + FreeRTOS | Lectura de sensores y control de actuadores en `hardwareTask`, creada con `xTaskCreatePinnedToCore()` y protegida con `dataMutex` | Implementado |
| R-03 | Medición de variables ambientales | Sensores conectados a ESP32 | Lectura de PM1, PM2.5, PM10, NH3 estimado, temperatura, humedad y presión; empaquetado posterior en JSON | Implementado |
| R-04 | Notificación in situ ante condiciones críticas | LED RGB + buzzer + LCD | Activación local de alerta física según estado ambiental `Normal`, `Precaucion` o `Peligro`; visualización en LCD 16x2 | Implementado |
| R-05 | Tablero de control local en el dispositivo IoT | Servidor web embebido en ESP32 | Dashboard local servido por la ESP32 mediante HTTP en puerto 80, con lectura de variables y control local de alarma | Implementado |
| R-06 | Comunicación MQTT entre dispositivo IoT y Gateway | ESP32 + Mosquitto en Raspberry Pi | La ESP32 publica telemetría en el tópico `sabana/aire/nodo1` usando `PubSubClient`; Mosquitto recibe en la Raspberry Pi | Implementado |
| R-07 | Broker MQTT local recomendado | Eclipse Mosquitto | Broker Mosquitto instalado y configurado en Raspberry Pi con listener en puerto `1883` para recibir mensajes desde la ESP32 | Implementado |
| R-08 | Almacenamiento local antes de enviar a nube | SQLite en Raspberry Pi | Base de datos `air_quality.db`, tabla `readings`, uso de PRAGMA WAL y `busy_timeout` para persistencia local resiliente | Implementado |
| R-09 | Gateway IoT con procesamiento intermedio | `gateway_local.py` en Raspberry Pi | Script Python que recibe MQTT local, normaliza datos, guarda en SQLite, sincroniza con Supabase y publica a Ubidots | Implementado |
| R-10 | Comunicación MQTT entre Gateway y plataforma IoT cloud | Raspberry Pi + Ubidots | Publicación MQTT desde la Raspberry hacia `industrial.api.ubidots.com:1883`, tópico `/v1.6/devices/aira-chia-nodo1` | Implementado |
| R-11 | Plataforma IoT cloud para telemetría | Ubidots | Dashboard Ubidots con variables `pm1`, `pm25`, `pm10`, `nh3`, `temperature`, `humidity`, `pressure`, `estado_code` y `muted` | Implementado |
| R-12 | Dashboard global accesible desde la web | GitHub Pages + Supabase | Dashboard global publicado en GitHub Pages, alimentado desde Supabase para consulta histórica, filtros, gráficas y estado de alarma | Implementado |
| R-13 | Persistencia cloud complementaria | Supabase | Tabla `readings` para histórico de lecturas, tabla `ai_recommendations` para recomendaciones AIRA y tabla `alarm_commands` para comandos remotos | Implementado |
| R-14 | Acceso controlado y protección de credenciales | Supabase RLS + variables de entorno | Uso de RLS en Supabase; el frontend usa publishable/anon key y la Raspberry conserva claves privadas en `.env` con permisos restringidos | Implementado |
| R-15 | Módulo de inteligencia artificial para recomendaciones | AIRA + Gemini API | AIRA genera recomendaciones ambientales desde la Raspberry usando Gemini API; se activa ante estado `Peligro` o solicitud manual, con cooldown para controlar tokens | Implementado |
| R-16 | Control de consumo de IA | AIRA en Raspberry Pi | Cooldown automático de 600 s ante peligro y cooldown manual de 60 s para evitar llamadas innecesarias a Gemini API | Implementado |
| R-17 | Control remoto de alarma física desde dashboard global | GitHub Pages + Supabase + Raspberry + MQTT + ESP32 | Flujo `GitHub Pages → Supabase alarm_commands → Raspberry → MQTT sabana/aire/nodo1/cmd → ESP32`; comando JSON explícito `set_alarm_mute` con `muted=true/false` | Implementado |
| R-18 | Sincronización del estado de alarma entre dashboard local y global | ESP32 + Supabase + GitHub Pages | La ESP32 confirma el estado físico publicando el campo `muted`; el dashboard global no asume el cambio hasta recibir la lectura confirmada | Implementado |
| R-19 | Ejecución automática del Gateway al iniciar la Raspberry | systemd | Servicio `iot-gateway.service` ejecuta `gateway_local.py` automáticamente con reinicio ante fallos mediante `Restart=always` | Implementado |
| R-20 | Validación funcional del sistema extremo a extremo | Pruebas MQTT, SQLite, Supabase, Ubidots, AIRA y alarma | Pruebas de publicación MQTT local, persistencia SQLite, telemetría Ubidots, dashboard GitHub Pages, AIRA y control remoto de alarma | Implementado |
| R-21 | Wiki técnica y documentación del proyecto | GitHub Wiki / Markdown | Documentación técnica con arquitectura, comandos, configuración, código relevante, pruebas, evidencias, limitaciones, uso de IA y referencias | Implementado |
| R-22 | Video demostrativo máximo 5 minutos | Video de entrega | Demostración del flujo completo: ESP32 → Raspberry → SQLite → Ubidots → Supabase/GitHub Pages → AIRA → control remoto de alarma | En producción |
 
---
 
## 5. Arquitectura General
 
## 5. Arquitectura General

### 5.1 Descripción de Capas

La arquitectura de AIRA se organiza en cuatro capas lógicas: percepción, gateway, nube y aplicación inteligente. El sistema maneja dos tipos de flujo:

- **Flujo ascendente de telemetría:** sensores → ESP32 → Raspberry Pi → SQLite / Ubidots / Supabase.
- **Flujo descendente de control remoto:** GitHub Pages → Supabase → Raspberry Pi → MQTT local → ESP32.

Esta separación permite que la telemetría crítica se transmita por MQTT hacia Ubidots, mientras que Supabase se usa como motor complementario para dashboard avanzado, histórico, recomendaciones de AIRA y comandos remotos.

**Capa 0 — Percepción y Actuación Local, ESP32:**  
La ESP32 es el nodo físico del sistema. Lee las variables ambientales mediante los sensores conectados: material particulado `PM1`, `PM2.5`, `PM10`, gas estimado `NH3`, temperatura, humedad y presión. Además, ejecuta la lógica local de alerta mediante LED RGB, buzzer y LCD. El firmware mantiene el estado ambiental como `Normal`, `Precaucion` o `Peligro`, y publica cada lectura en formato JSON hacia el broker MQTT local. También recibe comandos descendentes para silenciar o reactivar la alarma física mediante el campo `muted`.

**Capa 1 — Gateway IoT en Raspberry Pi:**  
La Raspberry Pi funciona como gateway local. En esta capa se ejecutan Mosquitto, SQLite y el script `gateway_local.py`. Mosquitto recibe los mensajes MQTT publicados por la ESP32 en el tópico `sabana/aire/nodo1`. Luego, `gateway_local.py` procesa cada lectura, la normaliza, la guarda en SQLite, la sincroniza con Supabase, la publica hacia Ubidots por MQTT cloud y ejecuta la lógica de AIRA cuando corresponde. Esta capa también procesa comandos remotos almacenados en Supabase y los reenvía a la ESP32 por el tópico `sabana/aire/nodo1/cmd`.

**Capa 2 — Nube IoT y Persistencia Complementaria:**  
Ubidots es la plataforma IoT cloud principal del proyecto porque recibe telemetría desde la Raspberry mediante MQTT. Allí se visualizan variables como `pm1`, `pm25`, `pm10`, `nh3`, `temperature`, `humidity`, `pressure`, `estado_code` y `muted`.

Supabase cumple un rol complementario. No reemplaza a Ubidots ni actúa como broker MQTT. Su función es almacenar el histórico de lecturas para el dashboard global, guardar recomendaciones de AIRA y recibir comandos remotos desde GitHub Pages mediante tablas como `readings`, `ai_recommendations` y `alarm_commands`.

**Capa 3 — Aplicación Global e Inteligencia Artificial:**  
El dashboard global se publica en GitHub Pages y consulta Supabase para mostrar lecturas recientes, históricos, filtros, gráficas, estado ambiental, alarmas de voz y recomendaciones de AIRA.  
AIRA se ejecuta desde la Raspberry Pi usando Gemini API. No se llama directamente desde el navegador, para proteger la API key. Su función es generar recomendaciones ambientales cuando el sistema entra en estado `Peligro` o cuando el usuario solicita una recomendación manual. AIRA recomienda acciones, pero no controla directamente los actuadores físicos. El control de la alarma física se realiza mediante comandos explícitos enviados desde el dashboard global hacia la ESP32.

---

### 5.2 Diagrama de Topología de Red Híbrida

```mermaid
graph TD
    subgraph L0["Capa 0 — Nodo IoT ESP32"]
        S1["Sensor PMS5003<br/>PM1 / PM2.5 / PM10"] -->|"UART"| ESP32["ESP32<br/>Firmware Arduino + FreeRTOS"]
        S2["Sensor BME280<br/>Temperatura / Humedad / Presión"] -->|"I2C"| ESP32
        S3["Sensor MQ135<br/>NH3 estimado / carga gaseosa"] -->|"ADC GPIO34"| ESP32

        ESP32 -->|"GPIO"| LED["LED RGB<br/>Estado visual"]
        ESP32 -->|"GPIO"| BUZZ["Buzzer<br/>Alarma física"]
        ESP32 -->|"I2C"| LCD["LCD 16x2<br/>Visualización local"]
        ESP32 -->|"HTTP puerto 80"| WEB_LOCAL["Dashboard local ESP32"]
    end

    subgraph WLAN["Red WLAN / Hotspot 2.4 GHz"]
        ESP32 -->|"MQTT publish<br/>sabana/aire/nodo1"| MOSQ["Broker Mosquitto<br/>Raspberry Pi"]
        MOSQ -->|"MQTT command<br/>sabana/aire/nodo1/cmd"| ESP32
    end

    subgraph L1["Capa 1 — Edge Gateway Raspberry Pi"]
        MOSQ --> GW["gateway_local.py<br/>Orquestador del Gateway"]

        GW -->|"INSERT local"| SQLITE["SQLite<br/>air_quality.db"]
        GW -->|"MQTT cloud<br/>/v1.6/devices/aira-chia-nodo1"| UBIDOTS["Ubidots Cloud<br/>Plataforma IoT MQTT"]
        GW -->|"REST / Python Client"| SUPABASE["Supabase<br/>PostgreSQL + API REST"]
        GW -->|"Gemini API<br/>solo si hay Peligro o solicitud manual"| AIRA["AIRA<br/>Recomendaciones con Gemini"]
    end

    subgraph L2["Capa 2 — Cloud y Aplicación Global"]
        UBIDOTS -->|"Widgets IoT<br/>telemetría e históricos"| UBI_DASH["Dashboard Ubidots"]

        SUPABASE -->|"readings"| GH["GitHub Pages<br/>Dashboard Global"]
        SUPABASE -->|"ai_recommendations"| GH
        GH -->|"INSERT command"| SUPABASE_CMD["Tabla alarm_commands"]
        SUPABASE_CMD -->|"Comando pendiente"| GW

        AIRA -->|"Guarda recomendación"| SUPABASE
        GH -->|"Web Speech API"| VOZ["Alarma de voz<br/>Navegador"]
    end

    subgraph CMD["Flujo descendente de control remoto"]
        GH -. "Usuario presiona silenciar/reactivar" .-> SUPABASE_CMD
        SUPABASE_CMD -. "Raspberry lee comando pendiente" .-> GW
        GW -. "Publica JSON MQTT" .-> MOSQ
        MOSQ -. "Entrega comando a ESP32" .-> ESP32
        ESP32 -. "Confirma estado publicando muted" .-> MOSQ
    end

    style ESP32 fill:#2d6a4f,color:#fff
    style MOSQ fill:#1d3557,color:#fff
    style GW fill:#457b9d,color:#fff
    style SQLITE fill:#6c757d,color:#fff
    style UBIDOTS fill:#e63946,color:#fff
    style SUPABASE fill:#2a9d8f,color:#fff
    style GH fill:#264653,color:#fff
    style AIRA fill:#e9c46a,color:#000
    style SUPABASE_CMD fill:#f4a261,color:#000
    style VOZ fill:#8338ec,color:#fff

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

La ESP32 no solo publica telemetría hacia la Raspberry Pi, sino que también escucha comandos descendentes enviados desde el dashboard global. Para esto se utiliza un segundo tópico MQTT local:

```text
sabana/aire/nodo1/cmd
```

El flujo completo de control remoto es:

```text
GitHub Pages → Supabase alarm_commands → Raspberry Pi → MQTT local → ESP32 → buzzerMuted
```

El dashboard global no se comunica directamente con la ESP32. En su lugar, inserta una solicitud en la tabla `alarm_commands` de Supabase. Luego, la Raspberry Pi detecta el comando pendiente y lo publica por MQTT local hacia la ESP32.

A diferencia de un comando tipo `toggle`, el sistema utiliza un comando explícito con estado booleano. Esto evita desincronización entre la interfaz web y el estado real del hardware.

Comandos válidos:

```json
{"command":"set_alarm_mute","muted":true}
```

```json
{"command":"set_alarm_mute","muted":false}
```

En el firmware de la ESP32, el callback MQTT procesa el mensaje recibido y actualiza la variable global `buzzerMuted` bajo protección del Mutex `dataMutex`.

```cpp
// Tópico de comandos descendentes desde la Raspberry hacia la ESP32
const char* mqtt_cmd_topic = "sabana/aire/nodo1/cmd";

// Callback de recepción de comandos MQTT
void onMqttMessage(char* topic, byte* payload, unsigned int length) {
  String message = "";

  for (unsigned int i = 0; i < length; i++) {
    message += (char)payload[i];
  }

  Serial.print("Comando MQTT recibido en ");
  Serial.print(topic);
  Serial.print(": ");
  Serial.println(message);

  // Normalizar el JSON recibido para evitar fallos por espacios o saltos de línea
  message.replace(" ", "");
  message.replace("\n", "");
  message.replace("\r", "");
  message.replace("\t", "");

  if (String(topic) == mqtt_cmd_topic) {
    if (message.indexOf("\"command\":\"set_alarm_mute\"") != -1) {
      bool newMutedState = message.indexOf("\"muted\":true") != -1;

      xSemaphoreTake(dataMutex, portMAX_DELAY);
      buzzerMuted = newMutedState;
      xSemaphoreGive(dataMutex);

      Serial.print("Estado de alarma actualizado por MQTT. muted=");
      Serial.println(newMutedState ? "true" : "false");
    }
  }
}
```

Para que el callback anterior funcione, en `setup()` se registra la función de recepción MQTT:

```cpp
mqttClient.setServer(mqtt_server, mqtt_port);
mqttClient.setCallback(onMqttMessage);
```

Además, cada vez que la ESP32 se conecta o reconecta al broker Mosquitto, se suscribe al tópico de comandos:

```cpp
void reconnectMQTT() {
  while (!mqttClient.connected()) {
    Serial.print("Conectando a MQTT... ");

    String clientId = "ESP32_Aire_";
    clientId += String((uint32_t)ESP.getEfuseMac(), HEX);

    if (mqttClient.connect(clientId.c_str())) {
      Serial.println("conectado");

      mqttClient.subscribe(mqtt_cmd_topic);
      Serial.print("Suscrito a comandos: ");
      Serial.println(mqtt_cmd_topic);

    } else {
      Serial.print("fallo, rc=");
      Serial.print(mqttClient.state());
      Serial.println(" reintentando en 3 segundos");
      delay(3000);
    }
  }
}
```

La Raspberry Pi publica el comando hacia la ESP32 mediante la función `publish_alarm_command_to_esp()` dentro de `gateway_local.py`. El payload se serializa como JSON compacto para que la ESP32 pueda interpretarlo correctamente:

```python
def publish_alarm_command_to_esp(client, command):
    try:
        payload = {
            "command": "set_alarm_mute",
            "muted": bool(command.get("muted"))
        }

        payload_json = json.dumps(payload, separators=(",", ":"))

        result = client.publish(MQTT_CMD_TOPIC, payload_json, qos=0)

        if result.rc == mqtt.MQTT_ERR_SUCCESS:
            print(f"Comando enviado a ESP32 | {payload_json}")
            return True

        print(f"Error publicando comando a ESP32. rc={result.rc}")
        return False

    except Exception as e:
        print(f"Error enviando comando de alarma a ESP32: {e}")
        return False
```

Una vez la ESP32 aplica el comando, no se asume automáticamente que el dashboard global ya está sincronizado. La confirmación real ocurre cuando la ESP32 publica nuevamente su telemetría en `sabana/aire/nodo1`, incluyendo el campo:

```json
"muted": true
```

o:

```json
"muted": false
```

De esta forma, el dashboard local de la ESP32 y el dashboard global de GitHub Pages se mantienen sincronizados con el estado físico real de la alarma.
 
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
 
---
 
## 12. Módulo de Inteligencia Artificial — AIRA

### 12.1 Descripción del Módulo

**AIRA** significa **Asistente Inteligente de Recomendación Ambiental**. Es el módulo de inteligencia artificial del sistema y su función es convertir las lecturas ambientales del nodo IoT en recomendaciones accionables para autoridades locales o responsables de monitoreo.

AIRA no se ejecuta en el navegador ni en GitHub Pages. Se ejecuta exclusivamente en la **Raspberry Pi**, dentro del backend del Gateway, para proteger la clave privada de Gemini API y evitar exponer credenciales sensibles en el frontend.

El módulo utiliza **Gemini API** mediante la librería oficial `google-genai`. Las recomendaciones se generan con base en:

- Material particulado: `PM1`, `PM2.5`, `PM10`.
- Gas estimado: `NH3`.
- Variables meteorológicas: temperatura, humedad y presión.
- Estado ambiental: `Normal`, `Precaucion` o `Peligro`.
- Causa identificada por el sistema.
- Contexto geográfico: zona periurbana de Chía, Cundinamarca.

AIRA no se invoca en cada lectura MQTT, ya que la ESP32 publica datos aproximadamente cada 2 segundos. Para controlar el consumo de tokens y evitar llamadas innecesarias, el sistema usa dos mecanismos de activación:

1. **Activación automática:** solo cuando el estado ambiental es `Peligro`.
2. **Activación manual:** cuando el usuario solicita una recomendación desde el dashboard global.

---

### 12.2 Ubicación del Módulo en la Arquitectura

AIRA se ejecuta como parte del proceso del Gateway en la Raspberry Pi. El flujo general es:

```text
ESP32 → MQTT local → Raspberry Pi → gateway_local.py → Gemini API → Supabase → GitHub Pages
```

Cuando se genera una recomendación, esta se almacena en Supabase, en la tabla `ai_recommendations`. Posteriormente, el dashboard global de GitHub Pages consulta esa tabla y muestra la última recomendación disponible.

La clave de Gemini se almacena en el archivo `.env` de la Raspberry Pi:

```bash
/home/admin/iot-gateway/.env
```

Ejemplo de variable:

```env
GEMINI_API_KEY=tu_api_key_de_gemini
```

Este archivo no debe subirse al repositorio. Debe estar excluido mediante `.gitignore`.

---

### 12.3 Protección de Claves API

Las claves privadas del sistema se almacenan únicamente en la Raspberry Pi. El frontend de GitHub Pages solo usa claves públicas o de tipo `anon/publishable`, pero nunca debe contener claves secretas.

Comando recomendado para proteger el archivo `.env`:

```bash
chmod 600 /home/admin/iot-gateway/.env
```

Verificación:

```bash
ls -la /home/admin/iot-gateway/.env
```

Salida esperada:

```text
-rw------- 1 admin admin ... .env
```

El archivo `.gitignore` debe excluir:

```gitignore
.env
*.db
*.db-wal
*.db-shm
venv/
__pycache__/
```

---

### 12.4 Configuración de Gemini en `gateway_local.py`

El Gateway carga la API key desde `.env` e inicializa el cliente de Gemini usando la librería oficial `google-genai`.

```python
from google import genai

GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")
GEMINI_MODEL = "gemini-2.5-flash"

gemini_client = None

if GEMINI_API_KEY:
    try:
        gemini_client = genai.Client(api_key=GEMINI_API_KEY)
        print("AIRA configurada: SI")
    except Exception as e:
        gemini_client = None
        print(f"Error configurando AIRA: {e}")
else:
    print("AIRA configurada: NO")
```

**Importancia:**  
La API key nunca se envía al navegador. Toda comunicación con Gemini ocurre desde la Raspberry Pi, que actúa como backend seguro del sistema.

---

### 12.5 Control de Costos y Frecuencia de Uso

AIRA incorpora límites de frecuencia para evitar consumo excesivo de tokens. Esto es importante porque el Gateway recibe lecturas de la ESP32 de forma continua.

```python
AI_DANGER_COOLDOWN_SECONDS = 600
AI_MANUAL_COOLDOWN_SECONDS = 60

last_danger_ai_time = 0
last_manual_ai_time = 0
```

- `AI_DANGER_COOLDOWN_SECONDS = 600`: limita las recomendaciones automáticas ante peligro a una vez cada 10 minutos.
- `AI_MANUAL_COOLDOWN_SECONDS = 60`: limita las solicitudes manuales desde el dashboard a una vez por minuto.

De esta forma, AIRA no se activa permanentemente, sino únicamente cuando aporta valor operativo.

---

### 12.6 Prompt Contextual de AIRA

El prompt enviado a Gemini contextualiza el escenario ambiental. AIRA debe responder como asistente ambiental para una zona periurbana de Chía, Cundinamarca, evitando inventar fuentes no observadas y generando recomendaciones concretas para autoridades locales.

```python
def build_ai_prompt(row, trigger_source):
    return f"""
Eres AIRA, el Asistente Inteligente de Recomendación Ambiental.

Contexto:
El sistema monitorea una zona periurbana de Chía, Cundinamarca, donde pueden coexistir
tránsito vehicular, polvo suspendido, actividad residencial y actividad agropecuaria cercana.

Tu tarea:
Genera una recomendación breve, clara y accionable para autoridades locales o responsables
de monitoreo ambiental.

No inventes fuentes contaminantes no observadas.
No afirmes que existe una emergencia sanitaria.
No uses lenguaje alarmista.
Prioriza acciones preventivas y verificables.

Datos actuales:
- PM1: {row.get("pm1")}
- PM2.5: {row.get("pm25")}
- PM10: {row.get("pm10")}
- NH3 estimado: {row.get("nh3")}
- Temperatura: {row.get("temperature")}
- Humedad: {row.get("humidity")}
- Presión: {row.get("pressure")}
- Estado ambiental: {row.get("estado")}
- Causa detectada: {row.get("causa")}
- Fuente de activación: {trigger_source}

Entrega:
Una recomendación en español, máximo 90 palabras, con enfoque operativo.
"""
```

**Importancia:**  
La calidad de la respuesta de AIRA depende del contexto entregado. Por eso el prompt incluye el escenario, los valores actuales, la causa detectada y restricciones explícitas para evitar respuestas exageradas o poco sustentadas.

---

### 12.7 Generación de Recomendaciones con Gemini

La función de generación verifica que Gemini esté configurado, construye el prompt y solicita la recomendación al modelo.

```python
def generate_ai_recommendation(row, trigger_source):
    if gemini_client is None:
        print("AIRA no configurada. No se generará recomendación.")
        return None

    try:
        prompt = build_ai_prompt(row, trigger_source)

        response = gemini_client.models.generate_content(
            model=GEMINI_MODEL,
            contents=prompt
        )

        recommendation = response.text.strip()

        if not recommendation:
            print("AIRA generó una respuesta vacía.")
            return None

        return recommendation

    except Exception as e:
        print(f"Error generando recomendación AIRA: {e}")
        return None
```

---

### 12.8 Persistencia de Recomendaciones en Supabase

Las recomendaciones generadas por AIRA se almacenan en la tabla `ai_recommendations`.

```python
def save_ai_recommendation(row, recommendation, trigger_source):
    if supabase is None:
        return False

    try:
        payload = {
            "generated_at": datetime.now(timezone.utc).isoformat(),
            "recommendation": recommendation,
            "trigger_source": trigger_source,
            "estado": row.get("estado"),
            "causa": row.get("causa"),
            "pm25": row.get("pm25"),
            "pm10": row.get("pm10"),
            "nh3": row.get("nh3")
        }

        supabase.table("ai_recommendations").insert(payload).execute()
        return True

    except Exception as e:
        print(f"Error guardando recomendación AIRA en Supabase: {e}")
        return False
```

Tabla recomendada en Supabase:

```sql
CREATE TABLE IF NOT EXISTS public.ai_recommendations (
  id BIGSERIAL PRIMARY KEY,
  generated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  recommendation TEXT NOT NULL,
  trigger_source TEXT,
  estado TEXT,
  causa TEXT,
  pm25 NUMERIC,
  pm10 NUMERIC,
  nh3 NUMERIC
);
```

Política de lectura para el dashboard:

```sql
ALTER TABLE public.ai_recommendations ENABLE ROW LEVEL SECURITY;

CREATE POLICY "ai_recommendations_select_anon"
ON public.ai_recommendations
FOR SELECT
TO anon
USING (true);
```

---

### 12.9 Activación Automática ante Estado Peligro

AIRA se activa automáticamente solo cuando el sistema detecta estado `Peligro`. Si el estado es `Normal` o `Precaucion`, no se llama a Gemini.

```python
def should_generate_danger_ai(row):
    global last_danger_ai_time

    estado = str(row.get("estado") or "").lower()

    if "peligro" not in estado:
        return False

    now = time.time()

    if now - last_danger_ai_time < AI_DANGER_COOLDOWN_SECONDS:
        remaining = int(AI_DANGER_COOLDOWN_SECONDS - (now - last_danger_ai_time))
        print(f"AIRA cooldown automático activo. Faltan {remaining} s.")
        return False

    last_danger_ai_time = now
    return True
```

Flujo automático:

```python
def process_ai_logic(row):
    if not should_generate_danger_ai(row):
        return False

    recommendation = generate_ai_recommendation(row, trigger_source="auto_danger")

    if recommendation is None:
        return False

    return save_ai_recommendation(row, recommendation, trigger_source="auto_danger")
```

---

### 12.10 Activación Manual desde el Dashboard Global

El dashboard global permite que el usuario solicite una recomendación manual. Para no exponer la clave de Gemini en el navegador, el frontend no llama directamente a Gemini. En su lugar, inserta una solicitud en Supabase.

Tabla recomendada:

```sql
CREATE TABLE IF NOT EXISTS public.ai_requests (
  id BIGSERIAL PRIMARY KEY,
  request_type TEXT NOT NULL DEFAULT 'manual',
  status TEXT NOT NULL DEFAULT 'pending',
  source TEXT DEFAULT 'dashboard',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  processed_at TIMESTAMPTZ,
  error TEXT
);
```

Política para permitir solicitudes desde el dashboard:

```sql
ALTER TABLE public.ai_requests ENABLE ROW LEVEL SECURITY;

CREATE POLICY "ai_requests_insert_anon"
ON public.ai_requests
FOR INSERT
TO anon
WITH CHECK (
  request_type = 'manual'
  AND status = 'pending'
);
```

El dashboard inserta una solicitud pendiente:

```javascript
await supabase.from("ai_requests").insert({
  request_type: "manual",
  status: "pending",
  source: "dashboard"
});
```

La Raspberry consulta solicitudes pendientes, genera la recomendación y luego marca la solicitud como `processed`.

```python
def process_pending_ai_request(latest_row):
    global last_manual_ai_time

    if supabase is None:
        return False

    now = time.time()

    if now - last_manual_ai_time < AI_MANUAL_COOLDOWN_SECONDS:
        return False

    try:
        response = (
            supabase
            .table("ai_requests")
            .select("*")
            .eq("status", "pending")
            .order("created_at", desc=False)
            .limit(1)
            .execute()
        )

        if not response.data:
            return False

        request = response.data[0]

        recommendation = generate_ai_recommendation(
            latest_row,
            trigger_source="manual_dashboard"
        )

        if recommendation is None:
            supabase.table("ai_requests").update({
                "status": "error",
                "processed_at": datetime.now(timezone.utc).isoformat(),
                "error": "No se pudo generar recomendación"
            }).eq("id", request["id"]).execute()
            return False

        save_ai_recommendation(
            latest_row,
            recommendation,
            trigger_source="manual_dashboard"
        )

        supabase.table("ai_requests").update({
            "status": "processed",
            "processed_at": datetime.now(timezone.utc).isoformat()
        }).eq("id", request["id"]).execute()

        last_manual_ai_time = now
        return True

    except Exception as e:
        print(f"Error procesando solicitud manual AIRA: {e}")
        return False
```

---

### 12.11 Diagrama del Pipeline AIRA

```mermaid
flowchart TD
    A["Mensaje MQTT recibido en Raspberry"] --> B["Normalizar lectura ambiental"]
    B --> C["Guardar en SQLite"]
    C --> D["Sincronizar lectura con Supabase"]
    D --> E{"Estado == Peligro?"}

    E -- "No" --> F["No activar AIRA automática"]
    E -- "Sí" --> G{"Cooldown automático activo?"}
    G -- "Sí" --> H["No llamar Gemini"]
    G -- "No" --> I["Construir prompt contextual"]

    I --> J["Llamar Gemini API desde Raspberry"]
    J --> K{"¿Respuesta válida?"}
    K -- "No" --> L["Registrar error en logs"]
    K -- "Sí" --> M["Guardar recomendación en ai_recommendations"]
    M --> N["Dashboard GitHub Pages muestra recomendación"]

    O["Usuario solicita AIRA en dashboard"] --> P["INSERT en ai_requests"]
    P --> Q["Raspberry procesa solicitud pendiente"]
    Q --> R{"Cooldown manual activo?"}
    R -- "Sí" --> S["Esperar nueva ventana de consulta"]
    R -- "No" --> I

    style A fill:#2d6a4f,color:#fff
    style J fill:#e9c46a,color:#000
    style M fill:#2a9d8f,color:#fff
    style N fill:#264653,color:#fff
    style O fill:#457b9d,color:#fff
```

---

### 12.12 Evidencia de Funcionamiento

La evidencia esperada para validar AIRA incluye:

- Registro nuevo en `ai_recommendations`.
- Log de Raspberry indicando generación de recomendación.
- Dashboard de GitHub Pages mostrando la recomendación.
- Cooldown automático funcionando ante estados `Peligro` consecutivos.
- Solicitud manual registrada en `ai_requests` y marcada como `processed`.

Ejemplo de log esperado:

```text
AIRA configurada: SI
AIRA cooldown automático activo. Faltan 542 s.
Recomendación AIRA generada y guardada en Supabase.
```

---

### 12.13 Consideraciones Técnicas

AIRA está diseñada como un módulo de apoyo a la toma de decisiones, no como un sistema certificado de emergencia ambiental. Sus recomendaciones deben interpretarse como orientación preventiva basada en sensores de bajo costo.

El sensor MQ135 se usa como indicador cualitativo de carga gaseosa, no como instrumento certificado de medición selectiva de `NH3`. Por esta razón, AIRA evita emitir diagnósticos absolutos y se limita a recomendar acciones verificables, como revisar el área, reducir fuentes probables, ventilar espacios o activar protocolos internos de observación.

En producción, se recomienda:

- Calibrar sensores contra instrumentos certificados.
- Guardar versión del prompt usado en cada recomendación.
- Registrar errores de Gemini en una tabla de auditoría.
- Agregar límites diarios de uso de API.
- Incluir revisión humana antes de emitir decisiones críticas.
 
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
| PR-02 | Publicación MQTT local | `mosquitto_sub -t "sabana/aire/nodo1"` | JSON válido cada < 2 100 ms |  PASA | Log Mosquitto |
| PR-03 | Exclusión mutua con Mutex | Delay artificial 500 ms en `hardwareTask` | JSON de un solo ciclo de lectura |  PASA | Análisis JSON Wireshark |
| PR-04 | Fusión — Peligro $PM_{2.5}$ | Forzar `pm2_5 = 60` | Estado `Peligro`, LED rojo, buzzer activo |  PASA | Video demostración |
| PR-05 | Fusión — Peligro $NH_3$ | Forzar `nh3_ppm = 5.0` | Estado `Peligro`, causa `Picos de Amoniaco` |  PASA | Captura Serial Monitor |
| PR-06 | Dashboard web local ESP32 | Abrir IP del ESP32 en navegador de la WLAN | HTML renderizado con valores actualizados |  PASA | Captura de pantalla |
| PR-07 | Persistencia SQLite | 10 min de ejecución, `SELECT COUNT(*)` | ≥ 290 registros (tolerancia 3%) |  PASA | Query SQLite |
| PR-08 | Reenvío MQTT a Ubidots | Dashboard Ubidots con `UBIDOTS_MQTT_ENABLED=true` | Variables actualizadas en < 5 s |  PASA | Captura Ubidots |
| PR-09 | Sincronización Supabase | Tabla `readings` en SQL Editor | Registros con latencia < 3 s |  PASA | Captura Supabase |
| PR-10 | Alarma de voz Web Speech API | Forzar estado `Peligro` en dashboard | Navegador sintetiza alerta en español |  PASA | Video demostración |
| PR-11 | AIRA — Cooldown automático | Segundo evento Peligro < 600 s | Primera solicitud procesada; segunda bloqueada |  PASA | Log journalctl |
| PR-12 | AIRA — Respuesta Gemini | Evento Peligro, verificar `ai_recommendations` | Registro con recomendación > 50 palabras |  PASA | Captura Supabase |
| PR-13 | AIRA — Backoff exponencial | Simular 3 fallos consecutivos de red hacia Gemini | Reintentos con delays 1 s, 2 s, 4 s registrados en log |  PASA | Log journalctl |
| PR-14 | Demonización systemd | `kill -9` al proceso, esperar 10 s | Proceso se reinicia automáticamente |  PASA | Log systemctl |
| PR-15 | Resiliencia sin Internet | Desconectar Hotspot de la RPi | SQLite y MQTT local continúan operando | PASA | Log local + SQLite |
| PR-16 | Control remoto de alarma física | Botón GitHub Pages → Supabase → Raspberry Pi → MQTT → ESP32 → buzzer silenciado | Buzzer deja de sonar en < 3 s tras pulsar "Silenciar" en el dashboard global |  PASA | Video demostración |
 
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
- **[Ver Prompt del Módulo AIRA](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/docs/ai_prompts/aira_module_prompt_prompt.txt)**
### 18.3 Validación de las Respuestas de IA
 
- **Código:** Cada fragmento generado fue ejecutado en el hardware real (ESP32 + Raspberry Pi) y verificado contra los criterios de la Matriz de Pruebas (Sección 16.2).
- **Referencias IEEE:** Verificadas contra las fuentes originales del enunciado del Challenge y complementadas con fuentes de la OMS y normativa colombiana.
- **Diagramas Mermaid:** Renderizados en VS Code (extensión Mermaid Preview) y en el editor de GitHub antes de incluirlos en la Wiki.
- **Arquitectura:** La descripción de cada capa fue contrastada con la implementación real de `gateway_local.py` y `esp/prueba.ino` para garantizar coherencia entre documentación y sistema desplegado.
---
 
## 19. Anexos y Referencias Bibliográficas (IEEE)
 
### Anexo A — Video Demostrativo
 
**Video de validación del prototipo AIRA:** [Enlace al video en Teams](https://drive.google.com/file/d/1XNZS4fAONfbN_SeJ5ZadpEEYg7jFd0Me/view?usp=drive_link)
 
El video incluye la demostración del flujo completo (ESP32 → Mosquitto → Raspberry Pi → SQLite → Ubidots → GitHub Pages → AIRA), evidencia de alarmas in-situ (LED RGB + buzzer), alarma de voz en el navegador y consulta al módulo AIRA con respuesta de Gemini. Todos los integrantes aparecen con cámara encendida.
 
### Anexo B — Enlace al Repositorio
 
**Prueba.ino:** [Prueba.ino](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/esp/prueba.ino)      
**gateway_local.py:** [gateway_local.py](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/raspberry/gateway_local.py)      
**iot-gateway.service:** [iot-gateway.service](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/raspberry/iot-gateway.service)     


**Dashboard GitHub Pages:** [Dashboard GitHub Pages](https://danielpaya.github.io/Iot_Challenge_Rasp/)
 
### Anexo C — Actas de Reunión del Equipo
 
**Acta de reunión #1:** [Acta de reunión #1](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/actas/ACTA%20_1_RETO3_OT%2014-05-2026.pdf)      
**Acta de reunión #2:** [Acta de reunión #2](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/actas/ACTA%20_2-_RETO3_OT%2019-05-2026.pdf)     
**Acta de reunión #3:** [Acta de reunión #3](https://github.com/danielpaya/Iot_Challenge_Rasp/blob/main/actas/ACTA%20_3_RETO3_OT%2019-05-2026%20(Recuperado).pdf)
 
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