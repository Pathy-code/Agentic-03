# Exploracion manual - Historia 01

Fecha: 2026-08-20
Aplicacion: https://www.saucedemo.com/
Credenciales: standard_user / secret_sauce

| Caso | Estado | Resultado |
|---|---|---|
| TC-01 a TC-05 | PASS | Carrito, formulario, overview, totales y controles correctos. |
| TC-06 | FAIL | Cancel desde overview vuelve a inventory en vez de cart. |
| TC-07 | PASS | Confirmacion y vaciado de carrito correctos. |
| TC-08 a TC-11 | FAIL | Nombres numericos/especiales/espacios, ZIP invalido y carrito vacio son aceptados. |
| TC-12 y TC-13 | PASS | Autorizacion y responsive 390x844 correctos. |
| TC-14 | PASS | Fronteras y persistencia cubiertas por automatizacion. |

Defectos: BUG-H01-001 nombres permisivos; BUG-H01-002 ZIP permisivo; BUG-H01-003 orden vacia; BUG-H01-004 destino de Cancel; BUG-H01-005 nombres solo espacios.

Evidencia local: `overview-desktop.png`, `checkout-step-one-mobile.png` y snapshots Playwright MCP. Se observaron 404 de recursos y 401 de telemetria externa sin impacto funcional aparente.
