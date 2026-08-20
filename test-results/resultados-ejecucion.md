# Resultados de ejecucion - Historia 01

Fecha: 2026-08-20
Suite: `tests/pruebas-checkout/checkout.spec.ts`

La suite final se ejecuto en Chromium, Firefox y WebKit. Cada proyecto ejecuto 14 escenarios mas el seed. El resultado fue 42/42 estados correctos: cinco casos marcados con `test.fail` fallaron por defectos funcionales esperados y Playwright los clasifico correctamente.

| Proyecto | Estados | Funcionales PASS | Defectos esperados | Sin sanar |
|---|---:|---:|---:|---:|
| Chromium | 15/15 | 9 | 5 | 0 |
| Firefox | 15/15 | 9 | 5 | 0 |
| WebKit | 15/15 | 9 | 5 | 0 |

Healing: TC-09 se marco como BUG-H01-005; TC-13 se corrigio con selectores data-test y validacion de overview; TC-14 se corrigio para evitar locators vivos al mutar botones. No quedaron fallos de automatizacion sin sanar.
