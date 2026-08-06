

# Alice

> **A**I **L**ocal **I**nteractive **C**ross-device **E**ngine
>
> Misma sesión de IA, en cualquier lugar. Terminal ↔ Feishu. Sin dependencia en la nube. Compatible con OpenCode (DeepSeek V4), Codex, Claude, Gemini, Kimi.

[![Dev CI](https://github.com/Alice-space/alice/actions/workflows/ci.yml/badge.svg)](https://github.com/Alice-space/alice/actions/workflows/ci.yml)
[![Main Release](https://github.com/Alice-space/alice/actions/workflows/main-release.yml/badge.svg)](https://github.com/Alice-space/alice/actions/workflows/main-release.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/Alice-space/alice)](https://goreportcard.com/report/github.com/Alice-space/alice)
[![Go Reference](https://pkg.go.dev/badge/github.com/Alice-space/alice.svg)](https://pkg.go.dev/github.com/Alice-space/alice)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[中文](./README.zh-CN.md)

- **Acceda a su agente desde cualquier lugar.**
  Terminal en su escritorio. Feishu en su teléfono. Misma sesión, mismo contexto: simplemente use `/session resume`.
- **Elija su IA.**
  OpenCode / DeepSeek V4, Codex, Claude, Gemini, Kimi. Combínelos y adáptelos según el escenario.
- **Cero dependencia en la nube.**
  El CLI del agente se ejecuta en su máquina. Sin claves API, sin dependencia de proveedores.
- **Modo objetivo × DeepSeek = bajo costo.**
  Ejecute docenas de tareas por centavos. Reciba notificaciones en su teléfono cuando se completen.

Un conector de conexión persistente con Feishu para agentes LLM basados en CLI: OpenCode (DeepSeek V4), Codex, Claude, Gemini, Kimi.

Se ejecuta como un entorno de ejecución multi-bot local: recibe mensajes de Feishu a través de WebSocket, los enruta a escenas `chat` o `work`, invoca el CLI LLM configurado y devuelve respuestas, archivos e imágenes. Cero dependencia en la nube: todo se ejecuta en su máquina.

## Documentación

La documentación completa está disponible en **[alice-space.github.io/alice](https://alice-space.github.io/alice/)**.

| | |
|--|--|
| [Tutoriales](https://alice-space.github.io/alice/en/tutorials/quick-start.html) | Ejecute Alice en 5 minutos |
| [Guías paso a paso](https://alice-space.github.io/alice/en/how-to/install.html) | Recetas orientadas a tareas |
| [Referencia de configuración](https://alice-space.github.io/alice/en/reference/configuration.html) | Documentación de cada clave de configuración |
| [Arquitectura](https://alice-space.github.io/alice/en/development/architecture.html) | Arquitectura a nivel de código |

[中文文档 »](https://alice-space.github.io/alice/zh/)

## Inicio rápido

```bash
npm install -g @alice_space/alice
alice setup
# edit ~/.alice/config.yaml
alice --feishu-websocket
```

Luego, en Feishu: `@Alice #work deploy the staging environment` — Alice crea un hilo de tareas, ejecuta su backend LLM y transmite el progreso. Use `/session` en cualquier momento para reanudar la tarea desde su terminal.

## Desarrollo

```bash
make check   # fmt, vet, test, race
make build
make run
```

Guía de contribución: [CONTRIBUTING.md](./CONTRIBUTING.md)

## Licencia

[MIT](./LICENSE)
