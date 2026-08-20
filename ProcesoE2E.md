# Pruebas Agénticas de Extremo a Extremo (End-to-End)

## Descripción General del Flujo de Trabajo

Este prompt guía un flujo de QA en 7 pasos usando servidores MCP y agentes de IA: historia de usuario, plan, exploración manual, automatización, healing, reporte y commit.

## PASO 1: Leer la Historia de Usuario

Leer `historias/Historia-01.md` y resumir requerimientos, criterios de aceptación, alcance, URL y credenciales.

## PASO 2: Crear el Plan de Pruebas

Usar `playwright-test-planner` para leer la historia, explorar la URL y credenciales, cubrir happy path, negativos, edge cases, navegación y UI, y guardar `specs/plan-pruebas-checkout.md`. Cada caso debe tener título, pasos, resultados esperados y datos.

## PASO 3: Realizar Pruebas Exploratorias

Leer el plan y ejecutar manualmente cada escenario con Playwright MCP. Verificar resultados, tomar capturas en estados clave y documentar resultados, inconsistencias, bugs y evidencia.

## PASO 4: Generar Scripts de Automatización

Usar `playwright-test-generator` con el plan y hallazgos exploratorios. Crear scripts TypeScript para cada escenario en `tests/pruebas-checkout/`, con expect(), localizadores robustos, waits, hooks, comentarios complejos y Chromium, Firefox y WebKit. Ejecutar la suite.

## PASO 5: Ejecutar y Sanar (Heal) las Pruebas Automatizadas

Usar `playwright-test-healer` para ejecutar `tests/pruebas-checkout/`, analizar fallos, corregir selectores/esperas/aserciones, repetir hasta estabilizar y documentar en `test-results/resultados-ejecucion.md` y `test-results/pruebas-fallidas.md`.

## PASO 6: Generar el Reporte de Pruebas

Crear `test-results/Reporte-Pruebas-H01.md` con resumen ejecutivo, resultados manuales y automatizados, healing, defectos, cobertura, brechas y recomendaciones.

## PASO 7: Confirmar Cambios (Commit) al Repositorio Git

Repositorio: https://github.com/Pathy-code/Agentic-03

Inicializar Git si hace falta, preparar todos los artefactos, crear un commit con el mensaje solicitado, subir los cambios y proporcionar un resumen.
