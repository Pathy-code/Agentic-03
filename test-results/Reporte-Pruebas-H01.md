# Reporte de Pruebas - Historia 01

Fecha: 2026-08-20
Aplicacion: https://www.saucedemo.com/

## Resumen ejecutivo

Se planificaron 14 casos, se ejecutaron 14 manualmente y 42 ejecuciones automatizadas (14 por navegador). Estado general: **FAIL funcional / PASS de automatizacion**. Los 42 estados Playwright finales son correctos, con 9 escenarios funcionales PASS y 5 defectos esperados por navegador; no hay casos bloqueados sin sanar.

## Resultados manuales

Pasaron carrito, checkout valido, overview, totales, finalizacion, autorizacion y responsive movil. Fallaron validaciones de nombres/ZIP, checkout vacio y destino de Cancel. Evidencia: `overview-desktop.png` y `checkout-step-one-mobile.png`.

## Automatizacion y healing

Chromium, Firefox y WebKit: 15/15 estados correctos por proyecto incluyendo seed. El healing corrigio TC-09, TC-13 y TC-14. Los defectos permanecen marcados con `test.fail` para no ocultarlos.

## Registro de defectos

- BUG-H01-001, Alta: nombres numericos/especiales aceptados; esperado bloqueo, real overview.
- BUG-H01-002, Alta: ZIP alfanumerico/especial aceptado; esperado error, real overview.
- BUG-H01-003, Critica: orden con carrito vacio; esperado bloqueo, real confirmacion con total $0.00.
- BUG-H01-004, Media: Cancel desde overview; esperado cart, real inventory.
- BUG-H01-005, Alta: nombres solo espacios; esperado error, real overview.

Todos fueron reproducidos manualmente y en los tres navegadores.

## Cobertura y recomendaciones

AC1: TC-01/02. AC2: TC-03/04. AC3: TC-04/05/06. AC4: TC-07. AC5: TC-08/09/10. AC6: TC-08/09. AC7: TC-10. Navegacion: TC-06/12. Responsive: TC-13. Fronteras: TC-14.

Brechas: no se cubrieron todos los tamaños móviles ni red degradada. Prioridad: bloquear carrito vacío, endurecer nombres/ZIP y aclarar destino de Cancel; después convertir los cinco `test.fail` en aserciones normales.
