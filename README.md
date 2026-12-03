# Okou Planet Patrol

A rotary arcade game for the **M5Stack Dial** (`m5stack/dial`). Turn the dial to aim, press the front button to fire, and defend the outer shield.

## Supported Boards

| Board ID | Model | SoC | Flash | `m5_board_id` |
|---|---|---|---|---|
| `m5stack/dial` | M5Stack Dial | `esp32s3` | 8 MB (Quad) | `12` |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `okou-planet-patrol` | [Okou Planet Patrol](projects/okou-planet-patrol/README.md) | `m5stack/dial` | `860f6db6-f318-485d-9341-775f6f556c94` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## EspHub Publishing

The [Projects workflow](https://github.com/bingjiez666/okou-planet-patrol/actions/workflows/projects.yml) builds with ESP-IDF 5.5.4. With the `ESPHUB_API_KEY` Actions secret configured, it publishes from `main` and release tags, or when dispatched with publishing enabled.

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.

The MIT-licensed build scaffold and original submission are from [awesome-m5stack-dial PR #10](https://github.com/esphub-ai/awesome-m5stack-dial/pull/10).
