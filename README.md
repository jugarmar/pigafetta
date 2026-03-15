# Pigafetta

Sistema robótico marino autónomo modular para exploración de la costa mediterránea española.

## El sistema

Boya inteligente de superficie + ROV submarino acoplable + operador en tierra, capaz de operar de forma autónoma o manual para exploración submarina costera.

```
OPERADOR EN TIERRA
│
│  4G / satélite / radio
▼
BOYA INTELIGENTE (superficie)
│
│  tether corto
▼
ROV SUBMARINO (CPS-5)
```

## Repositorios

| Repo | Descripción |
|------|-------------|
| **[pigafetta](https://github.com/jugarmar/pigafetta)** | Hub del proyecto: documentación, specs, legal, marketing, operaciones |
| **[pigafetta-hardware](https://github.com/jugarmar/pigafetta-hardware)** | Diseño mecánico y electrónico (CAD, PCB, BOM) |
| **[pigafetta-firmware](https://github.com/jugarmar/pigafetta-firmware)** | Firmware embebido: controlador de boya, adaptación ROV, protocolos |
| **[pigafetta-web](https://github.com/jugarmar/pigafetta-web)** | Plataforma web: dashboard, mapa en vivo, telemetría |
| **[pigafetta-software](https://github.com/jugarmar/pigafetta-software)** | Ground station, mission planner, pipeline de datos, visión |
| **[pigafetta-simulation](https://github.com/jugarmar/pigafetta-simulation)** | Simulaciones físicas, navegación, cartas náuticas, batimetría |

## Arquitectura

- **Maestro-esclavo**: la boya controla, el ROV ejecuta.
- **3 modos**: tránsito (ROV acoplado), exploración (ROV sumergido), manual (operador controla).
- **Docking mecánico pasivo**: embudo + pestillos + corredera.
- **Desarrollo en fases**: Fase 1 valida con ROV stock → Fase 2 autonomía → Fase 3 rediseño.

## Documentación

Consulta [docs/](docs/) para especificaciones técnicas, research y manuales.
Consulta [brief.md](brief.md) para el documento de diseño original.
