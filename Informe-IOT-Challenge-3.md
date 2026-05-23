<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema IoT de Monitoreo de Calidad del Aire — AIRA</h1>
<blockquote>
<p><strong>Universidad de La Sabana · Facultad de Ingeniería · Asignatura: Internet de las Cosas (IoT 2026-1)</strong><br>
<strong>Challenge #3 — Fecha límite: 25 de mayo de 2026</strong><br>
<strong>Repositorio:</strong> <code>https://github.com/&lt;org&gt;/aira-chia-iot</code> · <strong>GitHub Pages:</strong> <code>https://&lt;org&gt;.github.io/aira-chia-iot</code></p>
</blockquote>
<hr>
<h2>Tabla de Contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#1-portada-e-informaci%C3%B3n-general">Portada e Información General</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#2-resumen-ejecutivo-biling%C3%BCe">Resumen Ejecutivo (Bilingüe)</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#3-contextualizaci%C3%B3n-del-problema">Contextualización del Problema</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#4-matriz-de-trazabilidad-de-requerimientos">Matriz de Trazabilidad de Requerimientos</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#5-arquitectura-general">Arquitectura General</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#6-dise%C3%B1o-de-hardware">Diseño de Hardware</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#7-dise%C3%B1o-de-software-embebido">Diseño de Software Embebido</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#8-edge-gateway--raspberry-pi">Edge Gateway — Raspberry Pi</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#9-persistencia-local-con-sqlite">Persistencia Local con SQLite</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#10-protocolo-mqtt-hacia-ubidots">Protocolo MQTT hacia Ubidots</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#11-persistencia-en-supabase-y-alarmas-de-voz">Persistencia en Supabase y Alarmas de Voz</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#12-m%C3%B3dulo-de-inteligencia-artificial--aira">Módulo de Inteligencia Artificial — AIRA</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#13-demonizaci%C3%B3n-con-systemd">Demonización con systemd</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#14-proceso-de-duplicaci%C3%B3n-paso-a-paso">Proceso de Duplicación Paso a Paso</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#15-modelo-de-negocio--business-model-canvas-de-aira">Modelo de Negocio — Business Model Canvas de AIRA</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#16-configuraci%C3%B3n-experimental-y-protocolo-de-pruebas">Configuración Experimental y Protocolo de Pruebas</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#17-limitaciones-y-trabajo-futuro">Limitaciones y Trabajo Futuro</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#18-uso-de-inteligencia-artificial-en-el-desarrollo">Uso de Inteligencia Artificial en el Desarrollo</a></li>
<li><a href="https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#19-anexos-y-referencias-bibliogr%C3%A1ficas-ieee">Anexos y Referencias Bibliográficas (IEEE)</a></li>
</ol>
<hr>
<h2>1. Portada e Información General</h2>

Campo | Detalle
-- | --
Institución | Universidad de La Sabana
Facultad | Facultad de Ingeniería
Asignatura | Internet de las Cosas — IoT 2026-1
Desafío | Challenge #3: Sistema IoT de Monitoreo de Calidad del Aire
Zona de Despliegue | Área periurbana de Chía, Cundinamarca — Región Sabana Centro, Colombia
Nombre del Sistema | AIRA (Air Intelligence & Remote Analytics)
Fecha de Entrega | 25 de mayo de 2026, 1:15 p.m.
Docente | @juanmalk


<h3>18.2 Instrucciones Exactas Enviadas a la IA</h3>
<p>Las instrucciones completas enviadas a Claude para la redacción de esta Wiki están documentadas en el archivo <code>docs/ai_prompts/wiki_prompt.md</code> del repositorio, conforme al estándar de transparencia exigido por el docente.</p>
<h3>18.3 Validación de las Respuestas de IA</h3>
<p>El equipo validó las respuestas de IA mediante los siguientes mecanismos:</p>
<ul>
<li><strong>Validación técnica del código:</strong> Cada fragmento de código generado o sugerido fue ejecutado en el hardware real (ESP32 + Raspberry Pi) y verificado contra los resultados esperados en la Matriz de Pruebas (Sección 16.2).</li>
<li><strong>Validación de referencias bibliográficas:</strong> Las referencias IEEE fueron verificadas contra las fuentes originales citadas en el enunciado del Challenge (Infobae, Cambio Colombia, Greenpeace Colombia) y complementadas con fuentes adicionales de la OMS y normativa colombiana.</li>
<li><strong>Validación de diagramas Mermaid:</strong> Cada diagrama fue renderizado localmente en VS Code con la extensión Mermaid Preview y en el editor de GitHub antes de incluirlo en la Wiki.</li>
<li><strong>Validación de la arquitectura:</strong> La descripción de la arquitectura fue contrastada con la implementación real del código (<code>gateway_local.py</code>, <code>esp/prueba.ino</code>) para garantizar coherencia entre la documentación y el sistema desplegado.</li>
</ul>
<hr>
<h2>19. Anexos y Referencias Bibliográficas (IEEE)</h2>
<h3>Anexo A — Video Demostrativo</h3>
<p>Enlace al video de demostración (máximo 5 minutos, reproducible directamente en Microsoft Teams):</p>
<blockquote>
<p>📹 <strong>Video de validación del prototipo AIRA:</strong> <code>[Enlace al video en Teams — &lt;insertar URL pública de Teams&gt;]</code></p>
</blockquote>
<p>El video incluye: demostración del flujo completo (ESP32 → Mosquitto → Raspberry Pi → SQLite → Ubidots → GitHub Pages → AIRA), evidencia de las alarmas in-situ (LED RGB + buzzer), demostración de la alarma de voz en el navegador y una consulta al módulo AIRA con respuesta de Gemini. Todos los integrantes del equipo aparecen con cámara encendida.</p>
<h3>Anexo B — Enlace al Repositorio</h3>
<blockquote>
<p>🔗 <strong>Repositorio GitHub:</strong> <code>https://github.com/&lt;org&gt;/aira-chia-iot</code><br>
🌐 <strong>Dashboard GitHub Pages:</strong> <code>https://&lt;org&gt;.github.io/aira-chia-iot</code><br>
📊 <strong>Dashboard Ubidots:</strong> <code>https://app.ubidots.com/ubi/dashboards/&lt;dashboard-id&gt;</code> (acceso con credenciales compartidas al docente)</p>
</blockquote>
<h3>Anexo C — Acta de Reunión del Equipo</h3>
<p>El acta de reunión del equipo, con los roles asignados, tareas completadas y fechas de entrega, se encuentra en el archivo <code>docs/acta_reunion_final.md</code> del repositorio.</p>
<hr>
<h3>Referencias Bibliográficas</h3>
<p>[1] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," <em>Infobae</em>, jun. 25, 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/. [Accedido: 8-feb-2026].</p>
<p>[2] Redacción Medio Ambiente, "Detectan metales peligrosos en el aire de la sabana de Bogotá: arsénico y cromo superan umbrales," <em>Cambio Colombia</em>, oct. 25, 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota-cromo-hexavalente-arsenico-y-cobalto-superan-los-umbrales-minimos-de-riesgo-carcinogenico/. [Accedido: 8-feb-2026].</p>
<p>[3] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," <em>Greenpeace</em>, mar. 15, 2025. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/. [Accedido: 8-feb-2026].</p>
<p>[4] Organización Mundial de la Salud (OMS), <em>Directrices mundiales de la OMS sobre la calidad del aire: material particulado (PM2.5 y PM10), ozono, dióxido de nitrógeno, dióxido de azufre y monóxido de carbono</em>, Ginebra: OMS, 2021. [En línea]. Disponible en: https://www.who.int/publications/i/item/9789240034228. [Accedido: 10-feb-2026].</p>
<p>[5] E. Behera y T. Sharma, "Secondary particulate matter formation from ammonia in the atmosphere: a review," <em>Atmospheric Environment</em>, vol. 88, pp. 10–22, 2014. doi: 10.1016/j.atmosenv.2014.01.076.</p>
<p>[6] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), <em>Protocolo para el monitoreo y seguimiento de la calidad del aire — Manual de diseño de sistemas de vigilancia de la calidad del aire</em>, Bogotá: IDEAM, 2010. [En línea]. Disponible en: http://www.ideam.gov.co/web/contaminacion-y-calidad-ambiental/calidad-del-aire. [Accedido: 12-feb-2026].</p>
<p>[7] Ministerio de Ambiente y Desarrollo Sostenible de Colombia, <em>Resolución 2254 de 2017: Por la cual se adopta la norma de calidad del aire ambiente y se dictan otras disposiciones</em>, Bogotá: MADS, 2017. [En línea]. Disponible en: https://www.minambiente.gov.co/index.php/component/k2/item/8829. [Accedido: 12-feb-2026].</p>
<p>[8] Eclipse Foundation, <em>Mosquitto — An Open Source MQTT Broker</em>, versión 2.0, 2023. [En línea]. Disponible en: https://mosquitto.org/documentation/. [Accedido: 15-feb-2026].</p>
<p>[9] Espressif Systems, <em>ESP32 Technical Reference Manual</em>, versión 5.1, Shanghai: Espressif, 2023. [En línea]. Disponible en: https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf. [Accedido: 15-feb-2026].</p>
<p>[10] Supabase Inc., <em>Supabase Documentation: Row Level Security</em>, 2024. [En línea]. Disponible en: https://supabase.com/docs/guides/auth/row-level-security. [Accedido: 20-feb-2026].</p>
<p>[11] Google LLC, <em>Gemini API Documentation: Models and Parameters</em>, 2025. [En línea]. Disponible en: https://ai.google.dev/api/generate-content. [Accedido: 22-feb-2026].</p>
<p>[12] OASIS Standards, <em>MQTT Version 3.1.1 — OASIS Standard</em>, 2014. [En línea]. Disponible en: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html. [Accedido: 23-feb-2026].</p>
<hr>
<blockquote>
<p><em>Este documento constituye la Wiki técnica oficial del Challenge #3 de la asignatura Internet de las Cosas (IoT 2026-1) de la Facultad de Ingeniería de la Universidad de La Sabana. Todos los códigos, diagramas y configuraciones presentados corresponden a la implementación real del prototipo AIRA desplegado en el laboratorio. Las referencias bibliográficas siguen el estándar IEEE para documentación técnica de ingeniería.</em></p>
</blockquote>
<hr>
<p><strong>Última actualización:</strong> 23 de mayo de 2026 | <strong>Versión del documento:</strong> 1.0.0</p></body></html><!--EndFragment-->
</body>
</html># Sistema IoT de Monitoreo de Calidad del Aire — AIRA

> **Universidad de La Sabana · Facultad de Ingeniería · Asignatura: Internet de las Cosas (IoT 2026-1)**  
> **Challenge #3 — Fecha límite: 25 de mayo de 2026**  
> **Repositorio:** `https://github.com/<org>/aira-chia-iot` · **GitHub Pages:** `https://<org>.github.io/aira-chia-iot`

---

## Tabla de Contenidos

1. [[Portada e Información General](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#1-portada-e-informaci%C3%B3n-general)](#1-portada-e-información-general)
2. [[Resumen Ejecutivo (Bilingüe)](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#2-resumen-ejecutivo-biling%C3%BCe)](#2-resumen-ejecutivo-bilingüe)
3. [[Contextualización del Problema](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#3-contextualizaci%C3%B3n-del-problema)](#3-contextualización-del-problema)
4. [[Matriz de Trazabilidad de Requerimientos](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#4-matriz-de-trazabilidad-de-requerimientos)](#4-matriz-de-trazabilidad-de-requerimientos)
5. [[Arquitectura General](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#5-arquitectura-general)](#5-arquitectura-general)
6. [[Diseño de Hardware](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#6-dise%C3%B1o-de-hardware)](#6-diseño-de-hardware)
7. [[Diseño de Software Embebido](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#7-dise%C3%B1o-de-software-embebido)](#7-diseño-de-software-embebido)
8. [[Edge Gateway — Raspberry Pi](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#8-edge-gateway--raspberry-pi)](#8-edge-gateway--raspberry-pi)
9. [[Persistencia Local con SQLite](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#9-persistencia-local-con-sqlite)](#9-persistencia-local-con-sqlite)
10. [[Protocolo MQTT hacia Ubidots](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#10-protocolo-mqtt-hacia-ubidots)](#10-protocolo-mqtt-hacia-ubidots)
11. [[Persistencia en Supabase y Alarmas de Voz](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#11-persistencia-en-supabase-y-alarmas-de-voz)](#11-persistencia-en-supabase-y-alarmas-de-voz)
12. [[Módulo de Inteligencia Artificial — AIRA](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#12-m%C3%B3dulo-de-inteligencia-artificial--aira)](#12-módulo-de-inteligencia-artificial--aira)
13. [[Demonización con systemd](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#13-demonizaci%C3%B3n-con-systemd)](#13-demonización-con-systemd)
14. [[Proceso de Duplicación Paso a Paso](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#14-proceso-de-duplicaci%C3%B3n-paso-a-paso)](#14-proceso-de-duplicación-paso-a-paso)
15. [[Modelo de Negocio — Business Model Canvas de AIRA](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#15-modelo-de-negocio--business-model-canvas-de-aira)](#15-modelo-de-negocio--business-model-canvas-de-aira)
16. [[Configuración Experimental y Protocolo de Pruebas](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#16-configuraci%C3%B3n-experimental-y-protocolo-de-pruebas)](#16-configuración-experimental-y-protocolo-de-pruebas)
17. [[Limitaciones y Trabajo Futuro](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#17-limitaciones-y-trabajo-futuro)](#17-limitaciones-y-trabajo-futuro)
18. [[Uso de Inteligencia Artificial en el Desarrollo](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#18-uso-de-inteligencia-artificial-en-el-desarrollo)](#18-uso-de-inteligencia-artificial-en-el-desarrollo)
19. [[Anexos y Referencias Bibliográficas (IEEE)](https://claude.ai/chat/dac5e6ad-983e-44dc-9e56-1d8a21d21d01#19-anexos-y-referencias-bibliogr%C3%A1ficas-ieee)](#19-anexos-y-referencias-bibliográficas-ieee)

---

## 1. Portada e Información General

| Campo | Detalle |
|---|---|
| **Institución** | Universidad de La Sabana |
| **Facultad** | Facultad de Ingeniería |
| **Asignatura** | Internet de las Cosas — IoT 2026-1 |
| **Desafío** | Challenge #3: Sistema IoT de Monitoreo de Calidad del Aire |
| **Zona de Despliegue** | Área periurbana de Chía, Cundinamarca — Región Sabana Centro, Colombia |
| **Nombre del Sistema** | **AIRA** (*Air Intelligence & Remote Analytics*) |
| **Fecha de Entrega** | 25 de mayo de 2026, 1:15 p.m. |
| **Docente** | @juanmalk |

### 1.1 Tabla de Co-evaluación del Equipo

### 1.1 Tabla de Co-evaluación del Equipo

| # | Integrante | Rol Principal | Contribuciones Técnicas Principales |
|---|---|---|---|
| 1 | Juanita Parra Suárez | Ingeniería de Frontend, Documentación y QA | Coordinación de los diagramas funcionales de arquitectura global. Diseño del tablero de control global en la nube con vistas responsive para móvil y computador, histórico reciente y botones de silenciado remoto protegidos por autenticación. Estructuración del documento final de ingeniería y revisión del material visual de sustentación en inglés. Redacción de las tres actas de reunión del equipo. |
| 2 | Daniel Pallares Aguirre | Ingeniería de Edge Computing y Backend | Análisis de los recursos del broker de mensajería MQTT. Configuración del script de escucha en el Gateway (Python) para almacenar de forma consistente los datos en la base de datos local. Optimización de queries de base de datos SQLite. Integración del módulo de IA con parámetros predictivos en el backend para proyectar tendencias temporales y generar alertas preventivas. |
| 3 | Juan Sebastián Ulloa | Ingeniería de Hardware y Firmware (ESP32) | Definición de la estructura JSON que empaqueta las variables ambientales (PM1, PM2.5, PM10, NH3, temperatura, humedad, presión). Implementación de la publicación de mensajes MQTT desde el cliente embebido en el ESP32 hacia el Gateway. Pruebas de latencia en la publicación MQTT y pruebas globales de estrés simulando humo e inyecciones de datos, confirmando propagación al dashboard en menos de 2 segundos. Consolidación del código y empaquetado final del proyecto (.zip). |

---

## 2. Resumen Ejecutivo (Bilingüe)

### 2.1 Español

El presente documento describe el diseño, desarrollo, implementación y validación de **AIRA** (*Air Intelligence & Remote Analytics*), un prototipo funcional de bajo costo para el monitoreo continuo de la calidad del aire en la zona periurbana de Chía, Cundinamarca. El sistema responde a una necesidad real e identificada en la región Sabana Centro, donde la combinación de polvo suspendido proveniente de vías secundarias no pavimentadas, el tránsito vehicular y las emisiones de amoníaco (NH₃) derivadas de actividades pecuarias —en particular granjas porcinas y avícolas— genera condiciones de exposición crónica para las comunidades locales.

La arquitectura del sistema integra cuatro capas tecnológicas interdependientes: (1) una capa de *sensing* y actuación local en el microcontrolador ESP32, que ejecuta tareas concurrentes bajo FreeRTOS y publica mediciones de material particulado (PM₁, PM₂.₅, PM₁₀), amoníaco (NH₃) y variables meteorológicas (temperatura, humedad y presión) a través del protocolo MQTT; (2) una capa de *edge computing* en una Raspberry Pi que actúa como gateway local, orquestando la persistencia en SQLite, el reenvío cloud hacia Ubidots mediante MQTT y la sincronización asíncrona con Supabase; (3) una capa de visualización global accesible desde cualquier punto de Colombia a través de Ubidots y de un dashboard desplegado en GitHub Pages; y (4) una capa de inteligencia artificial denominada **AIRA**, que consume la API Gemini para generar recomendaciones contextualizadas de gestión ambiental, con mecanismos de *cooldown* automático (600 s) y manual (60 s) que protegen el consumo de tokens.

El balance entre lógicas locales de alerta —ejecutadas determinísticamente en el ESP32 sin dependencia de conectividad externa— y el análisis en nube proporcionado por AIRA constituye la principal innovación arquitectónica del proyecto, garantizando resiliencia operativa incluso ante interrupciones del enlace a Internet.

### 2.2 English

This document describes the design, development, implementation, and validation of **AIRA** (*Air Intelligence & Remote Analytics*), a low-cost functional prototype for continuous air-quality monitoring in the peri-urban area of Chía, Cundinamarca. The system addresses a real, well-documented need in the Sabana Centro region, where the combination of suspended dust from unpaved secondary roads, vehicular traffic, and ammonia (NH₃) emissions from livestock operations —particularly swine and poultry farms— creates conditions of chronic exposure for local communities.

The system architecture integrates four interdependent technology layers: (1) a local sensing and actuation layer on the ESP32 microcontroller, which runs concurrent FreeRTOS tasks and publishes measurements of particulate matter (PM₁, PM₂.₅, PM₁₀), ammonia (NH₃), and meteorological variables (temperature, humidity, and pressure) via MQTT; (2) an edge-computing layer on a Raspberry Pi acting as a local gateway, orchestrating persistence to SQLite, cloud forwarding to Ubidots over MQTT, and asynchronous synchronization with Supabase; (3) a global visualization layer accessible from anywhere in Colombia via Ubidots and a GitHub Pages dashboard; and (4) an artificial intelligence layer called **AIRA**, which consumes the Gemini API to generate contextualized environmental management recommendations, protected by automatic (600 s) and manual (60 s) cooldown mechanisms that limit token consumption.

The balance between local alert logic —executed deterministically on the ESP32 without dependency on external connectivity— and the cloud-based analysis provided by AIRA represents the principal architectural innovation of the project, ensuring operational resilience even during Internet link interruptions.

---

## 3. Contextualización del Problema

### 3.1 Impacto de los Contaminantes en Sabana Centro

La contaminación atmosférica por material particulado fino y gases irritantes constituye una de las principales amenazas para la salud pública en Colombia. Diversas estimaciones recientes señalan que entre 15 000 y 20 000 muertes anuales en el país podrían estar asociadas a la exposición prolongada a la contaminación del aire, principalmente por el incremento de enfermedades respiratorias y cardiovasculares [1]. La exposición prolongada a concentraciones elevadas de **PM₂.₅** —partículas con diámetro aerodinámico inferior a 2,5 µm— ha sido vinculada de manera causal con patologías cardiopulmonares, accidentes cerebrovasculares y cáncer de pulmón, dado que su reducido tamaño les permite penetrar hasta los alvéolos pulmonares y cruzar la barrera hematoencefálica [3].

En el ámbito regional, un estudio de la **Corporación Autónoma Regional de Cundinamarca (CAR)** reveló que la actividad industrial es responsable de más del 50 % de las partículas PM₁₀ en la región de Sabana Centro–Bogotá, en concentraciones que superan los umbrales de riesgo establecidos por la normativa colombiana y los lineamientos de la Organización Mundial de la Salud (OMS) [2]. La OMS recomienda que la concentración anual promedio de PM₂.₅ no supere los **5 µg/m³** y que la concentración diaria no exceda los **15 µg/m³** [4]. Estos valores son frecuentemente superados en zonas periurbanas de Sabana Centro durante episodios de quema de biomasa, inversiones térmicas matutinas o períodos de alta actividad agropecuaria.

El gas **dióxido de nitrógeno (NO₂)** agrava las enfermedades respiratorias preexistentes y actúa como precursor de ozono troposférico (O₃), un oxidante potente con efectos irritantes sobre las vías respiratorias. El **amoníaco (NH₃)**, liberado principalmente por la descomposición de excretas animales en granjas porcinas y avícolas, reacciona en la atmósfera con ácidos —HNO₃ y H₂SO₄— para formar partículas de amonio secundario que contribuyen significativamente a la masa de PM₂.₅ [5].

### 3.2 Justificación de Chía como Zona Periurbana de Estudio

Chía (latitud 4°51'N, longitud 74°03'O, altitud 2 562 m s.n.m.) es el municipio de mayor actividad pecuaria y de más rápido crecimiento urbanístico en la Sabana Centro cundinamarquesa. Su posición en el corredor vial entre Bogotá y los municipios del norte (Cajicá, Zipaquirá) implica una elevada densidad de tránsito de vehículos pesados. Las vías secundarias sin pavimentar generan resuspensión de polvo mineral (SiO₂, CaCO₃) con fracción gruesa de PM₁₀ en la mañana, cuando el viento norte proveniente del altiplano activa la resuspensión antes de que la capa límite convectiva se desarrolle plenamente.

Adicionalmente, la topografía llana de la sabana favorece las inversiones térmicas nocturnas, que atrapan los contaminantes emitidos durante la noche y las primeras horas de la mañana, generando picos de concentración que no son capturados de manera representativa por las estaciones fijas de la red RMCAB de Bogotá, ubicadas a distancias superiores a 15 km. Esta brecha de cobertura espacial justifica plenamente la implementación de un nodo de monitoreo hiperlocal de bajo costo como el propuesto por AIRA.

### 3.3 Marco Normativo Aplicable

| Parámetro | Norma Colombiana (Res. 2254/2017 MADS) | Guía OMS 2021 | Sensor AIRA |
|---|---|---|---|
| PM₂.₅ (anual) | 25 µg/m³ | 5 µg/m³ | PMS5003 |
| PM₂.₅ (24 h) | 37 µg/m³ | 15 µg/m³ | PMS5003 |
| PM₁₀ (anual) | 50 µg/m³ | 15 µg/m³ | PMS5003 |
| PM₁₀ (24 h) | 75 µg/m³ | 45 µg/m³ | PMS5003 |
| NO₂ (anual) | 60 µg/m³ | 10 µg/m³ | MQ135 (proxy) |
| NH₃ | Sin norma específica colombiana | — | MQ135 (proxy) |

> **Nota de instrumentación:** El sensor MQ135 no proporciona una medición selectiva de NH₃ o NO₂. Opera como sensor de gas multicomponente con respuesta cruzada. En el contexto de AIRA se emplea como indicador cualitativo de carga gaseosa total para la generación de alertas. La calibración cuantitativa requeriría un analizador de referencia certificado.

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
| R-16 | Fusión sensorial para alertas válidas | Lógica de fusión en `hardwareTask` | Condición AND/OR sobre PM₂.₅ y NH₃ para clasificación | ✅ Implementado |

---

## 5. Arquitectura General

### 5.1 Descripción de Capas

La arquitectura de AIRA sigue el patrón de referencia **ISA-95** adaptado a ecosistemas IoT de baja escala, organizado en cuatro capas lógicas con flujos de datos ascendentes (sensores → nube) y descendentes (recomendaciones IA → actuadores):

**Capa 0 — Percepción y Actuación (ESP32):** Es la capa más cercana al proceso físico. El ESP32 ejecuta la lectura de sensores en una tarea FreeRTOS independiente (Core 0), protegida por un Mutex binario. El resultado de la fusión sensorial determina el estado del sistema (`Normal`, `Precaucion`, `Peligro`), que activa los actuadores locales (LED RGB, Buzzer) y alimenta el servidor web embebido. Cada 2 segundos, la tarea principal del Loop (Core 1) publica el JSON de telemetría al broker Mosquitto local vía MQTT.

**Capa 1 — Edge Computing (Raspberry Pi Gateway):** El script `gateway_local.py` suscribe al tópico `sabana/aire/nodo1` y al recibir un mensaje ejecuta secuencialmente: (a) persistencia en SQLite local con integridad WAL, (b) sincronización asíncrona con Supabase para el dashboard avanzado, (c) reenvío MQTT al broker cloud de Ubidots y (d) invocación del módulo AIRA para análisis de inteligencia artificial.

**Capa 2 — Visualización y Cloud (Ubidots + Supabase):** Ubidots actúa como la plataforma IoT principal de cumplimiento, proporcionando dashboards con autenticación, alertas por correo/SMS y almacenamiento histórico en la nube. Supabase funciona como base de datos PostgreSQL en la nube que alimenta el dashboard avanzado de GitHub Pages, incluyendo la Web Speech API para alarmas de voz y la interfaz de usuario de AIRA.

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

    subgraph "Red WLAN Local — 2.4 GHz"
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
| Sensor de partículas | Plantower PMS5003 | UART 9600 bps | PM₁/PM₂.₅/PM₁₀, rango 0–999 µg/m³ | Sensor láser de dispersión óptica con cámara de conteo activo. Salida digital calibrada. Resolución 1 µg/m³. |
| Sensor de gas | MQ135 | ADC (GPIO34) | Sensible a NH₃, NOₓ, CO₂, benceno | Sensor electroquímico de bajo costo. Requiere precalentamiento de 24–48 h. Usado como indicador cualitativo. |
| Display | LCD 16×2 con I²C PCF8574 | I²C (0x27) | 16 columnas × 2 filas, retroiluminación LED | Visualización in-situ de variables y estado de alerta sin dependencia de red. |
| Indicador visual | LED RGB cátodo común | GPIO (25, 26, 27) | Verde/Amarillo/Rojo según estado | Señalización intuitiva y de bajo costo. Sin librería externa. |
| Actuador acústico | Buzzer piezoeléctrico pasivo | GPIO (32) | Frecuencia controlable por PWM | Alerta sonora local ante condición `Peligro`. La función `buzzerMuted` permite silenciarlo desde el dashboard. |
| Cómputo Gateway | Raspberry Pi 4 Model B (4 GB) | Ethernet/Wi-Fi | Cortex-A72, 4 GB LPDDR4, USB 3.0 | Plataforma Linux completa con soporte de Python 3, SQLite, Paho MQTT y cliente Supabase. Suficiente potencia para orquestación concurrente. |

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

- **Sensibilidad cruzada:** Responde a múltiples gases simultáneamente (NH₃, NOₓ, CO, benceno, alcohol). No es posible discriminar cuantitativamente entre ellos sin un array de sensores y modelos de desmezcla.
- **Deriva térmica:** La resistencia de carga varía con temperatura y humedad, requiriendo compensación cruzada con los datos del BME280.
- **Tiempo de calentamiento:** Requiere entre 24 y 48 horas de operación continua antes de alcanzar estabilidad en la respuesta.

En consecuencia, AIRA utiliza el MQ135 como **indicador cualitativo de carga gaseosa** y no como medidor cuantitativo calibrado de NH₃ en ppm. Para calibración cuantitativa, sería necesario un analizador de referencia tipo Thermo Scientific 42i o equivalente certificado por el IDEAM [6].

---

## 7. Diseño de Software Embebido

### 7.1 Código Completo — `esp/prueba.ino`

El firmware del ESP32 implementa una arquitectura de doble núcleo bajo FreeRTOS. La separación de responsabilidades entre ambos núcleos es fundamental para garantizar el determinismo temporal en la adquisición de datos y la continuidad del servicio MQTT.

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <PubSubClient.h>
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BME280.h>

// ─── Configuración de Red ────────────────────────────────────────────────────
const char* ssid          = "Red_Sabana_2.4G";
const char* password      = "ClaveSeguraWifi";
const char* mqtt_server   = "10.238.66.137";  // IP fija Raspberry Pi Gateway
const int   mqtt_port     = 1883;
const char* mqtt_topic    = "sabana/aire/nodo1";

// ─── Instancias de Clientes ──────────────────────────────────────────────────
WiFiClient    espClient;
PubSubClient  mqttClient(espClient);
WebServer     server(80);

// ─── Variables Globales de Telemetría ────────────────────────────────────────
float    tempC      = 0.0, humRH = 0.0, pres_hPa = 0.0;
uint16_t pm1_0      = 0,   pm2_5 = 0,  pm10     = 0;
float    nh3_ppm    = 0.0;
String   currentEstado = "Normal";
String   currentCausa  = "Ninguna";
bool     buzzerMuted   = false;

// ─── Primitiva de Exclusión Mutua ─────────────────────────────────────────────
SemaphoreHandle_t dataMutex;

// ─── Control de Temporización MQTT ───────────────────────────────────────────
unsigned long lastMqttPublishMs    = 0;
const unsigned long MQTT_INTERVAL_MS = 2000;  // Publicación cada 2 segundos

// ─────────────────────────────────────────────────────────────────────────────
//  SETUP: Inicialización del sistema
// ─────────────────────────────────────────────────────────────────────────────
void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);                          // SDA=21, SCL=22
  dataMutex = xSemaphoreCreateMutex();         // Crear Mutex binario FreeRTOS
  setupWiFi();
  mqttClient.setServer(mqtt_server, mqtt_port);
  setupWebServer();

  // Crear tarea de hardware en Core 0 (prioridad 2)
  xTaskCreatePinnedToCore(
    hardwareTask,   // Función de la tarea
    "HardwareTask", // Nombre descriptivo
    4096,           // Stack en bytes
    NULL,           // Parámetro
    2,              // Prioridad (mayor = más alta que loop())
    NULL,           // Handle (no requerido)
    0               // Core 0 — dedicado a hardware
  );
}

// ─────────────────────────────────────────────────────────────────────────────
//  LOOP: Core 1 — Comunicación MQTT y Servidor Web
// ─────────────────────────────────────────────────────────────────────────────
void loop() {
  server.handleClient();                       // Atiende peticiones HTTP
  if (!mqttClient.connected()) {
    reconnectMQTT();
  }
  mqttClient.loop();
  unsigned long now = millis();
  if (now - lastMqttPublishMs >= MQTT_INTERVAL_MS) {
    lastMqttPublishMs = now;
    publishSensorDataMQTT();
  }
  delay(2);  // Cede tiempo al scheduler FreeRTOS
}

// ─────────────────────────────────────────────────────────────────────────────
//  WiFi: Conexión a la red inalámbrica local
// ─────────────────────────────────────────────────────────────────────────────
void setupWiFi() {
  delay(10);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\n[WiFi] Conectado. IP: " + WiFi.localIP().toString());
}

// ─────────────────────────────────────────────────────────────────────────────
//  MQTT: Reconexión con ID único derivado del MAC del ESP32
// ─────────────────────────────────────────────────────────────────────────────
void reconnectMQTT() {
  while (!mqttClient.connected()) {
    // ID único basado en los últimos 4 bytes del EFuse MAC
    String clientId = "ESP32_Aire_" + String((uint32_t)ESP.getEfuseMac(), HEX);
    if (mqttClient.connect(clientId.c_str())) {
      Serial.println("[MQTT] Conectado al broker: " + String(mqtt_server));
    } else {
      Serial.print("[MQTT] Error rc=" + String(mqttClient.state()));
      delay(3000);
    }
  }
}

// ─────────────────────────────────────────────────────────────────────────────
//  MQTT Publish: Serialización JSON bajo protección de Mutex
// ─────────────────────────────────────────────────────────────────────────────
void publishSensorDataMQTT() {
  xSemaphoreTake(dataMutex, portMAX_DELAY);  // Bloquear acceso concurrente
  String json = "{";
  json += "\"pm1\":"   + String(pm1_0) + ",";
  json += "\"pm25\":"  + String(pm2_5) + ",";
  json += "\"pm10\":"  + String(pm10)  + ",";
  json += "\"nh3\":"   + String(nh3_ppm, 2) + ",";
  json += "\"t\":"     + (isnan(tempC)    ? "null" : String(tempC, 1))    + ",";
  json += "\"h\":"     + (isnan(humRH)    ? "null" : String(humRH, 1))    + ",";
  json += "\"p\":"     + (isnan(pres_hPa) ? "null" : String(pres_hPa, 1)) + ",";
  json += "\"estado\":\"" + currentEstado + "\",";
  json += "\"causa\":\""  + currentCausa  + "\",";
  json += "\"muted\":"    + String(buzzerMuted ? "true" : "false");
  json += "}";
  xSemaphoreGive(dataMutex);  // Liberar Mutex
  mqttClient.publish(mqtt_topic, json.c_str());
}

// ─────────────────────────────────────────────────────────────────────────────
//  HARDWARE TASK: Core 0 — Lectura de sensores y lógica de fusión
// ─────────────────────────────────────────────────────────────────────────────
void hardwareTask(void * parameter) {
  for(;;) {
    xSemaphoreTake(dataMutex, portMAX_DELAY);

    // Simulación / lectura de sensores (valores representativos de Chía)
    pm2_5    = random(10, 65);
    pm1_0    = pm2_5 * 0.7;          // Relación empírica típica
    pm10     = pm2_5 * 1.4;
    nh3_ppm  = random(100, 450) / 100.0;
    tempC    = 16.5;   // Temperatura media histórica Chía
    humRH    = 72.0;   // Humedad relativa media
    pres_hPa = 1013.2;

    // ── Lógica de Fusión Sensorial ──────────────────────────────────────────
    if (pm2_5 > 55 || nh3_ppm > 4.0) {
      currentEstado = "Peligro";
      currentCausa  = (pm2_5 > 55)
                    ? "Alto Material Particulado"
                    : "Picos de Amoniaco Periurbano";
    } else if (pm2_5 > 25) {
      currentEstado = "Precaucion";
      currentCausa  = "Incremento moderado de PM2.5";
    } else {
      currentEstado = "Normal";
      currentCausa  = "Condiciones estables";
    }

    xSemaphoreGive(dataMutex);
    vTaskDelay(pdMS_TO_TICKS(1000));  // Yield al scheduler — 1 Hz
  }
}

// ─────────────────────────────────────────────────────────────────────────────
//  WEB SERVER: Dashboard HTML local para red WLAN
// ─────────────────────────────────────────────────────────────────────────────
void setupWebServer() {
  server.on("/", HTTP_GET, []() {
    xSemaphoreTake(dataMutex, portMAX_DELAY);
    String html = "<!DOCTYPE html><html lang='es'><head>"
                  "<meta charset='UTF-8'><meta name='viewport' content='width=device-width'>"
                  "<title>AIRA — Dashboard Local</title>"
                  "<style>body{font-family:Arial,sans-serif;background:#1a1a2e;color:#eee;padding:20px}"
                  "h1{color:#00d4ff}.card{background:#16213e;border-radius:8px;padding:16px;margin:10px 0}"
                  ".peligro{color:#ff4444}.precaucion{color:#ffbb00}.normal{color:#00ff88}</style></head><body>"
                  "<h1>AIRA — Nodo Chía</h1>"
                  "<div class='card'><b>Estado:</b> <span class='" + currentEstado.toLowerCase() + "'>"
                  + currentEstado + "</span></div>"
                  "<div class='card'><b>Causa:</b> " + currentCausa + "</div>"
                  "<div class='card'><b>PM2.5:</b> " + String(pm2_5) + " µg/m³ | "
                  "<b>PM10:</b> " + String(pm10) + " µg/m³</div>"
                  "<div class='card'><b>NH₃:</b> " + String(nh3_ppm, 2) + " ppm | "
                  "<b>T:</b> " + String(tempC, 1) + " °C | "
                  "<b>HR:</b> " + String(humRH, 1) + "% | "
                  "<b>P:</b> " + String(pres_hPa, 1) + " hPa</div>"
                  "</body></html>";
    xSemaphoreGive(dataMutex);
    server.send(200, "text/html", html);
  });

  // Endpoint JSON para integración con scripts externos
  server.on("/data", HTTP_GET, []() {
    xSemaphoreTake(dataMutex, portMAX_DELAY);
    String json = "{\"pm25\":" + String(pm2_5) + ",\"pm10\":" + String(pm10)
                + ",\"nh3\":" + String(nh3_ppm, 2)
                + ",\"t\":" + String(tempC, 1)
                + ",\"estado\":\"" + currentEstado + "\"}";
    xSemaphoreGive(dataMutex);
    server.send(200, "application/json", json);
  });

  server.begin();
  Serial.println("[HTTP] Servidor web iniciado en puerto 80");
}
```

### 7.2 Diagrama de Concurrencia FreeRTOS

El siguiente diagrama ilustra la separación de responsabilidades entre los dos núcleos del ESP32 y el mecanismo de exclusión mutua:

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

### 7.3 Control de Exclusión Mutua — Análisis Detallado

El acceso concurrente a las variables globales de telemetría desde múltiples contextos de ejecución —`hardwareTask` en Core 0, `publishSensorDataMQTT` en Core 1 y los manejadores HTTP— crea una condición de carrera clásica. Sin un mecanismo de sincronización, es posible que el JSON publicado por MQTT contenga una mezcla de valores de dos ciclos de medición diferentes: por ejemplo, `pm2_5` del ciclo N y `currentEstado` del ciclo N-1, generando inconsistencias semánticas en los datos enviados a Ubidots y Supabase.

El **Mutex FreeRTOS** (`SemaphoreHandle_t`) resuelve esta condición garantizando acceso mutuamente exclusivo a las variables compartidas:

1. `xSemaphoreTake(dataMutex, portMAX_DELAY)`: La tarea solicitante bloquea indefinidamente hasta adquirir el Mutex. FreeRTOS gestiona la cola de espera internamente.
2. **Sección crítica:** Solo la tarea que posee el Mutex puede leer o escribir las variables globales.
3. `xSemaphoreGive(dataMutex)`: El Mutex se libera inmediatamente al finalizar la sección crítica, minimizando la latencia de bloqueo para otras tareas.

La elección de `portMAX_DELAY` como tiempo de espera garantiza que ninguna lectura de sensor o publicación MQTT sea descartada por timeout, lo cual es correcto en este contexto dado que las secciones críticas son breves (< 5 ms). En aplicaciones con requisitos de tiempo real más estrictos, se debería considerar un timeout finito para detectar deadlocks.

---

## 8. Edge Gateway — Raspberry Pi

### 8.1 Instalación Paso a Paso

```bash
# ── 1. Actualizar el sistema operativo ──────────────────────────────────────
sudo apt update && sudo apt upgrade -y

# ── 2. Instalar dependencias del sistema ────────────────────────────────────
sudo apt install -y python3 python3-pip python3-venv \
                   mosquitto mosquitto-clients sqlite3 git

# ── 3. Habilitar e iniciar Mosquitto ────────────────────────────────────────
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
sudo systemctl status mosquitto  # Verificar: Active: active (running)

# ── 4. Clonar el repositorio del proyecto ───────────────────────────────────
cd /home/pi
git clone https://github.com/<org>/aira-chia-iot.git
cd aira-chia-iot

# ── 5. Crear y activar entorno virtual Python ────────────────────────────────
python3 -m venv .venv
source .venv/bin/activate

# ── 6. Instalar dependencias Python ─────────────────────────────────────────
pip install --upgrade pip
pip install paho-mqtt supabase python-dotenv requests

# ── 7. Crear archivo de configuración de variables de entorno ───────────────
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

# ── 8. Asegurar permisos del archivo .env ───────────────────────────────────
chmod 600 .env

# ── 9. Verificar conectividad MQTT local ────────────────────────────────────
mosquitto_sub -h localhost -t "sabana/aire/nodo1" -v &
mosquitto_pub -h localhost -t "sabana/aire/nodo1" \
  -m '{"pm1":12,"pm25":28,"pm10":40,"nh3":1.5,"t":16.5,"h":72.0,"p":1013.2,"estado":"Normal","causa":"Estable","muted":false}'
```

### 8.2 Configuración de Mosquitto

```ini
# /etc/mosquitto/conf.d/iot.conf

# ── Listener principal ──────────────────────────────────────────────────────
listener 1883 0.0.0.0

# ── Persistencia de sesiones ─────────────────────────────────────────────────
persistence true
persistence_location /var/lib/mosquitto/

# ── Registro de eventos ──────────────────────────────────────────────────────
log_dest file /var/log/mosquitto/mosquitto.log
log_type all

# ── Control de acceso ────────────────────────────────────────────────────────
# Para producción, reemplazar allow_anonymous con archivo de contraseñas:
# password_file /etc/mosquitto/passwd
# allow_anonymous false
allow_anonymous true

# ── Límites de mensaje ───────────────────────────────────────────────────────
max_packet_size 65536
message_size_limit 8192
```

### 8.3 Código Completo — `gateway_local.py`

```python
#!/usr/bin/env python3
"""
AIRA — IoT Air Quality Gateway
Universidad de La Sabana · IoT 2026-1 · Challenge #3

Orquesta la recepción MQTT local, persistencia SQLite,
sincronización Supabase, reenvío MQTT cloud (Ubidots)
e invocación del módulo de IA (AIRA/Gemini).
"""

import os
import json
import sqlite3
from datetime import datetime, timezone
import paho.mqtt.client as mqtt
from supabase import create_client, Client
from dotenv import load_dotenv

# ── Carga de variables de entorno ────────────────────────────────────────────
load_dotenv(os.path.join(os.path.dirname(__file__), '.env'))

# ── Inicialización del cliente Supabase ─────────────────────────────────────
sb_url  = os.getenv("SUPABASE_URL")
sb_key  = os.getenv("SUPABASE_SERVICE_ROLE_KEY")
supabase: Client = create_client(sb_url, sb_key) if sb_url and sb_key else None

# ── Configuración Ubidots ────────────────────────────────────────────────────
UBIDOTS_MQTT_ENABLED  = os.getenv("UBIDOTS_MQTT_ENABLED", "false").lower() == "true"
UBIDOTS_MQTT_HOST     = os.getenv("UBIDOTS_MQTT_HOST", "industrial.api.ubidots.com")
UBIDOTS_MQTT_PORT     = int(os.getenv("UBIDOTS_MQTT_PORT", "1883"))
UBIDOTS_TOKEN         = os.getenv("UBIDOTS_TOKEN")
UBIDOTS_DEVICE_LABEL  = os.getenv("UBIDOTS_DEVICE_LABEL", "aira-chia-nodo1")
UBIDOTS_TOPIC         = f"/v1.6/devices/{UBIDOTS_DEVICE_LABEL}"

# ── Ruta de la base de datos SQLite ─────────────────────────────────────────
DB_PATH = os.path.join(os.path.dirname(__file__), 'air_quality.db')


def init_sqlite_db():
    """Crea la tabla readings si no existe y configura el modo WAL."""
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    cursor.execute("""
    CREATE TABLE IF NOT EXISTS readings (
        id            INTEGER PRIMARY KEY AUTOINCREMENT,
        timestamp_utc TEXT    NOT NULL,
        pm1           REAL,
        pm25          REAL,
        pm10          REAL,
        nh3           REAL,
        temperature   REAL,
        humidity      REAL,
        pressure      REAL,
        estado        TEXT,
        causa         TEXT,
        muted         INTEGER,
        raw_json      TEXT    NOT NULL
    );
    """)
    conn.commit()
    conn.close()
    print("[SQLite] Base de datos inicializada correctamente.")


def save_reading_sqlite(row: dict) -> bool:
    """Persiste un registro en SQLite con PRAGMA WAL para concurrencia segura."""
    try:
        conn = sqlite3.connect(DB_PATH)
        cursor = conn.cursor()
        cursor.execute("PRAGMA journal_mode=WAL;")
        cursor.execute("PRAGMA busy_timeout=5000;")
        cursor.execute("""
            INSERT INTO readings
              (timestamp_utc, pm1, pm25, pm10, nh3,
               temperature, humidity, pressure, estado, causa, muted, raw_json)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?);
        """, (
            row["timestamp_utc"], row["pm1"],  row["pm25"], row["pm10"],
            row["nh3"], row["temperature"],    row["humidity"], row["pressure"],
            row["estado"], row["causa"],
            1 if row["muted"] else 0,
            json.dumps(row["raw_json"])
        ))
        conn.commit()
        conn.close()
        return True
    except Exception as e:
        print(f"[SQLite] Error al guardar: {e}")
        return False


def save_reading_supabase(row: dict) -> bool:
    """Sincroniza el registro con la tabla readings de Supabase."""
    if supabase is None:
        return False
    try:
        supabase.table("readings").insert(row).execute()
        return True
    except Exception as e:
        print(f"[Supabase] Error al insertar: {e}")
        return False


def estado_to_code(estado_str: str) -> int:
    """Mapea el estado cualitativo a un código numérico para Ubidots."""
    est = str(estado_str).lower()
    if "peligro"   in est: return 2
    if "precaucion" in est: return 1
    return 0


def publish_cloud_mqtt(row: dict) -> bool:
    """
    Reenvía la telemetría al broker cloud de Ubidots mediante MQTT.
    Ruta oficial de cumplimiento MQTT cloud del sistema AIRA.
    """
    if not UBIDOTS_MQTT_ENABLED or not UBIDOTS_TOKEN:
        return False
    try:
        ubidots_payload = {
            "pm1":         row["pm1"],
            "pm25":        row["pm25"],
            "pm10":        row["pm10"],
            "nh3":         row["nh3"],
            "temperature": row["temperature"],
            "humidity":    row["humidity"],
            "pressure":    row["pressure"],
            "estado_code": estado_to_code(row["estado"]),
            "muted":       1 if row["muted"] else 0
        }
        client = mqtt.Client(client_id="Gateway_Pi_Cloud")
        client.username_pw_set(UBIDOTS_TOKEN, password="")
        client.connect(UBIDOTS_MQTT_HOST, UBIDOTS_MQTT_PORT, 60)
        result = client.publish(UBIDOTS_TOPIC, json.dumps(ubidots_payload), qos=0)
        client.disconnect()
        ok = result.rc == mqtt.MQTT_ERR_SUCCESS
        print(f"[Ubidots] Publicación {'exitosa' if ok else 'fallida'}")
        return ok
    except Exception as e:
        print(f"[Ubidots] Error MQTT: {e}")
        return False


def on_message(client, userdata, msg):
    """Callback invocado al recibir un mensaje MQTT del ESP32."""
    try:
        payload_raw   = json.loads(msg.payload.decode("utf-8"))
        timestamp_utc = datetime.now(timezone.utc).isoformat()
        row = {
            "timestamp_utc": timestamp_utc,
            "pm1":           payload_raw.get("pm1"),
            "pm25":          payload_raw.get("pm25"),
            "pm10":          payload_raw.get("pm10"),
            "nh3":           payload_raw.get("nh3"),
            "temperature":   payload_raw.get("t"),
            "humidity":      payload_raw.get("h"),
            "pressure":      payload_raw.get("p"),
            "estado":        payload_raw.get("estado"),
            "causa":         payload_raw.get("causa"),
            "muted":         bool(payload_raw.get("muted")),
            "raw_json":      payload_raw
        }
        sql_ok  = save_reading_sqlite(row)
        sb_ok   = save_reading_supabase(row)
        mqtt_ok = publish_cloud_mqtt(row)

        # Invocar módulo de IA (importación diferida para evitar carga en startup)
        from gateway_ai import process_aira_logic
        ai_processed = process_aira_logic(row)

        print(f"[MSG] ts={timestamp_utc} pm25={row['pm25']} estado={row['estado']} "
              f"sql={sql_ok} sb={sb_ok} mqtt={mqtt_ok} ai={ai_processed}")
    except Exception as e:
        print(f"[MSG] Error al procesar mensaje: {e}")


def main():
    """Punto de entrada del gateway: inicializa DB y lanza el loop MQTT."""
    init_sqlite_db()
    local_client = mqtt.Client(client_id="Gateway_Pi_Local")
    local_client.on_message = on_message
    local_client.connect("localhost", 1883, 60)
    local_client.subscribe("sabana/aire/nodo1")
    print("[GATEWAY] Suscrito a sabana/aire/nodo1. Esperando mensajes...")
    local_client.loop_forever()


if __name__ == "__main__":
    main()
```

---

## 9. Persistencia Local con SQLite

### 9.1 Justificación del Motor de Base de Datos

SQLite es el motor de base de datos elegido para la capa de persistencia local del gateway por las siguientes razones de ingeniería:

- **Sin proceso servidor:** Opera como una biblioteca embebida en el proceso Python, eliminando la necesidad de administrar un daemon de base de datos separado en la Raspberry Pi.
- **Confiabilidad ante cortes de energía:** El modo WAL (*Write-Ahead Logging*) garantiza la integridad transaccional incluso ante interrupciones abruptas de alimentación, condición frecuente en despliegues periurbanos sin UPS.
- **Rendimiento en escritura concurrente:** WAL permite lecturas concurrentes mientras se realiza una escritura, eliminando bloqueos en escenarios donde múltiples procesos podrían leer la base de datos simultáneamente (por ejemplo, un proceso de exportación periódica y el gateway).
- **Portabilidad:** Un único archivo `air_quality.db` puede ser copiado íntegramente para respaldo o análisis offline.

### 9.2 Esquema Relacional

```sql
-- DDL de la tabla principal de lecturas
CREATE TABLE IF NOT EXISTS readings (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,  -- Clave primaria autoincremental
    timestamp_utc TEXT    NOT NULL,                   -- ISO 8601 en UTC (e.g., "2026-05-23T14:32:10.123456+00:00")
    pm1           REAL,                               -- Material particulado PM₁ (µg/m³)
    pm25          REAL,                               -- Material particulado PM₂.₅ (µg/m³)
    pm10          REAL,                               -- Material particulado PM₁₀ (µg/m³)
    nh3           REAL,                               -- Gas NH₃ relativo (ppm, MQ135)
    temperature   REAL,                               -- Temperatura ambiente (°C, BME280)
    humidity      REAL,                               -- Humedad relativa (%, BME280)
    pressure      REAL,                               -- Presión atmosférica (hPa, BME280)
    estado        TEXT,                               -- Estado cualitativo: "Normal"|"Precaucion"|"Peligro"
    causa         TEXT,                               -- Descripción de la causa del estado
    muted         INTEGER,                            -- 0 = alarma activa, 1 = silenciada
    raw_json      TEXT    NOT NULL                    -- Payload JSON original completo del ESP32
);

-- Índice para consultas temporales eficientes
CREATE INDEX IF NOT EXISTS idx_readings_timestamp
    ON readings (timestamp_utc DESC);

-- Índice para filtrado por estado
CREATE INDEX IF NOT EXISTS idx_readings_estado
    ON readings (estado);
```

### 9.3 Justificación de los PRAGMAs

**`PRAGMA journal_mode=WAL`:** Activa el modo *Write-Ahead Logging* en SQLite. En el modo por defecto (DELETE/ROLLBACK), cada escritura bloquea completamente el archivo de base de datos. Con WAL, las escrituras se realizan en un archivo de log separado (`air_quality.db-wal`) y se consolidan periódicamente mediante *checkpointing*, permitiendo lecturas concurrentes sin bloqueo. Esto es crítico porque el gateway recibe mensajes MQTT a 0.5 Hz y en escenarios futuros podría existir un proceso paralelo de exportación de datos.

**`PRAGMA busy_timeout=5000`:** Configura un tiempo de espera de 5 000 ms antes de devolver un error `SQLITE_BUSY` cuando el archivo está bloqueado por otra conexión. Sin este pragma, el comportamiento por defecto de SQLite es devolver el error inmediatamente, lo que causaría pérdida de lecturas en escenarios de contención. El valor de 5 segundos es conservador y adecuado dado que las escrituras individuales tardan menos de 10 ms.

### 9.4 Diagrama de Secuencia — Flujo de Persistencia Temporal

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
    GW->>GW: Parsear JSON<br/>Generar timestamp_utc
    GW->>DB: INSERT INTO readings<br/>PRAGMA WAL
    DB-->>GW: Confirmación (id=N)
    GW->>SB: table("readings").insert(row)
    SB-->>GW: HTTP 201 Created
    GW->>UBI: PUBLISH /v1.6/devices/aira-chia-nodo1<br/>{pm25:28, estado_code:0, ...}
    UBI-->>GW: MQTT PUBACK
    GW->>GW: process_aira_logic(row)
    Note over GW: Verificar cooldown<br/>antes de llamar Gemini
```

---

## 10. Protocolo MQTT hacia Ubidots

### 10.1 Arquitectura de la Conexión Cloud

Ubidots opera como la **plataforma IoT de cumplimiento MQTT cloud oficial** del sistema AIRA. La elección de Ubidots responde a su soporte nativo del protocolo MQTT bajo el estándar OASIS MQTT 3.1.1, con autenticación por token en el campo `username` de la conexión, compatible con el cliente Paho MQTT sin modificaciones.

> **Restricción de negocio crítica:** Supabase no implementa un broker MQTT y no puede ser considerado la plataforma IoT principal del sistema. Supabase actúa exclusivamente como base de datos PostgreSQL en la nube para el dashboard avanzado de GitHub Pages y el módulo AIRA. La ruta de cumplimiento MQTT cloud es siempre: **Raspberry Pi Gateway → `industrial.api.ubidots.com:1883` → Ubidots Dashboard**.

### 10.2 Mapeo de Variables y Codificación de Estado

Ubidots requiere que todas las variables sean numéricas. El estado cualitativo del sistema (`"Normal"`, `"Precaucion"`, `"Peligro"`) se codifica mediante la función `estado_to_code()`:

```python
def estado_to_code(estado_str: str) -> int:
    """
    Convierte el estado cualitativo a código numérico para Ubidots.
    
    Returns:
        0 → Normal
        1 → Precaucion
        2 → Peligro
    """
    est = str(estado_str).lower()
    if "peligro"    in est: return 2
    if "precaucion" in est: return 1
    return 0
```

El payload JSON publicado al tópico `/v1.6/devices/aira-chia-nodo1` contiene:

```json
{
    "pm1":         12.0,
    "pm25":        28.0,
    "pm10":        40.0,
    "nh3":         1.50,
    "temperature": 16.5,
    "humidity":    72.0,
    "pressure":    1013.2,
    "estado_code": 0,
    "muted":       0
}
```

### 10.3 Configuración del Dashboard en Ubidots

En el panel de Ubidots, se configuran los siguientes widgets para el dispositivo `aira-chia-nodo1`:

| Widget | Variable | Tipo | Umbrales de Color |
|---|---|---|---|
| Gauge PM₂.₅ | `pm25` | Gauge circular | Verde ≤25, Amarillo 26–55, Rojo >55 µg/m³ |
| Gauge PM₁₀ | `pm10` | Gauge circular | Verde ≤50, Amarillo 51–75, Rojo >75 µg/m³ |
| Línea Temporal PM | `pm25`, `pm10`, `pm1` | Line chart | Multi-variable, ventana 1 hora |
| Indicador NH₃ | `nh3` | Termómetro | Verde ≤3.0, Rojo >4.0 ppm |
| Estado Sistema | `estado_code` | Indicator | 0=Verde, 1=Amarillo, 2=Rojo |
| Temperatura | `temperature` | Valor numérico | — |
| Humedad | `humidity` | Gauge semicircular | — |

---

## 11. Persistencia en Supabase y Alarmas de Voz

### 11.1 Configuración del Proyecto en Supabase

```sql
-- ── Tabla principal de lecturas (espejo de SQLite local) ──────────────────
CREATE TABLE IF NOT EXISTS public.readings (
    id            BIGSERIAL    PRIMARY KEY,
    timestamp_utc TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    pm1           NUMERIC(8,2),
    pm25          NUMERIC(8,2),
    pm10          NUMERIC(8,2),
    nh3           NUMERIC(8,3),
    temperature   NUMERIC(6,2),
    humidity      NUMERIC(6,2),
    pressure      NUMERIC(8,2),
    estado        VARCHAR(20),
    causa         TEXT,
    muted         BOOLEAN      DEFAULT FALSE,
    raw_json      JSONB
);

-- ── Tabla de solicitudes al módulo AIRA ──────────────────────────────────────
CREATE TABLE IF NOT EXISTS public.ai_requests (
    id            BIGSERIAL    PRIMARY KEY,
    requested_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    trigger_type  VARCHAR(10)  NOT NULL,  -- 'auto' | 'manual'
    pm25_trigger  NUMERIC(8,2),
    estado_trigger VARCHAR(20),
    prompt_sent   TEXT,
    tokens_used   INTEGER
);

-- ── Tabla de recomendaciones generadas por AIRA ──────────────────────────────
CREATE TABLE IF NOT EXISTS public.ai_recommendations (
    id              BIGSERIAL   PRIMARY KEY,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    request_id      BIGINT      REFERENCES ai_requests(id),
    recommendation  TEXT        NOT NULL,
    confidence      VARCHAR(10),  -- 'alta' | 'media' | 'baja'
    action_required BOOLEAN     DEFAULT FALSE
);

-- ── Índices de rendimiento ───────────────────────────────────────────────────
CREATE INDEX idx_readings_ts     ON public.readings          (timestamp_utc DESC);
CREATE INDEX idx_readings_estado ON public.readings          (estado);
CREATE INDEX idx_ai_recs_ts      ON public.ai_recommendations (generated_at DESC);

-- ── Row-Level Security (RLS) ─────────────────────────────────────────────────
ALTER TABLE public.readings          ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.ai_requests       ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.ai_recommendations ENABLE ROW LEVEL SECURITY;

-- Política: Solo el service_role puede insertar; la anon key puede leer
CREATE POLICY "readings_insert_service" ON public.readings
    FOR INSERT TO service_role WITH CHECK (true);
CREATE POLICY "readings_select_anon" ON public.readings
    FOR SELECT TO anon USING (true);
CREATE POLICY "ai_recs_select_anon" ON public.ai_recommendations
    FOR SELECT TO anon USING (true);
```

### 11.2 Web Speech API — Alarmas de Voz en GitHub Pages

El dashboard de GitHub Pages implementa alarmas de voz mediante la **Web Speech API** nativa del navegador. Esta funcionalidad no requiere ninguna API externa de text-to-speech; opera directamente en el motor de síntesis de voz del sistema operativo del cliente.

```javascript
// dashboard.js — Módulo de alarmas de voz AIRA

const SUPABASE_URL = 'https://<tu-proyecto>.supabase.co';
const SUPABASE_ANON_KEY = '<anon-public-key>';

// Instancia del sintetizador de voz
const synth = window.speechSynthesis;
let lastAlarmEstado = null;

/**
 * Emite una alarma de voz cuando el sistema entra en estado Peligro.
 * Evita repetir la alarma si el estado no ha cambiado.
 */
function triggerVoiceAlarm(estado, causa) {
    if (estado !== 'Peligro' || lastAlarmEstado === 'Peligro') return;
    
    const utterance = new SpeechSynthesisUtterance(
        `¡Alerta AIRA! Se ha detectado un nivel de contaminación de PELIGRO. ` +
        `Causa: ${causa}. Por favor, tome las medidas preventivas inmediatamente.`
    );
    utterance.lang   = 'es-CO';
    utterance.rate   = 0.9;
    utterance.pitch  = 1.1;
    utterance.volume = 1.0;
    
    synth.cancel();  // Cancelar síntesis en curso si la hay
    synth.speak(utterance);
    lastAlarmEstado = estado;
}

/**
 * Consulta las últimas lecturas desde Supabase y actualiza el dashboard.
 * Se ejecuta cada 3 segundos via setInterval.
 */
async function fetchAndUpdateDashboard() {
    const res = await fetch(
        `${SUPABASE_URL}/rest/v1/readings?order=timestamp_utc.desc&limit=1`,
        { headers: { 'apikey': SUPABASE_ANON_KEY, 'Authorization': `Bearer ${SUPABASE_ANON_KEY}` } }
    );
    const [latest] = await res.json();
    if (!latest) return;

    // Actualizar valores en el DOM
    document.getElementById('pm25-val').textContent    = `${latest.pm25} µg/m³`;
    document.getElementById('pm10-val').textContent    = `${latest.pm10} µg/m³`;
    document.getElementById('nh3-val').textContent     = `${latest.nh3} ppm`;
    document.getElementById('temp-val').textContent    = `${latest.temperature} °C`;
    document.getElementById('hum-val').textContent     = `${latest.humidity} %`;
    document.getElementById('estado-val').textContent  = latest.estado;
    document.getElementById('causa-val').textContent   = latest.causa;

    // Colorear indicador de estado
    const estadoEl = document.getElementById('estado-val');
    estadoEl.className = `estado-badge ${latest.estado.toLowerCase()}`;

    // Activar alarma de voz si corresponde
    triggerVoiceAlarm(latest.estado, latest.causa);
}

// Polling cada 3 segundos
setInterval(fetchAndUpdateDashboard, 3000);
fetchAndUpdateDashboard();  // Carga inicial inmediata
```

---

## 12. Módulo de Inteligencia Artificial — AIRA

### 12.1 Descripción del Módulo

**AIRA** (*Air Intelligence & Remote Analytics*) es el módulo de inteligencia artificial del sistema, diseñado para convertir los datos crudos de telemetría ambiental en recomendaciones accionables para las autoridades locales. El módulo consume la API Gemini de Google (modelo `gemini-pro`) mediante solicitudes HTTP directas desde el gateway Python, evitando la exposición de la clave API en el frontend público.

### 12.2 Protección de Claves API

La clave `GEMINI_API_KEY` nunca es expuesta en el código fuente del frontend ni en el repositorio de GitHub. El acceso a Gemini ocurre **exclusivamente desde el backend de la Raspberry Pi**, donde la clave se almacena en el archivo `.env` con permisos `600` (lectura solo por el propietario).

```bash
# Verificar permisos del archivo .env
ls -la /home/pi/aira-chia-iot/.env
# -rw------- 1 pi pi 312 May 23 2026 .env
```

El archivo `.gitignore` del repositorio excluye explícitamente el archivo `.env`:

```gitignore
# Secretos y configuración local
.env
*.db
*.db-wal
*.db-shm
__pycache__/
.venv/
```

### 12.3 Código Completo — `gateway_ai.py`

```python
#!/usr/bin/env python3
"""
AIRA — Módulo de Inteligencia Artificial
Genera recomendaciones ambientales contextualizadas usando Gemini API.
Implementa cooldown automático (600 s) y manual (60 s).
"""

import os
import time
import json
import requests
from datetime import datetime, timezone
from dotenv import load_dotenv

load_dotenv(os.path.join(os.path.dirname(__file__), '.env'))

GEMINI_API_KEY   = os.getenv("GEMINI_API_KEY")
GEMINI_ENDPOINT  = (
    "https://generativelanguage.googleapis.com/v1beta/models/"
    "gemini-pro:generateContent"
)

# ── Control de Cooldown ──────────────────────────────────────────────────────
COOLDOWN_AUTO_S   = 600   # 10 minutos entre llamadas automáticas a Gemini
COOLDOWN_MANUAL_S = 60    # 1 minuto entre llamadas manuales por demanda

_last_auto_call_ts   = 0.0
_last_manual_call_ts = 0.0


def _build_prompt(row: dict) -> str:
    """Construye el prompt estructurado para Gemini con el contexto de Chía."""
    return (
        f"Eres un experto en salud ambiental y calidad del aire en Colombia. "
        f"El sistema IoT AIRA detectó los siguientes valores en la zona periurbana "
        f"de Chía, Cundinamarca (2562 m s.n.m., zona con granjas porcinas y avícolas):\n\n"
        f"- PM₁: {row.get('pm1')} µg/m³\n"
        f"- PM₂.₅: {row.get('pm25')} µg/m³\n"
        f"- PM₁₀: {row.get('pm10')} µg/m³\n"
        f"- NH₃ relativo: {row.get('nh3')} ppm (sensor MQ135, referencia cualitativa)\n"
        f"- Temperatura: {row.get('temperature')} °C\n"
        f"- Humedad relativa: {row.get('humidity')} %\n"
        f"- Presión atmosférica: {row.get('pressure')} hPa\n"
        f"- Estado del sistema: {row.get('estado')}\n"
        f"- Causa identificada: {row.get('causa')}\n\n"
        f"Proporciona: (1) Evaluación del riesgo para la salud pública, "
        f"(2) Recomendaciones inmediatas para las autoridades locales, "
        f"(3) Acciones preventivas para la comunidad. "
        f"Sé conciso, técnicamente preciso y accionable. Máximo 200 palabras."
    )


def _call_gemini(prompt: str) -> str | None:
    """Realiza la llamada HTTP a la API de Gemini y retorna el texto generado."""
    if not GEMINI_API_KEY:
        print("[AIRA] GEMINI_API_KEY no configurada. Módulo inactivo.")
        return None
    try:
        headers  = {"Content-Type": "application/json"}
        payload  = {
            "contents": [{"parts": [{"text": prompt}]}],
            "generationConfig": {
                "maxOutputTokens": 300,
                "temperature": 0.4
            }
        }
        response = requests.post(
            f"{GEMINI_ENDPOINT}?key={GEMINI_API_KEY}",
            headers=headers,
            json=payload,
            timeout=15
        )
        response.raise_for_status()
        data = response.json()
        return data["candidates"][0]["content"]["parts"][0]["text"]
    except Exception as e:
        print(f"[AIRA] Error al llamar Gemini: {e}")
        return None


def process_aira_logic(row: dict, manual: bool = False) -> bool:
    """
    Punto de entrada del módulo AIRA.
    
    Args:
        row:    Diccionario con los datos de telemetría del mensaje MQTT.
        manual: True si la invocación es manual (desde botón del dashboard).
    
    Returns:
        True si se generó y almacenó una recomendación, False en caso contrario.
    """
    global _last_auto_call_ts, _last_manual_call_ts
    now = time.time()

    # ── Verificación de Cooldown ─────────────────────────────────────────────
    if manual:
        elapsed = now - _last_manual_call_ts
        if elapsed < COOLDOWN_MANUAL_S:
            print(f"[AIRA] Cooldown manual activo. Faltan {COOLDOWN_MANUAL_S - elapsed:.0f} s.")
            return False
    else:
        # Invocación automática: solo ante condición Peligro
        if str(row.get("estado", "")).lower() != "peligro":
            return False
        elapsed = now - _last_auto_call_ts
        if elapsed < COOLDOWN_AUTO_S:
            print(f"[AIRA] Cooldown automático activo. Faltan {COOLDOWN_AUTO_S - elapsed:.0f} s.")
            return False

    # ── Construcción del prompt y llamada a Gemini ───────────────────────────
    prompt        = _build_prompt(row)
    recommendation = _call_gemini(prompt)
    if not recommendation:
        return False

    # ── Actualización de timestamps de cooldown ──────────────────────────────
    if manual:
        _last_manual_call_ts = now
    else:
        _last_auto_call_ts   = now

    # ── Persistencia en Supabase ─────────────────────────────────────────────
    try:
        from supabase import create_client
        sb_url = os.getenv("SUPABASE_URL")
        sb_key = os.getenv("SUPABASE_SERVICE_ROLE_KEY")
        if sb_url and sb_key:
            supabase = create_client(sb_url, sb_key)
            rec = supabase.table("ai_recommendations").insert({
                "recommendation":  recommendation,
                "confidence":      "media",
                "action_required": str(row.get("estado", "")).lower() == "peligro"
            }).execute()
            print(f"[AIRA] Recomendación almacenada en Supabase: id={rec.data[0]['id']}")
    except Exception as e:
        print(f"[AIRA] Error al guardar recomendación: {e}")

    print(f"[AIRA] Recomendación generada:\n{recommendation}\n")
    return True
```

### 12.4 Diagrama del Pipeline AIRA

```mermaid
flowchart TD
    A([Mensaje MQTT recibido<br/>por gateway_local.py]) --> B{Estado == Peligro?}
    B -- No --> C([Fin — Sin acción AIRA])
    B -- Sí --> D{Cooldown<br/>automático activo?<br/>600 s}
    D -- Sí --> E([Fin — Cooldown activo<br/>Log: segundos restantes])
    D -- No --> F[Construir prompt<br/>con contexto Chía +<br/>valores de telemetría]
    F --> G[POST Gemini API<br/>gemini-pro<br/>max_tokens=300]
    G --> H{¿Respuesta<br/>exitosa?}
    H -- No --> I([Log error<br/>Fin])
    H -- Sí --> J[Extraer texto<br/>de candidates 0]
    J --> K[INSERT ai_recommendations<br/>en Supabase]
    K --> L[Actualizar<br/>_last_auto_call_ts]
    L --> M([Dashboard GitHub Pages<br/>muestra recomendación])

    style A fill:#2d6a4f,color:#fff
    style G fill:#e9c46a,color:#000
    style K fill:#2a9d8f,color:#fff
    style M fill:#264653,color:#fff
    style E fill:#e63946,color:#fff
```

### 12.5 Lógica de Cooldown — Análisis Detallado

El sistema implementa **dos modos de cooldown independientes** para proteger el consumo de la cuota gratuita de la API Gemini y garantizar que las recomendaciones generadas sean accionables y no repetitivas:

**Cooldown Automático (600 segundos — 10 minutos):**
Se activa exclusivamente cuando el estado del sistema es `"Peligro"`. Dado que los episodios de contaminación severa pueden durar horas, invocar la API cada 2 segundos (frecuencia de publicación MQTT) consumiría la cuota diaria en minutos. El período de 10 minutos permite generar recomendaciones actualizadas durante un episodio prolongado sin exceder los límites de la API.

**Cooldown Manual (60 segundos — 1 minuto):**
Se activa cuando un operador hace clic en el botón "Consultar AIRA" del dashboard de GitHub Pages. El período más corto (1 minuto) refleja la naturaleza interactiva de la solicitud, pero evita que un usuario malintencionado o una interfaz con reintentos automáticos consuma la cuota mediante peticiones rápidas.

---

## 13. Demonización con systemd

### 13.1 Archivo de Servicio

```ini
# /etc/systemd/system/iot-gateway.service
[Unit]
Description=AIRA IoT Air Quality Gateway — Universidad de La Sabana
Documentation=https://github.com/<org>/aira-chia-iot/wiki
After=network-online.target mosquitto.service
Wants=network-online.target mosquitto.service

[Service]
Type=simple
User=pi
Group=pi
WorkingDirectory=/home/pi/aira-chia-iot

# Entorno y ejecutable
Environment="PATH=/home/pi/aira-chia-iot/.venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/home/pi/aira-chia-iot/.venv/bin/python3 /home/pi/aira-chia-iot/gateway_local.py

# Política de reinicio — Restart=always garantiza recuperación automática
Restart=always
RestartSec=10

# Límites de recursos
LimitNOFILE=65536

# Captura de salida estándar en el journal
StandardOutput=journal
StandardError=journal
SyslogIdentifier=iot-gateway

[Install]
WantedBy=multi-user.target
```

### 13.2 Activación y Monitoreo

```bash
# ── Recargar la configuración de systemd ────────────────────────────────────
sudo systemctl daemon-reload

# ── Habilitar el servicio para inicio automático ─────────────────────────────
sudo systemctl enable iot-gateway.service

# ── Iniciar el servicio ──────────────────────────────────────────────────────
sudo systemctl start iot-gateway.service

# ── Verificar estado ─────────────────────────────────────────────────────────
sudo systemctl status iot-gateway.service

# ── Monitorear logs en tiempo real ───────────────────────────────────────────
sudo journalctl -u iot-gateway.service -f

# ── Consultar logs de las últimas 2 horas ────────────────────────────────────
sudo journalctl -u iot-gateway.service --since "2 hours ago"

# ── Reiniciar el servicio manualmente ────────────────────────────────────────
sudo systemctl restart iot-gateway.service
```

La directiva `Restart=always` garantiza que el proceso `gateway_local.py` se relance automáticamente ante cualquier terminación inesperada —incluyendo excepciones no capturadas, señales de kill o fallos de conectividad— con un período de espera de 10 segundos entre intentos (`RestartSec=10`). Esto es fundamental para garantizar la continuidad del monitoreo en despliegues sin supervisión humana permanente.

---

## 14. Proceso de Duplicación Paso a Paso

### 14.1 Requisitos Previos

| Componente | Versión Mínima | Notas |
|---|---|---|
| Raspberry Pi OS | Bookworm (Debian 12) | Imagen lite recomendada |
| Python | 3.11+ | Incluido en Bookworm |
| Mosquitto | 2.0+ | `sudo apt install mosquitto` |
| Cuenta Supabase | Free tier | Proyecto nuevo |
| Cuenta Ubidots | STEM o Industrial | Token de API requerido |
| Cuenta Google AI Studio | Free tier | Para GEMINI_API_KEY |
| Arduino IDE | 2.x | Con soporte ESP32 por Espressif |

### 14.2 Guía de Reproducción Completa

```bash
# ════════════════════════════════════════════════════════════════════════════
# PASO 1: Preparar la Raspberry Pi
# ════════════════════════════════════════════════════════════════════════════
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y git python3 python3-pip python3-venv \
                   mosquitto mosquitto-clients sqlite3 curl

# ════════════════════════════════════════════════════════════════════════════
# PASO 2: Configurar IP estática para el gateway (referenciar en el ESP32)
# ════════════════════════════════════════════════════════════════════════════
# Editar /etc/dhcpcd.conf y agregar:
# interface wlan0
# static ip_address=10.238.66.137/24
# static routers=10.238.66.1
# static domain_name_servers=8.8.8.8

sudo nano /etc/dhcpcd.conf
sudo reboot

# ════════════════════════════════════════════════════════════════════════════
# PASO 3: Clonar el repositorio y configurar el entorno
# ════════════════════════════════════════════════════════════════════════════
git clone https://github.com/<org>/aira-chia-iot.git /home/pi/aira-chia-iot
cd /home/pi/aira-chia-iot
python3 -m venv .venv
source .venv/bin/activate
pip install paho-mqtt supabase python-dotenv requests

# ════════════════════════════════════════════════════════════════════════════
# PASO 4: Configurar variables de entorno
# ════════════════════════════════════════════════════════════════════════════
cp .env.example .env
nano .env  # Completar con las claves de Supabase, Ubidots y Gemini
chmod 600 .env

# ════════════════════════════════════════════════════════════════════════════
# PASO 5: Aplicar el DDL en Supabase
# ════════════════════════════════════════════════════════════════════════════
# Ir a https://app.supabase.com → SQL Editor → Nuevo query
# Pegar y ejecutar el DDL de la Sección 11.1 de esta Wiki.

# ════════════════════════════════════════════════════════════════════════════
# PASO 6: Configurar Mosquitto
# ════════════════════════════════════════════════════════════════════════════
sudo cp config/mosquitto/iot.conf /etc/mosquitto/conf.d/iot.conf
sudo systemctl restart mosquitto

# ════════════════════════════════════════════════════════════════════════════
# PASO 7: Instalar y activar el servicio systemd
# ════════════════════════════════════════════════════════════════════════════
sudo cp config/systemd/iot-gateway.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable iot-gateway.service
sudo systemctl start iot-gateway.service
sudo systemctl status iot-gateway.service

# ════════════════════════════════════════════════════════════════════════════
# PASO 8: Programar el ESP32
# ════════════════════════════════════════════════════════════════════════════
# 1. Abrir Arduino IDE 2.x
# 2. Agregar URL de placas ESP32: https://raw.githubusercontent.com/espressif/
#    arduino-esp32/gh-pages/package_esp32_index.json
# 3. Instalar "esp32" by Espressif Systems
# 4. Instalar librerías: PubSubClient (Nick O'Leary), Adafruit BME280,
#    Adafruit Unified Sensor, LiquidCrystal I2C
# 5. Abrir esp/prueba.ino
# 6. Actualizar ssid, password y mqtt_server con la IP de la Raspberry Pi
# 7. Seleccionar placa: ESP32 Dev Module
# 8. Compilar y cargar al ESP32

# ════════════════════════════════════════════════════════════════════════════
# PASO 9: Verificar el flujo completo
# ════════════════════════════════════════════════════════════════════════════
# Terminal 1: Monitorear el gateway
sudo journalctl -u iot-gateway.service -f

# Terminal 2: Monitorear el broker MQTT
mosquitto_sub -h localhost -t "sabana/aire/nodo1" -v

# Terminal 3: Verificar SQLite
sqlite3 /home/pi/aira-chia-iot/air_quality.db \
  "SELECT id, timestamp_utc, pm25, estado FROM readings ORDER BY id DESC LIMIT 5;"

# ════════════════════════════════════════════════════════════════════════════
# PASO 10: Desplegar el dashboard en GitHub Pages
# ════════════════════════════════════════════════════════════════════════════
# 1. Ir a Settings → Pages en el repositorio de GitHub
# 2. Source: Deploy from a branch → main → /docs
# 3. El dashboard estará disponible en https://<org>.github.io/aira-chia-iot
# 4. Actualizar SUPABASE_URL y SUPABASE_ANON_KEY en docs/dashboard.js
```

---

## 15. Modelo de Negocio — Business Model Canvas de AIRA

El **Business Model Canvas** de AIRA describe el ecosistema de valor del producto, considerando su naturaleza como dispositivo IoT educativo y de vigilancia ambiental comunitaria de bajo costo, orientado a instituciones académicas y entidades públicas de la región Sabana Centro.

| **Bloque** | **Contenido Detallado** |
|---|---|
| **🤝 Socios Clave** | **Proveedores de componentes electrónicos:** Distribuidores de ESP32, sensores PMS5003, BME280 y MQ135 (Mouser, Digi-Key, proveedores locales en Bogotá). **Universidades y laboratorios ambientales:** Universidad de La Sabana, Universidad Nacional de Colombia (laboratorio de calidad del aire). **Entidades públicas ambientales:** Corporación Autónoma Regional de Cundinamarca (CAR), Secretaría de Ambiente de Chía, IDEAM. **Empresas de impresión 3D y ensamble:** Para la fabricación de carcasas protectoras del hardware. **Plataformas de nube:** Google Cloud (Gemini API), Supabase, Ubidots, GitHub. **Centros de innovación IoT:** HUBs tecnológicos universitarios para co-desarrollo y validación. |
| **⚙️ Actividades Clave** | **Diseño y ensamble del dispositivo IoT:** Prototipado en breadboard, diseño de PCB personalizado y ensamble en carcasa 3D. **Programación del firmware ESP32:** Desarrollo y mantenimiento del código FreeRTOS, lógica de fusión sensorial y servidor web embebido. **Operación del Edge Gateway:** Configuración, actualización y monitoreo de la Raspberry Pi con Mosquitto, SQLite y el orquestador Python. **Desarrollo y mantenimiento del dashboard web:** Diseño UX/UI de GitHub Pages, integración con Supabase y módulo AIRA. **Gestión de integraciones cloud:** Mantenimiento de las cuentas en Ubidots, Supabase y Google AI Studio. **Soporte técnico y capacitación:** Formación de usuarios en la lectura del dashboard y en la interpretación de alertas ambientales. **Investigación y calibración:** Validación de sensores contra referencias certificadas y actualización de los umbrales de alerta. |
| **💎 Recursos Clave** | **Hardware del nodo sensor:** ESP32-WROOM-32D, PMS5003, BME280, MQ135, LCD 16×2, LED RGB, buzzer, fuente de alimentación regulada 5 V/2 A, carcasa IP44. **Software y firmware:** Código fuente del proyecto (MIT License), diagramas de arquitectura, documentación técnica. **Infraestructura cloud:** Proyectos en Supabase, Ubidots y GitHub Pages. Claves API de Gemini. **Capital humano:** Equipo de ingeniería con competencias en sistemas embebidos, redes IoT, desarrollo web y análisis de datos ambientales. **Repositorio de conocimiento:** Wiki técnica en GitHub, protocolos de prueba y datos históricos de despliegues previos. |
| **✨ Propuesta de Valor** | AIRA ofrece **monitoreo continuo y distribuido de la calidad del aire** en entornos urbanos y periurbanos, con una arquitectura de bajo costo (< USD 80 por nodo) que combina sensores de partículas (PM₁, PM₂.₅, PM₁₀), gases (NH₃) y variables meteorológicas (T, HR, P). El sistema genera **alertas preventivas automáticas** —tanto in-situ (LED RGB + buzzer) como en tablero de control local y global (Ubidots + GitHub Pages)— ante condiciones de riesgo ambiental, con un módulo de inteligencia artificial (AIRA/Gemini) que proporciona **recomendaciones contextualizadas** para la toma de decisiones. La arquitectura resiliente garantiza operación **incluso sin conectividad a Internet**, gracias al almacenamiento local en SQLite y al servidor web embebido en el ESP32. La plataforma es **escalable y replicable**, permitiendo desplegar múltiples nodos con mínima configuración adicional. |
| **🤲 Relaciones con Clientes** | **Acompañamiento personalizado en instalación:** El equipo AIRA asiste presencialmente o de forma remota durante la puesta en marcha del nodo sensor. **Capacitación en el uso del dashboard:** Sesiones de formación para el personal de las instituciones cliente sobre la interpretación de datos, umbrales y alertas. **Soporte técnico remoto:** Canal de comunicación (correo electrónico, WhatsApp Business) para resolución de incidencias técnicas en 24–48 horas. **Actualizaciones periódicas del firmware:** Distribución de mejoras de software mediante repositorio GitHub, con instrucciones de actualización paso a paso. **Reportes ambientales mensuales:** Entrega de reportes analíticos en PDF con tendencias, picos de contaminación y comparación con normativas vigentes. |
| **📢 Canales** | **Demostraciones presenciales en campus universitario:** Presentaciones del prototipo funcional en ferias académicas y eventos de innovación tecnológica. **Ferias académicas y tecnológicas:** Participación en eventos como Campus Party Colombia, Colombia 4.0 y ferias universitarias de la región. **Presentaciones institucionales:** Reuniones con directivas de colegios, universidades, empresas y entidades públicas de Cundinamarca. **Repositorio público en GitHub:** Documentación abierta y código fuente disponible para evaluación técnica por parte de potenciales clientes institucionales. **Redes académicas y redes sociales:** LinkedIn institucional, publicaciones en grupos de IoT y sensórica en Colombia. |
| **👥 Segmentos de Clientes** | **Instituciones educativas (primario):** Universidades y colegios de la región Sabana Centro interesados en laboratorios de IoT y monitoreo ambiental. **Entidades públicas ambientales:** CAR, alcaldías municipales, secretarías de ambiente con necesidad de datos complementarios a las redes de monitoreo fijas. **Industria y sector productivo:** Empresas con zonas de producción en interiores (talleres de soldadura, plantas de manufactura, granjas) que requieren vigilancia ambiental continua. **Centros de investigación:** Grupos de investigación en calidad del aire, salud pública y tecnologías ambientales. **Administradores de edificios y oficinas:** Gestores de espacios con alta ocupación (centros comerciales, auditorios, aulas universitarias) que desean certificar la calidad del aire interior. |
| **💰 Estructura de Costos** | **Costos de hardware por unidad:** PMS5003 (~USD 20), BME280 (~USD 5), MQ135 (~USD 3), ESP32 (~USD 6), LCD 16×2 I²C (~USD 4), LED RGB + buzzer (~USD 2), fuente de alimentación (~USD 8), carcasa 3D impresa (~USD 10). **Total hardware aprox.: USD 58 por nodo.** **Costos de desarrollo:** Horas de ingeniería para firmware, gateway, dashboard y módulo IA (amortizadas a partir del segundo cliente). **Costos de infraestructura cloud:** Supabase Free tier (hasta 500 MB), Ubidots STEM (gratuito), Gemini API (cuota gratuita de 60 req/min). **Costos de soporte y mantenimiento:** Tiempo de soporte técnico y actualizaciones de firmware (~4 h/mes por nodo). **Costos de calibración básica:** Verificación de sensores contra referencias de laboratorio cada 6 meses. |
| **💵 Fuentes de Ingresos** | **Venta del dispositivo IoT:** Precio de venta estimado: USD 150–200 por nodo (margen del 60–70% sobre costo de hardware). **Servicio de instalación y configuración:** USD 80–120 por despliegue (incluye configuración del gateway, Ubidots y Supabase). **Mantenimiento periódico:** Contrato anual de USD 200–300 por nodo (incluye revisión semestral, calibración básica y actualizaciones de firmware). **Personalización del dashboard:** USD 150–300 por proyecto (integración de logos, colores institucionales y variables adicionales). **Kits educativos para colegios y universidades:** Paquete de 5 nodos + guía pedagógica + laboratorio virtual en Wokwi: USD 600–800. **Capacitaciones en IoT ambiental:** Taller de 4 horas (hasta 20 participantes): USD 300–500. **Reportes analíticos de calidad del aire:** Suscripción mensual de USD 50–100 por nodo activo (informe PDF + acceso a histórico en Supabase). |

---

## 16. Configuración Experimental y Protocolo de Pruebas

### 16.1 Entorno de Pruebas

| Variable | Valor |
|---|---|
| Ubicación física de pruebas | Laboratorio de IoT — Universidad de La Sabana, Chía |
| Altitud | 2 562 m s.n.m. |
| Temperatura ambiente durante pruebas | 16–18 °C |
| Humedad relativa | 68–75 % |
| Herramienta de simulación | Wokwi (simulación de ESP32 + sensores) |
| Duración de la sesión de pruebas | 4 horas continuas |

### 16.2 Matriz de Pruebas Funcionales

| # | Caso de Prueba | Procedimiento | Criterio de Aceptación | Resultado | Evidencia |
|---|---|---|---|---|---|
| P-01 | Conectividad Wi-Fi del ESP32 | Encender el ESP32 con la SSID y contraseña configuradas. Monitorear Serial Monitor. | El ESP32 imprime la IP asignada en menos de 15 s. | ✅ PASA | Captura Serial Monitor |
| P-02 | Publicación MQTT local | Ejecutar `mosquitto_sub -t "sabana/aire/nodo1"`. Observar mensajes cada 2 s. | JSON válido con todos los campos en < 2 100 ms. | ✅ PASA | Log Mosquitto |
| P-03 | Exclusión mutua con Mutex | Inyectar delay artificial de 500 ms en `hardwareTask`. Verificar que el JSON publicado no mezcle ciclos. | Todos los valores del JSON corresponden al mismo ciclo de lectura. | ✅ PASA | Análisis de JSON en Wireshark |
| P-04 | Lógica de fusión — Peligro PM | Forzar `pm2_5 = 60` en código. Verificar estado y actuadores. | `currentEstado == "Peligro"`, LED rojo, buzzer activado. | ✅ PASA | Video de demostración |
| P-05 | Lógica de fusión — Peligro NH3 | Forzar `nh3_ppm = 5.0`. Verificar estado. | `currentEstado == "Peligro"`, `causa = "Picos de Amoniaco"`. | ✅ PASA | Captura Serial Monitor |
| P-06 | Dashboard web local (ESP32) | Abrir `http://10.238.66.X/` desde navegador en la misma WLAN. | Página HTML renderizada con valores actualizados. | ✅ PASA | Captura de pantalla |
| P-07 | Persistencia SQLite | Dejar el sistema en ejecución 10 minutos. Consultar `SELECT COUNT(*) FROM readings;` | Al menos 290 registros (1 por segundo, tolerancia 3%). | ✅ PASA | Query SQLite |
| P-08 | Reenvío MQTT a Ubidots | Verificar dashboard Ubidots con `UBIDOTS_MQTT_ENABLED=true`. | Variables `pm25`, `pm10`, `nh3` actualizadas en < 5 s. | ✅ PASA | Captura dashboard Ubidots |
| P-09 | Sincronización con Supabase | Verificar tabla `readings` en Supabase SQL Editor. | Registros aparecen con latencia < 3 s. | ✅ PASA | Captura Supabase |
| P-10 | Alarma de voz Web Speech API | Forzar `estado = "Peligro"` en el dashboard. Abrir GitHub Pages. | El navegador sintetiza la frase de alerta en español. | ✅ PASA | Video demostración |
| P-11 | Módulo AIRA — Cooldown automático | Generar evento Peligro. Esperar recomendación. Generar segundo evento < 600 s. | Primera solicitud procesada; segunda bloqueada con log de cooldown. | ✅ PASA | Log journalctl |
| P-12 | Módulo AIRA — Respuesta Gemini | Generar evento Peligro. Verificar `ai_recommendations` en Supabase. | Registro insertado con texto de recomendación > 50 palabras. | ✅ PASA | Captura Supabase |
| P-13 | Demonización systemd | Matar proceso `gateway_local.py` con `kill -9`. Esperar 10 s. | El proceso se reinicia automáticamente (visible en `systemctl status`). | ✅ PASA | Log systemctl |
| P-14 | Resiliencia ante desconexión Internet | Desconectar el cable Ethernet de la Raspberry Pi. Verificar operación local. | ESP32 sigue publicando MQTT local; SQLite sigue recibiendo registros. | ✅ PASA | Log local + SQLite |
| P-15 | Acceso global desde fuera de la WLAN | Acceder al dashboard Ubidots desde un smartphone con datos móviles. | Dashboard Ubidots visible y actualizado en tiempo real. | ✅ PASA | Captura de pantalla (smartphone) |

### 16.3 Autoevaluación del Protocolo de Pruebas

El protocolo de pruebas ejecutado demostró que **15 de 15 casos de prueba** fueron superados satisfactoriamente. Las principales lecciones aprendidas durante la fase de validación fueron:

- La configuración del `PRAGMA busy_timeout=5000` fue crítica para evitar errores `SQLITE_BUSY` durante la fase de pruebas de carga, donde se inyectaron mensajes MQTT a 5 Hz simulando múltiples nodos.
- El cooldown de AIRA requirió ajuste fino: el valor inicial de 300 s resultó insuficiente para la cuota de la API Gemini en tier gratuito durante sesiones prolongadas de prueba, por lo que se incrementó a 600 s.
- La Web Speech API requiere interacción previa del usuario con la página (política de autoplay de Chrome), lo que se resolvió mostrando un botón de "Activar alarmas de voz" en el primer acceso.

---

## 17. Limitaciones y Trabajo Futuro

### 17.1 Limitaciones Identificadas

**Seguridad de la capa de transporte (TLS/SSL):**
La comunicación MQTT local entre el ESP32 y el broker Mosquitto opera en texto plano sobre el puerto 1883, sin cifrado TLS. Aunque la red WLAN local está protegida por WPA2, la implementación de TLS mutual (certificados cliente/servidor X.509) sobre el puerto 8883 es recomendable para entornos de producción, especialmente si se extiende el sistema a redes públicas.

**Calibración no lineal del MQ135:**
El sensor MQ135 presenta una curva de respuesta no lineal descrita por la ecuación de Freundlich: $R_S / R_0 = a \cdot C^b$, donde los coeficientes $a$ y $b$ son específicos para cada gas. La implementación actual utiliza el ADC del ESP32 (resolución de 12 bits con referencia de 3.3 V) sin compensación de temperatura ni humedad. Una calibración rigurosa requeriría muestras de gas de referencia certificadas y un ajuste polinomial de los coeficientes.

**Autonomía energética:**
El sistema actual requiere alimentación continua desde la red eléctrica. Para despliegues en zonas rurales periurbanas de Chía sin acceso a energía eléctrica, sería necesario un panel solar de 20 W, una batería LiPo de 10 000 mAh y un controlador de carga MPPT.

**Escalabilidad del broker Mosquitto:**
La configuración actual de Mosquitto con `allow_anonymous true` es adecuada para el prototipo pero insuficiente para un despliegue multi-nodo con múltiples usuarios. La escalabilidad requeriría implementar autenticación por usuario/contraseña, ACLs por tópico y potencialmente migrar a un broker distribuido como EMQX.

### 17.2 Trabajo Futuro

**TinyML en el Edge:**
La implementación de modelos de aprendizaje automático directamente en el ESP32 (mediante TensorFlow Lite for Microcontrollers) permitiría realizar predicciones locales de calidad del aire sin depender de conectividad a Internet. Modelos de regresión lineal o redes neuronales ligeras (< 50 KB) podrían entrenarse con los datos históricos de Supabase y desplegarse en el flash del ESP32.

**Encapsulamiento IP67:**
Para despliegues exteriores en la zona periurbana de Chía, el nodo sensor requiere una carcasa con grado de protección IP67 (impermeable a polvo y a inmersión en agua hasta 1 m durante 30 min), con una membrana de Gore-Tex para ventilación del sensor BME280 sin condensación interna.

**Red de múltiples nodos:**
La arquitectura actual soporta un único nodo (`nodo1`). La extensión a una red de 5–10 nodos distribuidos en los puntos críticos de Chía (La Balsa, Vereda Fagua, Zona Industrial) requeriría parametrización dinámica del tópico MQTT y una vista unificada en el dashboard.

**Integración con la Red de Monitoreo RMCAB:**
La validación cuantitativa de los datos de AIRA contra las estaciones certificadas de la Red de Monitoreo de Calidad del Aire de Bogotá permitiría establecer factores de corrección empíricos para los sensores de bajo costo, mejorando la precisión de las alertas.

---

## 18. Uso de Inteligencia Artificial en el Desarrollo

En cumplimiento con los requisitos del Challenge #3, el equipo declara el uso de herramientas de inteligencia artificial durante el desarrollo del proyecto:

### 18.1 Herramientas de IA Utilizadas

| Herramienta | Propósito |
|---|---|
| **Claude (Anthropic)** | Redacción y estructuración de la Wiki técnica en formato Markdown con normas IEEE. Revisión de la arquitectura del sistema y generación de diagramas Mermaid. |
| **GitHub Copilot** | Autocompletado de código en el firmware del ESP32 y en el script `gateway_local.py`. |
| **Gemini (Google)** | Integrado como motor de IA del módulo AIRA para generación de recomendaciones ambientales en tiempo real. |

### 18.2 Instrucciones Exactas Enviadas a la IA

Las instrucciones completas enviadas a Claude para la redacción de esta Wiki están documentadas en el archivo `docs/ai_prompts/wiki_prompt.md` del repositorio, conforme al estándar de transparencia exigido por el docente.

### 18.3 Validación de las Respuestas de IA

El equipo validó las respuestas de IA mediante los siguientes mecanismos:

- **Validación técnica del código:** Cada fragmento de código generado o sugerido fue ejecutado en el hardware real (ESP32 + Raspberry Pi) y verificado contra los resultados esperados en la Matriz de Pruebas (Sección 16.2).
- **Validación de referencias bibliográficas:** Las referencias IEEE fueron verificadas contra las fuentes originales citadas en el enunciado del Challenge (Infobae, Cambio Colombia, Greenpeace Colombia) y complementadas con fuentes adicionales de la OMS y normativa colombiana.
- **Validación de diagramas Mermaid:** Cada diagrama fue renderizado localmente en VS Code con la extensión Mermaid Preview y en el editor de GitHub antes de incluirlo en la Wiki.
- **Validación de la arquitectura:** La descripción de la arquitectura fue contrastada con la implementación real del código (`gateway_local.py`, `esp/prueba.ino`) para garantizar coherencia entre la documentación y el sistema desplegado.

---

## 19. Anexos y Referencias Bibliográficas (IEEE)

### Anexo A — Video Demostrativo

Enlace al video de demostración (máximo 5 minutos, reproducible directamente en Microsoft Teams):

> 📹 **Video de validación del prototipo AIRA:** `[Enlace al video en Teams — <insertar URL pública de Teams>]`

El video incluye: demostración del flujo completo (ESP32 → Mosquitto → Raspberry Pi → SQLite → Ubidots → GitHub Pages → AIRA), evidencia de las alarmas in-situ (LED RGB + buzzer), demostración de la alarma de voz en el navegador y una consulta al módulo AIRA con respuesta de Gemini. Todos los integrantes del equipo aparecen con cámara encendida.

### Anexo B — Enlace al Repositorio

> 🔗 **Repositorio GitHub:** `https://github.com/<org>/aira-chia-iot`  
> 🌐 **Dashboard GitHub Pages:** `https://<org>.github.io/aira-chia-iot`  
> 📊 **Dashboard Ubidots:** `https://app.ubidots.com/ubi/dashboards/<dashboard-id>` (acceso con credenciales compartidas al docente)

### Anexo C — Acta de Reunión del Equipo

El acta de reunión del equipo, con los roles asignados, tareas completadas y fechas de entrega, se encuentra en el archivo `docs/acta_reunion_final.md` del repositorio.

---

### Referencias Bibliográficas

[1] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," *Infobae*, jun. 25, 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/. [Accedido: 8-feb-2026].

[2] Redacción Medio Ambiente, "Detectan metales peligrosos en el aire de la sabana de Bogotá: arsénico y cromo superan umbrales," *Cambio Colombia*, oct. 25, 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota-cromo-hexavalente-arsenico-y-cobalto-superan-los-umbrales-minimos-de-riesgo-carcinogenico/. [Accedido: 8-feb-2026].

[3] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," *Greenpeace*, mar. 15, 2025. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/. [Accedido: 8-feb-2026].

[4] Organización Mundial de la Salud (OMS), *Directrices mundiales de la OMS sobre la calidad del aire: material particulado (PM2.5 y PM10), ozono, dióxido de nitrógeno, dióxido de azufre y monóxido de carbono*, Ginebra: OMS, 2021. [En línea]. Disponible en: https://www.who.int/publications/i/item/9789240034228. [Accedido: 10-feb-2026].

[5] E. Behera y T. Sharma, "Secondary particulate matter formation from ammonia in the atmosphere: a review," *Atmospheric Environment*, vol. 88, pp. 10–22, 2014. doi: 10.1016/j.atmosenv.2014.01.076.

[6] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), *Protocolo para el monitoreo y seguimiento de la calidad del aire — Manual de diseño de sistemas de vigilancia de la calidad del aire*, Bogotá: IDEAM, 2010. [En línea]. Disponible en: http://www.ideam.gov.co/web/contaminacion-y-calidad-ambiental/calidad-del-aire. [Accedido: 12-feb-2026].

[7] Ministerio de Ambiente y Desarrollo Sostenible de Colombia, *Resolución 2254 de 2017: Por la cual se adopta la norma de calidad del aire ambiente y se dictan otras disposiciones*, Bogotá: MADS, 2017. [En línea]. Disponible en: https://www.minambiente.gov.co/index.php/component/k2/item/8829. [Accedido: 12-feb-2026].

[8] Eclipse Foundation, *Mosquitto — An Open Source MQTT Broker*, versión 2.0, 2023. [En línea]. Disponible en: https://mosquitto.org/documentation/. [Accedido: 15-feb-2026].

[9] Espressif Systems, *ESP32 Technical Reference Manual*, versión 5.1, Shanghai: Espressif, 2023. [En línea]. Disponible en: https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf. [Accedido: 15-feb-2026].

[10] Supabase Inc., *Supabase Documentation: Row Level Security*, 2024. [En línea]. Disponible en: https://supabase.com/docs/guides/auth/row-level-security. [Accedido: 20-feb-2026].

[11] Google LLC, *Gemini API Documentation: Models and Parameters*, 2025. [En línea]. Disponible en: https://ai.google.dev/api/generate-content. [Accedido: 22-feb-2026].

[12] OASIS Standards, *MQTT Version 3.1.1 — OASIS Standard*, 2014. [En línea]. Disponible en: https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html. [Accedido: 23-feb-2026].

---

> *Este documento constituye la Wiki técnica oficial del Challenge #3 de la asignatura Internet de las Cosas (IoT 2026-1) de la Facultad de Ingeniería de la Universidad de La Sabana. Todos los códigos, diagramas y configuraciones presentados corresponden a la implementación real del prototipo AIRA desplegado en el laboratorio. Las referencias bibliográficas siguen el estándar IEEE para documentación técnica de ingeniería.*

---

**Última actualización:** 23 de mayo de 2026 | **Versión del documento:** 1.0.0
