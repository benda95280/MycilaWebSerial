# MycilaWebSerial (benda95280 fork)

[![GPLv3 license](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.txt)
[![GitHub latest commit](https://badgen.net/github/last-commit/benda95280/MycilaWebSerial)](https://github.com/benda95280/MycilaWebSerial/commit/)

MycilaWebSerial is a Serial Monitor for ESP32 that can be accessed remotely via a web browser. Webpage is stored in program memory of the microcontroller.

This repository is a maintained fork of [mathieucarbou/MycilaWebSerial](https://github.com/mathieucarbou/MycilaWebSerial) (itself based on the UI from [asjdf/WebSerialLite](https://github.com/asjdf/WebSerialLite), under GPL v3), tailored for Tamaboushi / ESP32 debugging workflows.

## Changes (vs upstream)

- **Split Logs / Debug console** with a draggable vertical divider (bounded DOM panes: `MAX_MAIN_LINES = 500`, `MAX_DEBUG_LINES = 600`)
- **Connection status LED indicator** and disabled input styling when disconnected
- **Typed command & argument autocomplete** (`Tab` / `Shift+Tab`) with live type/range hints via `<basePath>/commands`
- **Client state API**: `onClientState(cb)` and `clientCount()`
- **Optimized WebSocket gateway URL**: resolves `${basePath}ws` relative to the current portal path
- **Batching / line buffering** optimizations for high-throughput logging (e.g. with an external `SerialForwarder`)
- Simplified callbacks, fixed UI, WebSocket auto-reconnect, command history (`localStorage`), optional `/logo` fallback to title
- Tested with **Arduino 3.3.x / ESP-IDF 5.5.x** (up to Arduino `3.3.13` / ESP-IDF `5.5.6`)

> **WebSocket client limit note**: the macro name is `WSL_MAX_WS_CLIENTS` (defined in `src/MycilaWebSerial.h`). The automatic `_ws->cleanupClients(WSL_MAX_WS_CLIENTS)` call is currently commented out in `send()`.

To add a logo, add a handler for `/logo` to serve your logo in the image format you want, gzipped or not.
You can use the [ESP32 embedding mechanism](https://docs.platformio.org/en/latest/platforms/espressif32.html).

## Preview

![Preview](docs/preview.png)

[DemoVideo (original WebSerialLite UI)](https://www.bilibili.com/video/BV1Jt4y1E7kj)

## Performance & Footprint

Measured on **ESP32 (80 MHz)** with `SerialForwarder` lazy 8 KB buffering (`WS_MAX_QUEUED_MESSAGES=16`, 1 active WebSocket client, 0 dropped bytes):

- **2 KB burst**: `468.1 KB/s` write (`4 273 µs`), `240.7 ms` drain
- **9 KB burst**: `55.7 KB/s` write (`161 559 µs`), `961.3 ms` sustained drain (**`~9.4 KB/s`**, i.e. ~150+ lines of 60 chars/s)
- **Embedded portal size** (`src/MycilaWebSerialPage.h`): **`6 365 B` gzipped** (`~22.4 KB` minified / `~39.6 KB` raw HTML/CSS/JS)

## Features

- Works on WebSockets
- Realtime logging with dedicated Debug split pane
- Supports multiple simultaneous Serial Monitors (see `WSL_MAX_WS_CLIENTS`)
- Uses Async WebServer for better performance
- Compact gzipped web UI (`~6.4 KB` in Flash `PROGMEM`)
- Optional per-line timestamp
- Event driven
- Typed `Tab` / `Shift+Tab` autocomplete with live argument hints

## Dependencies

- [ESP32Async/ESPAsyncWebServer](https://github.com/ESP32Async/ESPAsyncWebServer)

## Usage

```c++
  WebSerial webSerial;

  webSerial.onMessage([](const std::string& msg) { Serial.println(msg.c_str()); });
  webSerial.begin(server);

  webSerial.print("foo bar baz");
```

If you need line buffering to use print(c), printf, write(c), etc:

```c++
  WebSerial webSerial;

  webSerial.onMessage([](const std::string& msg) { Serial.println(msg.c_str()); });
  webSerial.begin(server);

  webSerial.setBuffer(100); // initial buffer size

  webSerial.printf("Line 1: %" PRIu32 "\nLine 2: %" PRIu32, count, ESP.getFreeHeap());
  webSerial.println();
  webSerial.print("Line ");
  webSerial.print(3);
  webSerial.println();
```

`WebSerial` is a class. It is not a static instance anymore.
This allows you to initialize it only when needed in order to save memory space:

```c++
  WebSerial* webSerial = nullptr;

  void setup() {
    if (shouldEnableWebSerial) {
      webSerial = new WebSerial();
      webSerial->onMessage([](const std::string& msg) { Serial.println(msg.c_str()); });
      webSerial->begin(server);
    }
  }

  void loop() {
    if (webSerial) {
      webSerial->print("foo bar baz");
    }
  }
```

## Command Autocomplete & Argument Hints (Tab / Shift+Tab)

The portal fetches `<basePath>/commands` (e.g. `/webserial/commands`) once when connecting and supports two response formats:

1. **Legacy command list (`Array`)** — command-name completion only:
   ```json
   ["help", "get_stats", "set_scene"]
   ```
2. **Typed schema (`Object`)** — command + argument completion and live range/type hints:
   ```json
   {
     "cmds": {
       "help": [],
       "set_fatigue": [{ "n": "value", "t": "int", "min": 0, "max": 100 }],
       "set_wind":    [{ "n": "factor", "t": "float", "min": -2, "max": 2 }],
       "set_weather": [
         { "n": "type", "t": "enum", "v": ["none", "sunny", "cloudy", "rainy", "storm"] },
         { "n": "mins", "t": "int", "opt": 1, "min": 1, "max": 1440 }
       ],
       "set_scene":   [{ "n": "scene", "t": "dyn", "src": "scenes" }]
     },
     "dyn": {
       "scenes": ["BOOT", "MAIN", "STATS"]
     }
   }
   ```

### Supported argument types (`t`)
- `int` / `float`: displays a live hint pill above the input (`<name: int [min..max] (opt)>` / `<name: float [min..max]>`).
- `str`: displays `<name: string (opt)>`.
- `enum`: filters inline choices (`v`), completes the longest common prefix, and cycles matches with `Tab` / `Shift+Tab` (or click).
- `dyn`: same as `enum`, referencing a shared list under `dyn[src]` (e.g. registered scenes or debug flags).
- `opt: 1`: marks an argument as optional.

### Rebuilding the embedded page
After editing `portal/index.html`, regenerate `src/MycilaWebSerialPage.h`:
```bash
cd portal && npm run build
```
