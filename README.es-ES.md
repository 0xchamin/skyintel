# 🚀 VoyageIntel

**Seguimiento unificado en tiempo real de aire, mar y espacio con consultas impulsadas por IA y un globo terráqueo 3D inmersivo.**

[![PyPI](https://img.shields.io/pypi/v/voyageintel)](https://pypi.org/project/voyageintel/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://python.org)

![Demo](demo.gif)

> **📌 Evolución:** VoyageIntel extiende [SkyIntel](https://github.com/0xchamin/skyintel/tree/railway)
> (seguimiento de vuelos + satélites) con inteligencia marítima completa: seguimiento de buques AIS en tiempo real,
> monitoreo de puertos y clima marino. La versión original de aire + espacio sigue disponible en la
> [`railway` branch](https://github.com/0xchamin/skyintel/tree/railway).

---

## Características

- 🌍 **Globo 3D** — Globo oscuro inmersivo impulsado por CesiumJS con renderizado en tiempo real de vuelos, buques y satélites.
- ✈️ **Seguimiento de Vuelos** — Aeronaves comerciales, privadas y militares en vivo a través del feed global de ADSB.lol.
- 🚢 **Seguimiento de Buques** — Monitoreo de buques AIS en tiempo real en todo el mundo vía WebSocket de aisstream.io: carga, tanqueros, pasajeros, militares, pesca, recreativos.
- ⚔️ **Monitoreo Militar** — Feed de aeronaves militares sin filtrar + detección de buques navales — a diferencia de los rastreadores comerciales que los ocultan (**SOLO PARA FINES EDUCATIVOS**, son datos públicos).
- 🛰 **Seguimiento de Satélites** — 6 categorías (Estaciones Espaciales, Militares, Meteorológicos, Navegación, Ciencia, Starlink) vía Celestrak + SGP4.
- 🚀 **Seguimiento de la ISS** — Posición en tiempo real, información de la tripulación, predicciones de paso y seguimiento de la ISS con un solo clic.
- ⚓ **Base de Datos de Puertos** — ~400 puertos en todo el mundo del World Port Index con consultas espaciales.
- 🌤 **Clima** — Clima aeronáutico vía Open-Meteo + clima marino (olas, marejada, temperatura del mar) vía Marine API.
- 🌍 **Geocodificación** — Geocodificación de Google Maps con caché SQLite para resolución de ubicaciones impulsada por IA.
- 🤖 **Servidor MCP** — Más de 25 herramientas vía FastMCP, HTTP transmitible + stdio para Claude Desktop / VS Code / Cursor.
- 💬 **Chat AI BYOK** — Trae tu propia clave de API (Claude, OpenAI, Gemini) — las claves se almacenan únicamente en el navegador.
- ⚡ **Streaming SSE** — Server-Sent Events para respuestas de chat en tiempo real con renderizado incremental de tokens.
- 🛡️ **Guardrails** — Seguridad de chat por capas mediante el endurecimiento del prompt del sistema + escáneres opcionales de LLM Guard.
- 📊 **Panel de Playground** — `/playground` — panel único para salud del sistema, monitoreo de guardrails y analíticas de LangFuse.
- 🖥 **CLI** — Suite completa de comandos incluyendo `voyageintel ask`, `voyageintel vessels`, `voyageintel ports`.
- 📈 **Observabilidad de LangFuse** — Trazado de LLM opcional, seguimiento de tokens y monitoreo de latencia con integración de tablero.

---

## Inicio Rápido

### Instalación

```bash
# Recomendado para integración con clientes MCP (Claude Desktop, VS Code, etc.)
pipx install voyageintel

# O instalar en un entorno virtual
pip install voyageintel
```

> ⚠️ **`pipx` vs `pip`**: `pipx install` coloca el comando `voyageintel` en tu **PATH global**, lo cual es necesario para clientes MCP como Claude Desktop que generan el proceso directamente. `pip install` dentro de un entorno virtual solo hace que el comando esté disponible cuando el venv está activado. Si usas `pip`, los clientes MCP necesitarán la **ruta completa** al binario (ej. `/ruta/a/venv/bin/voyageintel`).

Para actualizar una instalación existente:

```bash
pipx upgrade voyageintel
# o
pip install --upgrade voyageintel
```

### Verificación

```bash
voyageintel --version      # Verificar versión instalada
voyageintel --help         # Ver todos los comandos
voyageintel status         # Verificar configuración y estado del sistema
```

### Ejecución

```bash
voyageintel serve
```

Abre [http://localhost:9097](http://localhost:9097) para el globo 3D y [http://localhost:9097/playground](http://localhost:9097/playground) para el panel de observabilidad.

### Configuración

VoyageIntel funciona inmediatamente **sin configuración** para el seguimiento de vuelos y satélites. Las claves de API habilitan dominios adicionales:

| Característica | Claves Requeridas | Notas |
|----------------|-------------------|-------|
| Globo 3D + vuelos + satélites | Ninguna | Funciona inmediatamente |
| Seguimiento de Buques (AIS) | `VI_AISSTREAM_API_KEY` | Gratis en [aisstream.io](https://aisstream.io) (login con GitHub) |
| Capa de Terreno | `VI_CESIUM_ION_TOKEN` | Gratis en [cesium.com](https://cesium.com/ion/) |
| Geocodificación | `VI_GOOGLE_MAPS_API_KEY` | Google Cloud Console — Geocoding API |
| Chat AI Web | Ninguna (BYOK en navegador) | Configura tu clave en ⚙ Settings en la UI web |
| CLI `voyageintel ask` | `VI_LLM_PROVIDER`, `VI_LLM_API_KEY`, `VI_LLM_MODEL` | Almacenadas en archivo `.env` |
| Observabilidad LangFuse | `VI_LANGFUSE_PUBLIC_KEY`, `VI_LANGFUSE_SECRET_KEY` | Nivel gratuito en [langfuse.com](https://langfuse.com) |

Crea un archivo `.env` si es necesario:

```env
# Servidor
VI_HOST=0.0.0.0
VI_PORT=9097

# Datos AIS (requerido para seguimiento de buques marítimos)
VI_AISSTREAM_API_KEY=tu_clave

# Rendimiento AIS
VI_AIS_BATCH_FLUSH_INTERVAL=1.0
VI_AIS_RECONNECT_DELAY=5
VI_VESSEL_PRUNE_HOURS=6

# Cesium Ion (opcional — habilita capa de terreno)
VI_CESIUM_ION_TOKEN=tu_token

# Google Maps (opcional — habilita geocodificación)
VI_GOOGLE_MAPS_API_KEY=tu_clave

# LLM — para comando CLI 'ask' (opcional, chat web usa localStorage del navegador)
VI_LLM_PROVIDER=anthropic          # anthropic / openai / google
VI_LLM_API_KEY=sk-ant-...
VI_LLM_MODEL=claude-sonnet-4-20250514

# LangFuse (opcional — observabilidad LLM + analíticas de playground)
VI_LANGFUSE_PUBLIC_KEY=pk-lf-...
VI_LANGFUSE_SECRET_KEY=sk-lf-...
VI_LANGFUSE_HOST=https://cloud.langfuse.com
VI_LANGFUSE_OTEL_HOST=https://cloud.langfuse.com

# Playground (panel de observabilidad opcional)
VI_PLAYGROUND_ENABLED=true         # defecto: true

# Intervalos de sondeo (polling)
VI_FLIGHT_POLL_INTERVAL=60
VI_SATELLITE_POLL_INTERVAL=3600
```

### Degradación Graciosa

VoyageIntel inicia con cualquier clave de API que esté disponible. Las claves faltantes desactivan el dominio correspondiente sin provocar errores ni caídas del sistema.

| Claves Proporcionadas | Dominios Disponibles | Notas |
|----------------------|----------------------|-------|
| Ninguna | Aire + Espacio | Cero config, vuelos + satélites |
| `VI_AISSTREAM_API_KEY` | Aire + Mar + Espacio | Seguimiento marítimo completo habilitado |
| `VI_GOOGLE_MAPS_API_KEY` | + Geocodificación | Las consultas de IA resuelven nombres de lugares automáticamente |
| `VI_CESIUM_ION_TOKEN` | + Terreno 3D | El globo obtiene teselas de terreno |
| Todas las claves | Experiencia Completa | Todos los dominios + geocodificación + terreno |

---

## Ramas de Despliegue

VoyageIntel utiliza `voyageintel` como la **rama por defecto**. La rama `railway` contiene el SkyIntel original (solo vuelos + satélites).

| | `voyageintel` (default) | `railway` | `railway-guardrails` |
|---|---|---|---|
| **Caso de uso** | Plataforma completa — aire + mar + espacio | Demo en la nube — solo aire + espacio (SkyIntel original) | Demo en la nube + seguridad de chat mejorada |
| **Datos de vuelo** | Feed global ADSB.lol | Feed global ADSB.lol | Feed global ADSB.lol |
| **Datos de buques** | WebSocket aisstream.io | — | — |
| **Estrategia de sondeo** | ADSB.lol global + `/v2/mil` | ADSB.lol global + `/v2/mil` | ADSB.lol global + `/v2/mil` |
| **Guardrails** | Solo prompt del sistema | Solo prompt del sistema | Prompt del sistema + LLM Guard |
| **Memoria extra** | — | — | ~500MB para modelos de guardrails |
| **Herramientas MCP** | 25+ (aire + mar + espacio) | 15 (aire + espacio) | 15 (aire + espacio) |

### Cobertura de ADSB.lol

ADSB.lol es una **red colaborativa** de receptores ADS-B voluntarios. La cobertura es excelente en América del Norte, Europa y partes de Asia, pero escasa en regiones con menos receptores (ej. centro de China, gran parte de África, centro de Rusia). Esta es una limitación de disponibilidad de datos de la red de voluntarios, no algo que pueda resolverse en el código.

### Limitación de Cobertura AIS

VoyageIntel utiliza actualmente **solo AIS terrestre**, recibido a través de la red de receptores costeros de aisstream.io. El rango efectivo es de aproximadamente **50–70 millas náuticas desde la costa**. Los buques en medio del océano **no son visibles** a menos que pasen al alcance de un receptor costal.

Los proveedores de AIS satelital (Spire, exactEarth, ORBCOMM) ofrecen cobertura oceánica global pero **no están integrados actualmente**. Esta es una limitación conocida; la integración de AIS satelital es candidata para desarrollos futuros.

---

## Descripción General de la Arquitectura

```mermaid
graph TB
    subgraph External["☁️ Fuentes de Datos Externas"]
        ADSB[ADSB.lol<br/>Vuelos · Militares · Búsqueda]
        AIS[aisstream.io<br/>WebSocket · Buques AIS]
        CT[Celestrak<br/>Datos Satelitales TLE]
        HEX[hexdb.io<br/>Meta Aeronaves · Rutas]
        WPI[World Port Index<br/>Dataset Estático]
        OM[Open-Meteo<br/>Clima Terrestre + Marino]
        ON[Open Notify<br/>Tripulación ISS]
        GM[Google Maps<br/>Geocoding API]
        LF[LangFuse Cloud<br/>Trazados OTEL · Analíticas]
    end

    subgraph Backend["⚙️ Backend · Python · Starlette"]
        direction TB
        subgraph Pollers["Sondeadores en Segundo Plano + Streams"]
            FP[Sondeador de Vuelos<br/>60s · ADSB.lol HTTP]
            WS[Cliente WebSocket AIS<br/>Persistente · aisstream.io<br/>Escrituras batch 1-2s]
            SP[Sondeador de Satélites<br/>1h · TLEs de Celestrak]
        end
        subgraph Processing["Procesamiento de Datos"]
            FC[Clasificador de Vuelos]
            VC[Clasificador de Buques + Parser AIS]
            PROP[Propagador SGP4 · Skyfield]
            GEO[Geocodificador + Resolver<br/>Google Maps · Cache]
        end
        SVC[Capa de Servicio Unificada<br/>service.py]
        API[REST API<br/>/api/*]
        MCP[Servidor MCP<br/>FastMCP · /mcp · 25+ herramientas]
        GW[Gateway LLM<br/>LiteLLM · BYOK · SSE]
        GR[Guardrails<br/>LLM Guard · Opcional]
        PG[API de Playground<br/>/api/playground/*]
    end

    subgraph Storage["💾 SQLite · Modo WAL"]
        DB[(flights · vessels · satellites<br/>ports · aircraft_meta · geocode_cache<br/>Índices R*Tree)]
    end

    subgraph Frontend["🌍 UI Web Unificada · Vanilla JS"]
        GLOBE[Globo CesiumJS<br/>Vuelos + Buques + Satélites]
        DETAIL[Paneles de Detalle<br/>Aeronave · Buque · Satélite]
        CHAT[Panel de Chat<br/>Multi-dominio · BYOK · SSE]
        DASH[Dashboard de Playground<br/>Métricas Aire + Mar + Espacio]
    end

    subgraph Clients["🔌 Clientes Externos"]
        CLI[CLI<br/>voyageintel ask/flights/vessels/iss]
        CD[Claude Desktop<br/>stdio]
        CC[Claude Code<br/>HTTP transmitible]
        VS[VS Code / Cursor<br/>HTTP transmitible]
    end

    ADSB -->|Sondeo 60s + bajo demanda| FP
    AIS -->|Stream WebSocket| WS
    CT -->|TLE cada hora| SP
    HEX -->|Búsquedas en caché| SVC
    WPI -->|Carga estática| DB
    OM --> SVC
    ON --> SVC
    GM -->|Búsquedas en caché| GEO

    FP --> FC --> DB
    WS --> VC --> DB
    SP --> PROP --> DB

    DB --> API
    DB --> SVC
    ADSB -->|Consultas bajo demanda| SVC
    SVC --> MCP
    SVC --> GW
    SVC --> CLI
    SVC --> PG
    GW --> GR
    GW -->|OTEL| LF
    LF -->|Lecturas REST| PG

    API --> GLOBE
    API --> DETAIL
    GW --> CHAT
    PG --> DASH

    MCP --> CD
    MCP --> CC
    MCP --> VS
```

VoyageIntel es un **backend de Python/Starlette** con un **frontend de JS vanilla + CesiumJS** sin paso de compilación. Tres procesos de ingesta de datos en segundo plano se ejecutan simultáneamente: un sondeador de vuelos HTTP (ADSB.lol, intervalo de 60s), una conexión WebSocket persistente (aisstream.io, stream AIS en tiempo real con escrituras en lote) y un sondeador de satélites HTTP (Celestrak, intervalo de 1h). Todos los datos fluyen hacia una única base de datos SQLite con modo WAL: los vuelos se agregan y podan, los buques se actualizan (upsert) por MMSI, y los TLE de satélites se refrescan cada hora. Los índices espaciales R\*Tree aceleran las consultas de radio para buques y puertos. Una **capa de servicio** unificada (`service.py`) proporciona la lógica de consulta multi-dominio consumida por cuatro interfaces: la API REST (renderizado del globo), el servidor MCP (más de 25 herramientas para Claude Desktop / VS Code / Cursor), el gateway de LLM (chat de IA BYOK con streaming SSE) y la CLI. El **gateway de LLM** (`gateway.py`) implementa un bucle de llamada a herramientas agnóstico al proveedor vía LiteLLM, soportando Claude, OpenAI y Gemini a través de una única interfaz BYOK, con streaming SSE para la entrega de tokens en tiempo real. El tablero `/playground` proporciona observabilidad unificada de todos los dominios: conteos de vuelos, conteos de buques por tipo, estadísticas de caché de satélites, salud del WebSocket, estado del sondeo, monitoreo de guardrails y analíticas de LangFuse. Toda la clasificación de vuelos (militares, privados, comerciales) se realiza mediante heurísticas basadas en patrones en el módulo clasificador, la clasificación de buques mapea códigos de tipo AIS a categorías con detección de estado de bandera basada en MMSI, y las posiciones de los satélites se computan localmente mediante propagación SGP4 usando Skyfield.

---

## Tipos de Iconos de Buques

Los buques se renderizan en el globo de CesiumJS usando una `BillboardCollection` con 9 siluetas de iconos distintas, codificadas por colores según el tipo de barco AIS:

| Tipo | Color | Códigos de Tipo AIS | Descripción |
|------|--------|-------------------|-------------|
| Carga | 🔵 Azul | 70–79 | Graneleros, portacontenedores, carga general |
| Tanquero | 🟠 Naranja | 80–89 | Petroleros, químicos, tanqueros GNL/GLP |
| Pasajeros | ⚪ Blanco | 60–69 | Cruceros, ferris, buques de pasajeros |
| Militar | 🔴 Rojo | 35 | Buques navales (también detectados por patrones de nombre: USS, HMS, HMAS, etc.) |
| Pesca | 🟢 Verde | 30 | Buques pesqueros |
| Recreativo | 🩵 Cian | 36–37 | Yates veleros, embarcaciones de recreo |
| Alta Velocidad | 🟡 Amarillo | 40–49 | Embarcaciones de alta velocidad, hidroalas, WIG |
| Especial | 🟣 Púrpura | 50–59 | Remolcadores, buques guía, SAR, dragas, fuerzas del orden |
| Desconocido | ⬜ Gris | Todos los demás códigos | Tipos de buques no clasificados o no especificados |

> ℹ️ Los códigos de tipo de barco AIS siguen el estándar ITU-R M.1371. La lógica de clasificación se encuentra en `src/voyageintel/vessels/classifier.py`. Los buques militares se detectan adicionalmente mediante los Dígitos de Identificación Marítima MMSI para el estado de la bandera y la coincidencia de patrones de nombre (USS, HMS, HMAS, etc.).

---

## Configuración del Cliente MCP

VoyageIntel expone más de 25 herramientas MCP a través de **dos transportes**:

| Transporte | Cómo funciona | Utilizado por |
|------------|--------------|---------------|
| **HTTP transmitible** (`/mcp`) | El cliente se conecta a un servidor VoyageIntel en ejecución | Claude Code, VS Code, Cursor |
| **stdio** | El cliente MCP genera `voyageintel` como un proceso hijo | Claude Desktop |

> ℹ️ El servidor MCP está disponible actualmente **solo para uso local**, no está alojado remotamente. Debes ejecutar `voyageintel serve` localmente o desplegar tu propia instancia.

### Claude Desktop ✅ Probado

Claude Desktop utiliza el transporte **stdio**, generando `voyageintel` como un proceso hijo.

Edita `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) o `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

**Si se instaló vía `pipx` (recomendado):**

```json
{
  "mcpServers": {
    "voyageintel": {
      "command": "voyageintel",
      "args": ["serve", "--stdio"]
    }
  }
}
```

**Si se instaló vía `pip` en un entorno virtual:**

```json
{
  "mcpServers": {
    "voyageintel": {
      "command": "/ruta/completa/a/.venv/bin/voyageintel",
      "args": ["serve", "--stdio"]
    }
  }
}
```

Encuentra tu ruta completa con `which voyageintel` (macOS/Linux) o `where voyageintel` (Windows).

**Después de guardar**, reinicia Claude Desktop completamente (salir y reabrir). Busca el icono de herramientas 🔌; voyageintel debería aparecer con más de 25 herramientas.

**Solución de problemas:**
- Verificar logs: `cat ~/Library/Logs/Claude/mcp-server-voyageintel.log`
- "No such file or directory" → usa la ruta completa o instala vía `pipx`
- "Could not attach" → asegúrate de que no haya otro `voyageintel serve` ejecutándose en el mismo puerto

---

### Claude Code ✅ Probado

Claude Code utiliza el transporte **HTTP transmitible**, conectándose a un servidor VoyageIntel en ejecución.

Primero, inicia el servidor:

```bash
voyageintel serve
```

Luego registra el servidor MCP:

```bash
claude mcp add voyageintel --transport http http://localhost:9097/mcp
```

Verificar:

```bash
claude mcp list
```

Prueba preguntando: *"¿Qué buques y aeronaves militares hay cerca del Estrecho de Ormuz?"*

---

### VS Code + GitHub Copilot ✅ Probado

VS Code utiliza el transporte **HTTP transmitible** a través de `.vscode/mcp.json`.

Primero, inicia el servidor:

```bash
voyageintel serve
```

Luego crea `.vscode/mcp.json` en tu espacio de trabajo:

```json
{
  "servers": {
    "voyageintel": {
      "url": "http://localhost:9097/mcp"
    }
  }
}
```

Verifica vía Paleta de Comandos (Cmd+Shift+P): `MCP: List Servers` — voyageintel debería aparecer. Usa el **modo Agente** en Copilot Chat para acceder a las herramientas MCP.

Prueba preguntando: *"¿Qué buques de carga hay cerca de Singapur ahora mismo?"*

---

### Cursor ✅ Compatible

Cursor utiliza el mismo transporte HTTP transmitible que VS Code.

Inicia el servidor:

```bash
voyageintel serve
```

Agrega a `.cursor/mcp.json`:

```json
{
  "servers": {
    "voyageintel": {
      "url": "http://localhost:9097/mcp"
    }
  }
}
```

---

### Compañero MCP de Google Maps (Opcional)

Para direcciones, lugares, matriz de distancia y elevación, conecta el servidor MCP oficial de Google junto con VoyageIntel:

**Claude Desktop:**
```json
{
  "mcpServers": {
    "voyageintel": {
      "command": "voyageintel",
      "args": ["serve", "--stdio"]
    },
    "google-maps": {
      "command": "npx",
      "args": ["-y", "@googlemaps/maps-mcp-server"],
      "env": {
        "GOOGLE_MAPS_API_KEY": "tu-clave"
      }
    }
  }
}
```

**VS Code:**
```json
{
  "servers": {
    "voyageintel": {
      "url": "http://localhost:9097/mcp"
    },
    "google-maps": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@googlemaps/maps-mcp-server"],
      "env": {
        "GOOGLE_MAPS_API_KEY": "tu-clave"
      }
    }
  }
}
```

---

### Despliegue Remoto Auto-alojado

Si despliegas tu propia instancia de VoyageIntel en una plataforma en la nube (ej. Railway, Render, Fly.io), los clientes MCP remotos pueden conectarse directamente:

**VS Code / Cursor:**
```json
{
  "servers": {
    "voyageintel": {
      "url": "https://tu-url-de-despliegue.ejemplo.com/mcp"
    }
  }
}
```

**Claude Code:**
```bash
claude mcp add voyageintel --transport http https://tu-url-de-despliegue.ejemplo.com/mcp
```

---

### Gemini CLI 🔜 Pendiente

Configuración pendiente — se añadirá una vez que se verifique el soporte MCP de Gemini CLI.

### OpenAI Codex 🔜 Pendiente

Configuración pendiente — se añadirá una vez que se verifique el soporte MCP de Codex.

---

### Ayuda de la CLI

Genera fragmentos de configuración MCP directamente:

```bash
voyageintel mcp-config              # Claude Desktop (stdio)
voyageintel mcp-config --stdio      # Claude Desktop (stdio, explícito)
voyageintel mcp-config --vscode     # VS Code / Cursor (HTTP)
```

### Herramientas MCP Disponibles

**Dominio Aéreo (12 herramientas)**

| Herramienta | Descripción |
|-------------|-------------|
| `flights_near` | Vuelos en vivo cerca de un punto geográfico |
| `search_flight` | Buscar por callsign o hex ICAO24 |
| `military_flights` | Todas las aeronaves militares en vuelo en todo el mundo |
| `flights_to` | Vuelos con destino a un aeropuerto específico |
| `flights_from` | Vuelos salidos de un aeropuerto de origen |
| `aircraft_info` | Metadatos de la aeronave por hex ICAO24 |
| `get_satellites` | Posiciones de satélites por categoría |
| `get_weather` | Clima actual en cualquier ubicación |
| `get_status` | Salud del sistema y diagnósticos |
| `iss_position` | Posición de la ISS en tiempo real |
| `iss_crew` | Miembros actuales de la tripulación de la ISS |
| `iss_passes` | Predicciones de paso de la ISS para una ubicación |

**Dominio Marítimo (10 herramientas)**

| Herramienta | Descripción |
|-------------|-------------|
| `vessels_near` | Buques en vivo cerca de un punto geográfico |
| `search_vessel` | Buscar por nombre, MMSI o IMO |
| `military_vessels` | Todos los buques militares/navales rastreados |
| `vessels_by_type` | Filtrar por tipo de buque (carga, tanquero, etc.) |
| `vessels_to` | Buques con destino a un puerto específico |
| `vessels_from` | Buques cerca de o saliendo de un puerto |
| `vessel_info` | Metadatos del buque por MMSI |
| `port_info` | Detalles del puerto por UN/LOCODE |
| `ports_near` | Buscar puertos cerca de una ubicación |
| `sea_weather` | Clima marino: olas, marejada, temperatura del mar |

**Multi-dominio (4 herramientas)**

| Herramienta | Descripción |
|-------------|-------------|
| `activity_near` | Toda la actividad cerca de un punto: vuelos + buques |
| `military_activity` | Todos los activos militares: aeronaves + buques navales |
| `geocode` | Resolver nombre de lugar a coordenadas (Google Maps, con caché) |
| `playground_system` | Salud del sistema unificada: métricas de aire + mar + espacio |

---

## Decisiones Arquitectónicas

| Decisión | Opción | Por qué |
|----------|--------|-----|
| **Globo único, múltiples dominios** | Vuelos + buques + satélites en un solo visor de CesiumJS | Propuesta de valor central: conciencia situacional unificada. Menús desplegables en la barra de navegación permiten mostrar/ocultar cada dominio |
| **WebSocket para AIS, sondeo HTTP para vuelos** | WebSocket persistente a aisstream.io, sondeo HTTP cada 60s para ADSB.lol | El AIS es un stream en tiempo real (~300 msg/seg). ADSB.lol no ofrece WebSocket; el sondeo cada 60s equilibra la frescura con la cortesía de la API |
| **Upsert para buques, append para vuelos** | Diferentes estrategias de almacenamiento por dominio | Los buques envían actualizaciones de posición frecuentes sobre el mismo MMSI: el upsert mantiene la DB ligera. Los vuelos son basados en instantáneas: agregar + podar |
| **Escrituras AIS en lote (batch)** | Buffer + vaciado cada 1–2s | Las inserciones individuales a ~300 msg/seg saturarían SQLite. El procesamiento en lote amortigua el costo de escritura en una sola transacción por vaciado |
| **Índices espaciales R\*Tree** | SQLite R\*Tree para buques + puertos | Un B-tree en (lat, lon) es deficiente para consultas de radio. R\*Tree está integrado y optimizado para búsquedas de cajas delimitadoras/radio |
| **Arquitectura de datos de fuente dual** | El globo lee de SQLite (sondeado), Chat/MCP consulta ADSB.lol en vivo | Aísla el sondeo de las consultas bajo demanda; evita la contención de límites de tasa de la API y asegura que el renderizado del globo nunca compita con las consultas del usuario |
| **BillboardCollection sobre Entity API** | CesiumJS BillboardCollection + LabelCollection | La Entity API falla con más de 25k objetos. BillboardCollection maneja más de 10k aeronaves fluidamente con caché de iconos basada en canvas |
| **SQLite con modo WAL** | DB de un solo archivo en `~/.voyageintel/voyageintel.db` | Cero configuración, sin dependencias externas; WAL permite lecturas concurrentes durante escrituras desde 3 fuentes de ingesta |
| **Propagación SGP4 sobre APIs externas** | Skyfield + sgp4 para posiciones de satélites/ISS | Elimina la dependencia de APIs externas para datos de posición. Los TLEs se refrescan cada hora, posiciones computadas localmente con precisión sub-kilométrica |
| **Geocodificación integrada, otras APIs de Mapas externas** | Geocoding de Google Maps en capa de servicio, otras APIs vía MCP compañero | La geocodificación mejora directamente la calidad de las consultas de IA: "barcos cerca de Singapur" simplemente funciona. Direcciones/Lugares permanecen externos para mantener el alcance ajustado |
| **Base de datos de puertos estática** | Incluye World Port Index como JSON (~400 puertos) | Elimina dependencias externas. Cambia rara vez. Se carga en SQLite en el primer arranque |
| **Bucle de llamada a herramientas con límite de resultados** | 50 resultados por defecto por herramienta, siempre devuelve `total_count` | Evita el desbordamiento de la ventana de contexto mientras da al LLM conteos precisos para informes |
| **Modelo de seguridad BYOK** | Claves de API solo en localStorage del navegador | Las claves nunca tocan el servidor; se envían por solicitud vía cuerpo POST, nunca se registran, nunca se persisten en el servidor |
| **Enmascaramiento de token de Cesium** | Inyección del lado del servidor vía reemplazo de plantilla HTML | El token nunca se expone en ninguna respuesta de API. Se inyecta al servir vía marcador `%%CESIUM_TOKEN%%` |
| **Vanilla JS, sin paso de compilación** | JS puro + CDN de CesiumJS | Cero complejidad de cadena de herramientas frontend. Sin npm, sin webpack, sin transpilación |
| **Doble transporte FastMCP** | HTTP transmitible (`/mcp`) + modo stdio | HTTP para clientes remotos/web, stdio para clientes de escritorio locales |
| **LiteLLM como gateway de LLM** | API unificada para Claude, OpenAI, Gemini | Una única implementación de llamada a herramientas soporta todos los proveedores principales mediante prefijos de proveedor |
| **Streaming SSE (enfoque simple)** | El bucle completo de llamada a herramientas se ejecuta en el servidor, solo la respuesta final del LLM se transmite | Evita la complejidad de entrelazar streams parciales y llamadas a herramientas. Los mensajes de estado de la herramienta se envían durante el procesamiento, la respuesta final se transmite token por token |

### Estrategia de Guardrails

VoyageIntel utiliza un enfoque de **defensa en capas** para la seguridad del chat:

| Capa | Mecanismo | Costo | Rama |
|------|-----------|------|--------|
| **Prompt del sistema** | Se instruye al LLM para responder solo sobre temas de aire/mar/espacio | Cero — parte de cada solicitud | Todas las ramas |
| **LLM Guard (ligero)** | Escáneres de `BanTopics`, `Toxicity`, `InvisibleText` | Descarga de modelo de ~500MB en el primer chat | Solo `railway-guardrails` |

El escáner pesado de `PromptInjection` (~738MB) y el escáner `NoRefusal` (~827MB) fueron excluidos en favor del endurecimiento del prompt del sistema — un **intercambio deliberado de costo/seguridad** para despliegues en la nube donde la memoria se factura por GB/hora.

### Clasificación

**Aeronaves** — Detectadas mediante rangos de hex ICAO, prefijos de callsign, códigos de squawk y el feed `/v2/mil` de ADSB.lol. Los jets privados se detectan mediante códigos de tipo ICAO conocidos. Ver `src/voyageintel/flights/classifier.py`.

**Buques** — Clasificados por códigos de tipo de barco AIS (0–99) mapeados a categorías (carga, tanquero, pasajeros, militar, pesca, recreativo, especial, alta_velocidad). Los buques militares se detectan adicionalmente por patrones de nombre (USS, HMS, HMAS, etc.). El estado de la bandera se deriva de los Dígitos de Identificación Marítima MMSI. Ver `src/voyageintel/vessels/classifier.py`.

---

## Fuentes de Datos

| Fuente | Uso | Auth | Transporte | Notas |
|--------|------|------|-----------|-------|
| **ADSB.lol** | Datos globales de vuelos, feed militar, consultas bajo demanda | Ninguna | HTTP REST (sondeo + bajo demanda) | Colaborativo — la cobertura depende de la densidad de receptores voluntarios |
| **aisstream.io** | Posiciones de buques AIS en tiempo real + datos estáticos | Clave API (gratis, login GitHub) | WebSocket (stream persistente) | Solo receptores terrestres — ~50–70 nm de la costa. ~300 msg/seg globalmente. Escrituras batch en SQLite |
| **Celestrak** | Datos orbitales TLE de satélites (6 categorías) | Ninguna | HTTP REST (sondeo horario) | |
| **hexdb.io** | Metadatos de aeronaves + búsqueda de rutas | Ninguna | HTTP REST (caché 30d/7d) | Puede caer intermitentemente. Errores manejados graciosamente |
| **World Port Index** | Nombres, coordenadas y códigos de puertos (~400 puertos) | Ninguna | Dataset estático (JSON integrado) | Cargado en SQLite en el primer arranque |
| **Open-Meteo** | Clima terrestre/aeronáutico | Ninguna | HTTP REST (bajo demanda) | Gratis, no requiere clave API |
| **Open-Meteo Marine** | Condiciones marinas: olas, marejada, viento, temperatura del mar | Ninguna | HTTP REST (bajo demanda) | Endpoint de API separado del clima terrestre |
| **Open Notify** | Información de la tripulación de la ISS | Ninguna | HTTP REST (bajo demanda) | |
| **Google Maps** | Resolución nombre de lugar → lat/lon para consultas de IA | Clave API (BYOK) | HTTP REST (bajo demanda, caché 30d) | Opcional — el LLM recurre a geografía integrada |
| **LangFuse** | Observabilidad LLM + analíticas de playground | Claves BYOK | Callbacks OTEL + lecturas REST | Nivel gratuito disponible |

> ℹ️ **Arquitectura de datos dual:** El globo lee de SQLite (datos sondeados), mientras que el chat/MCP consulta las APIs en vivo. Esta separación aísla el sondeo de las consultas bajo demanda, evitando la contención de límites de tasa de la API y asegurando que el renderizado del globo nunca compita con las consultas del usuario.

---

## Panel de Playground

La ruta `/playground` proporciona una **superficie de observabilidad de ingeniería de IA** — un panel único para la salud del sistema, monitoreo de guardrails y analíticas de LangFuse.

### Métricas del Sistema

- **Vuelos rastreados** — total con desglose comercial/militar/privado (de datos de sondeo en vivo)
- **Buques rastreados** — total con desglose por tipo (carga/tanquero/pasajeros/militar/pesca/etc.)
- **WebSocket AIS** — estado de conexión, mensajes/seg, rendimiento de vaciado (flush)
- **Satélites en caché** — conteo y categorías
- **Sondeo y tiempo de actividad** — conteo de ciclos de sondeo, tiempo de actividad, intervalos de sondeo
- **Base de datos** — tamaño del archivo SQLite, política de retención, ruta
- **Salud de fuentes de datos** — estado en vivo de ADSB.lol, aisstream.io, Celestrak, hexdb.io, Open-Meteo
- **Configuración de LLM** — proveedor, modelo, estado de la clave API, estado de LangFuse

### Monitor de Guardrails

- **Conteos de escaneo** — escaneos de entrada y salida realizados
- **Tasa de bloqueo** — conteo y porcentaje de bloqueados
- **Estado del escáner** — cargado / lazy / no disponible para cada escáner
- **Consultas bloqueadas recientes** — últimas 20 entradas bloqueadas (anonimizadas)
- Degrada graciosamente a "disponible en la rama railway-guardrails" cuando LLM Guard no está instalado

### Analíticas de LangFuse

- **Sesiones de chat** — conteo total de trazas de LangFuse
- **Frecuencia de llamadas a herramientas** — mapa de calor del uso de herramientas MCP (rastreo en memoria para precisión)
- **Abrir Dashboard de LangFuse** — enlace de un clic a la UI completa de LangFuse
- Se oculta graciosamente cuando las claves de LangFuse no están configuradas

Se refresca automáticamente cada 15 segundos. Tema oscuro, cuadrícula basada en tarjetas, totalmente responsivo.

---

## Guía de la UI Web

- **Globo** — Rota, haz zoom y desplaza el globo 3D. Vuelos, buques y satélites se renderizan en tiempo real.
- **Menús desplegables de la barra de navegación** — Menús desplegables **Flights ▾**, **Satellites ▾** y **Vessels ▾** en la barra de navegación. Cada desplegable contiene casillas de verificación para activar/desactivar subtipos individuales (ej. Comercial, Militar, Privado en Vuelos; Carga, Tanquero, Pasajeros, Naval, Pesca, Recreativo en Buques). Usa los botones **Show All** / **Hide All** en la parte superior de cada desplegable para cambios masivos. Haz clic fuera del desplegable para cerrarlo.
- **Clic para inspeccionar** — Haz clic en cualquier vuelo, buque o satélite para abrir un panel de detalle. Los paneles de detalle de buques muestran identidad (nombre, MMSI, IMO, estado de bandera), movimiento (velocidad, rumbo, curso), dimensiones, información del viaje (destino, ETA, calado) y clima marino en la posición del buque.
- **Barra de estado** — Desglose unificado de dominios en todas las áreas de rastreo:
  ```
  ✈ 9,335 ⚔ 127 🔒 974 | 🚢 8,231 ⚓ 42 🎣 1,890 | 🛰 346 | 🛰 Track ISS
  ```
- **Track ISS** — Haz clic en el botón 🛰 Track ISS en la barra de estado para rotar el globo hacia la ISS.
- **Capas** — Cambia entre Dark, Satellite, Streets y Terrain (el terreno requiere un token gratuito de Cesium Ion).
- **Compartir** — Toma una instantánea de tu vista actual y compártela vía URL o Web Share API.
- **Chat** — Haz clic en el botón flotante 💬 para abrir el chat de IA. Configura tu clave de API en ⚙ Settings primero. Las respuestas se transmiten en tiempo real vía SSE.
- **Playground** — Navega a `/playground` para la salud del sistema, estadísticas de guardrails y analíticas de LangFuse.

> 💡 **Consejo:** Limpia el historial del chat regularmente para obtener el mejor rendimiento en consultas complejas.

---

## Referencia de la CLI

| Comando | Descripción |
|---------|-------------|
| `voyageintel --version` | Mostrar versión instalada |
| `voyageintel serve` | Iniciar servidor (MCP + REST + UI Web) |
| `voyageintel serve --stdio` | Modo MCP stdio para Claude Desktop |
| `voyageintel status` | Mostrar config y estado del sistema |
| `voyageintel init` | Inicializar base de datos |
| `voyageintel config` | Mostrar config actual como JSON |
| `voyageintel ask "pregunta"` | Hacer una pregunta a la IA (usa credenciales de .env) |
| `voyageintel flights --military` | Listar vuelos militares |
| `voyageintel flights --search RYR123` | Buscar por callsign/hex |
| `voyageintel flights --lat 51 --lon -0.5` | Vuelos cerca de un punto |
| `voyageintel vessels --military` | Buques navales |
| `voyageintel vessels --near 51 --lon -0.5` | Buques cerca de un punto |
| `voyageintel vessels --type tanker` | Filtrar por tipo |
| `voyageintel vessels --search "Ever Given"` | Buscar buque |
| `voyageintel ports --lat 51 --lon -0.5` | Puertos cercanos |
| `voyageintel ports --code SGSIN` | Detalles del puerto por código |
| `voyageintel satellites --category iss` | Listar satélites por categoría |
| `voyageintel iss` | Posición de la ISS + tripulación |
| `voyageintel iss --passes --lat 51 --lon -0.5` | Predicciones de paso de la ISS |
| `voyageintel mcp-config` | Imprimir config MCP para Claude Desktop |
| `voyageintel mcp-config --vscode` | Imprimir config MCP para VS Code |

---

## Referencia de la API

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/` | UI Web (globo unificado) |
| GET | `/playground` | Panel de Playground |
| GET | `/api/status` | Estado del sistema + config |
| GET | `/api/flights?lat_min&lat_max&lon_min&lon_max` | Vuelos en caché (bbox) |
| GET | `/api/aircraft/{icao24}` | Metadatos de la aeronave |
| GET | `/api/route/{callsign}` | Ruta del vuelo |
| GET | `/api/satellites?category=` | Posiciones de satélites |
| GET | `/api/weather?lat=&lon=` | Clima actual |
| GET | `/api/sea-weather?lat=&lon=` | Clima marino: olas, marejada, temp. mar |
| GET | `/api/iss` | Posición de la ISS + tripulación |
| GET | `/api/iss/passes?lat=&lon=` | Predicciones de paso de la ISS |
| GET | `/api/vessels?lat_min&lat_max&lon_min&lon_max` | Buques (bbox) |
| GET | `/api/vessel/{mmsi}` | Detalle del buque por MMSI |
| GET | `/api/vessels/stats` | Conteo de buques por tipo |
| GET | `/api/ports?lat=&lon=&radius_km=` | Puertos cercanos |
| GET | `/api/port/{code}` | Detalle del puerto por UN/LOCODE |
| POST | `/api/chat` | Chat BYOK |
| POST | `/api/chat/stream` | Chat BYOK con streaming SSE |
| GET | `/api/playground/system` | Métricas de salud del sistema |
| GET | `/api/playground/guardrails` | Estadísticas de escaneo/bloqueo de guardrails |
| GET | `/api/playground/langfuse` | Analíticas de LangFuse |
| POST | `/mcp` | Endpoint HTTP transmitible de MCP |

---

## Gestión de Contexto y Límites de Tasa

VoyageIntel utiliza una arquitectura de llamada a herramientas donde el LLM realiza múltiples llamadas a la API por consulta. Hemos implementado varias estrategias para gestionar el uso de tokens:

- **Ventana de historial de chat** — Solo se envían los últimos 6 mensajes al LLM por solicitud, reduciendo los tokens de entrada mientras se preserva el contexto.
- **Límite de resultados** — Los resultados de las herramientas tienen un defecto de 50 elementos con `total_count` siempre devuelto, evitando el desbordamiento de la ventana de contexto.
- **Reintento con retroceso exponencial** — Los errores de límite de tasa activan reintentos automáticos (hasta 3 intentos, esperas de 30s/60s).
- **Prompts de sistema duales** — El chat web usa formato HTML, la CLI usa markdown, manteniendo las respuestas ligeras según la superficie.
- **Streaming SSE** — La respuesta final del LLM se transmite token por token vía Server-Sent Events para una respuesta percibida más rápida.

> 💡 **Consejo:** Limpia el historial del chat antes de consultas complejas para obtener mejores resultados. Los usuarios con planes gratuitos de LLM deberían considerar modelos más ligeros (ej. `claude-haiku-4-20250514`, `gpt-4o-mini`).

---

## Hoja de Ruta (Roadmap)

| Característica | Estado |
|----------------|--------|
| Seguimiento de vuelos en tiempo real (ADSB.lol) | ✅ Hecho |
| Monitoreo de aeronaves militares | ✅ Hecho |
| Seguimiento de satélites (6 categorías) | ✅ Hecho |
| Seguimiento de ISS + predicciones de paso | ✅ Hecho |
| Globo 3D de CesiumJS | ✅ Hecho |
| Servidor MCP (25+ herramientas) | ✅ Hecho |
| Chat AI BYOK con streaming SSE | ✅ Hecho |
| Panel `/playground` | ✅ Hecho |
| Seguimiento de buques AIS vía aisstream.io | ✅ Hecho |
| Base de datos de puertos (World Port Index) | ✅ Hecho |
| Clima marino (olas, marejada, temperatura del mar) | ✅ Hecho |
| Geocodificación de Google Maps con caché | ✅ Hecho |
| Consultas multi-dominio (aire + mar) | ✅ Hecho |
| Integración MCP de Claude Desktop | ✅ Probado |
| Integración MCP de Claude Code | ✅ Probado |
| Integración MCP de VS Code + GitHub Copilot | ✅ Probado |
| Buques en globo CesiumJS (BillboardCollection, 9 siluetas) | ✅ Hecho |
| Panel de detalle de buque (identidad, movimiento, dimensiones, viaje, clima marino) | ✅ Hecho |
| Desplegables de Navbar (Flights, Satellites, Vessels con casillas + Show All/Hide All) | ✅ Hecho |
| Barra de estado unificada (conteos desglosados por dominio) | ✅ Hecho |
| Publicación en PyPI (`pip install voyageintel`) | ✅ Hecho |
| Despliegue en Railway ([voyage.skyintel.dev](https://voyage.skyintel.dev)) | ✅ Hecho |
| Rama de Guardrails | 🔜 Planeado |
| Estelas de buques (trayecto últimos 30 min) | 🔜 Planeado |
| Monitor de actividad portuaria (llegadas/salidas) | 🔜 Planeado |
| Alertas de correlación multi-dominio | 🔜 Planeado |
| Reproducción histórica / deslizador de tiempo | 🔮 Futuro |
| Capa de inteligencia submarina | 🔮 Futuro |
| Detección de anomalías (rutas inusuales, huecos AIS) | 🔮 Futuro |
| Integración de lista de buques sancionados | 🔮 Futuro |
| Integración de AIS satelital (Spire, exactEarth, ORBCOMM) | 🔮 Futuro |

---

## Relación con SkyIntel

VoyageIntel es la evolución de [SkyIntel](https://github.com/0xchamin/skyintel/tree/railway) (`pip install skyintel`, `skyintel.dev`), una plataforma de seguimiento de aire + espacio. VoyageIntel es el superconjunto: todo lo que hace SkyIntel, más el ámbito marítimo (seguimiento de buques AIS, puertos, clima marino) y futura inteligencia submarina.

| Aspecto | SkyIntel | VoyageIntel |
|--------|----------|-------------|
| **Alcance** | Aire + Espacio | Aire + Mar + Espacio (+ futuro submarino) |
| **Paquete** | `pip install skyintel` | `pip install voyageintel` |
| **Dominio** | `skyintel.dev` | `voyage.skyintel.dev` |
| **Rama** | `railway` | `voyageintel` (default) |
| **Puerto** | 9096 | 9097 |
| **Prefijo config** | `SKYINTEL_` | `VI_` |
| **Herramientas MCP** | 15 (aire + espacio) | 25+ (aire + mar + espacio + multi-dominio) |
| **Ingesta de datos** | Solo sondeo HTTP | Sondeo HTTP + WebSocket (batch) |
| **Indexación espacial** | Ninguna | R\*Tree para buques + puertos |

Ambos proyectos coexisten independientemente y pueden ejecutarse simultáneamente.

---

## Contribuyendo

VoyageIntel es de código abierto bajo la licencia Apache 2.0. Agradecemos las contribuciones:

- 🐛 **Reportes de errores** — Abre un issue con los pasos para reproducirlo
- 💡 **Solicitudes de funciones** — Sugiere ideas vía GitHub Issues
- 🔧 **Pull requests** — Especialmente bienvenidos en:
  - Enriquecimiento de datos marítimos (fotos de buques, mejoras de clasificación)
  - Mejoras en el clasificador de aeronaves (ver `src/voyageintel/flights/classifier.py`)
  - Mejoras en el clasificador de buques (ver `src/voyageintel/vessels/classifier.py`)
  - Rendimiento de renderizado del globo
  - Fuentes de datos adicionales
  - Cobertura de pruebas
  - Documentación

### Configuración de Desarrollo

```bash
git clone https://github.com/0xchamin/skyintel.git
cd skyintel
git checkout voyageintel
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env  # Agrega tus claves de API
voyageintel serve
```

---

## Apoya el Proyecto

Si encuentras útil VoyageIntel, considera apoyar su desarrollo:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/0xchamin)

⭐ **Dale una estrella a este repo** si te resulta útil; ayuda a otros a descubrir el proyecto.

---

## Empresa

¿Necesitas un despliegue gestionado, integraciones personalizadas, soporte SLA o fuentes de datos adicionales?

📧 **Hablemos** — contáctame vía [GitHub Issues](https://github.com/0xchamin/skyintel/issues) o [Buy Me a Coffee](https://buymeacoffee.com/0xchamin) para iniciar una conversación.

---

## Descargo de Responsabilidad

VoyageIntel es un **proyecto educativo y una demostración técnica** que muestra la integración de datos multi-dominio en tiempo real, patrones de llamada a herramientas del [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) e inteligencia geoespacial impulsada por IA.

Todos los datos provienen de **APIs abiertas disponibles públicamente**; no se utilizan datos clasificados, propietarios o restringidos. Las posiciones de vuelos provienen de [ADSB.lol](https://adsb.lol), las de buques de [aisstream.io](https://aisstream.io), los TLE de satélites de [Celestrak](https://celestrak.org), los datos de la ISS de [Open Notify](http://open-notify.org) y el clima de [Open-Meteo](https://open-meteo.com).

- Los datos de vuelos, buques y satélites se proporcionan "tal cual" desde fuentes externas. No se garantiza la exactitud, integridad ni disponibilidad.
- Los datos de aeronaves militares provienen de señales ADS-B públicas. No todas las aeronaves militares transmiten ADS-B.
- La detección de buques militares se basa en códigos de tipo AIS y patrones de nombre. Muchos buques militares desactivan o limitan la transmisión AIS.
- La clasificación de aeronaves (militar/privada/comercial) y la clasificación de buques se basan en patrones y heurísticas conocidas, solo para fines educativos.
- La cobertura de ADSB.lol depende de la densidad de receptores ADS-B voluntarios; algunas regiones tienen cobertura limitada.
- La cobertura AIS depende de la red de receptores terrestres de aisstream.io (~50–70 nm de la costa). Los buques en medio del océano no son visibles. El AIS satelital no está integrado actualmente.
- Los informes y análisis generados por LLM son asistidos por IA y no deben usarse como única fuente para decisiones operativas, de seguridad o protección.
- Las claves de API BYOK se almacenan solo en el localStorage del navegador, nunca se persisten en el servidor.

Este proyecto no está afiliado a ningún gobierno, ejército o agencia de inteligencia. Las posiciones de aeronaves, buques y satélites mostradas son aproximadas y **no** deben utilizarse para navegación, decisiones críticas de seguridad o fines operativos.

---

## Licencia

Apache 2.0 — ver [LICENSE](LICENSE) para detalles.

---

Construido con ❤️ por [0xchamin](https://buymeacoffee.com/0xchamin)
