# Plan Integral de Pruebas - Checkout Historia 01

## Application Overview

Plan E2E para SauceDemo (https://www.saucedemo.com/) con `standard_user / secret_sauce`. Datos válidos: Backpack ($29.99), Bike Light ($9.99), Ana, Usuario, 12345. Totales de referencia: subtotal $39.98, tax $3.20, total $43.18. Selectores observados: atributos `data-test`, roles y `a.shopping_cart_link`. Ejecutar en Chromium, Firefox, WebKit y viewport móvil.

## Test Scenarios

### TC-01 AC1 - Revisar carrito con múltiples artículos y controles
Login, agregar Backpack y Bike Light, abrir carrito, validar nombres, descripciones, precios, cantidades, badge 2, Remove, Continue Shopping y Checkout.

### TC-02 AC1 - Carrito con un artículo y eliminación
Agregar Backpack, eliminarlo, verificar carrito vacío, badge ausente y Continue Shopping.

### TC-03 AC2 - Formulario y campos obligatorios
Abrir checkout, validar tres campos y errores secuenciales de First Name, Last Name y Postal Code vacíos.

### TC-04 AC2/AC3 - Overview válido
Completar Ana, Usuario y 12345; validar URL overview, artículos, nombres y precios.

### TC-05 AC3 - Pago, envío y totales
Con dos productos validar SauceCard #31337, Free Pony Express Delivery!, subtotal $39.98, tax $3.20, total $43.18, Cancel y Finish.

### TC-06 AC3 - Cancelar checkout
Cancel desde step one debe volver a cart. Cancel desde overview debe volver a cart conservando artículos; registrar divergencia.

### TC-07 AC4 - Finalizar orden
Finish debe mostrar confirmación, Thank you, Back Home y vaciar el carrito al volver a inventory.

### TC-08 AC5/AC6 - Nombres numéricos y especiales
Probar 123/456 y caracteres especiales; esperar errores y bloqueo.

### TC-09 AC5/AC6 - Nombres vacíos o espacios
Probar campos vacíos y compuestos solo por espacios; esperar errores y bloqueo.

### TC-10 AC7 - ZIP inválido
Probar letras, caracteres especiales, espacios y valor válido; esperar errores para inválidos y avance para 12345.

### TC-11 Edge - Checkout con carrito vacío
Resetear estado, abrir carrito vacío, intentar Checkout, Continue y Finish; no debe poder crearse orden.

### TC-12 Navegación y autorización
Logout, acceso directo sin sesión, Cancel, botón atrás y menú con All Items, About, Logout y Reset App State.

### TC-13 UI y responsive
Ejecutar flujo en desktop y 390x844; validar campos, botones, límites de viewport, texto alternativo Pony Express y ausencia de solapamientos.

### TC-14 Edge - Fronteras y persistencia
Probar nombres de un carácter y ZIP mínimo; agregar los seis productos, comprobar cantidades/subtotal, cancelar y reabrir sin pedido parcial.
