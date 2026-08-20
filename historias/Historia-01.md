# Historia de Usuario 01: Proceso de checkout de e-commerce

## Título de la Historia
Como cliente, quiero completar mi compra a través de un proceso de checkout para poder ordenar productos en línea.

## Descripción de la Historia
Implementar un flujo de checkout completo que permita revisar el carrito, ingresar información de envío, seleccionar método de pago y confirmar la orden.

## URL de la Aplicación
https://www.saucedemo.com/

## Credenciales de Prueba
- Username: `standard_user`
- Password: `secret_sauce`

## Criterios de Aceptación

### AC1: Revisión del Carrito
Usuario autenticado con artículos ve nombre, descripción, precio, cantidad, total y opciones Continue Shopping/Checkout.

### AC2: Ingreso de Información de Checkout
Checkout muestra First Name, Last Name y Zip/Postal Code obligatorios; campos vacíos muestran el error correspondiente.

### AC3: Resumen de la Orden
Datos válidos llevan a overview con artículos, pago, envío, subtotal, impuesto, total, Cancel y Finish.

### AC4: Finalización de la Orden
Finish lleva a confirmación con mensaje de éxito y Back Home.

### AC5: Manejo de Errores
Datos inválidos o incompletos deben mostrar errores y bloquear el avance.

### AC6: Validación de nombres
Números, espacios y vacíos en First Name/Last Name deben rechazarse.

### AC7: Validación de ZIP
Letras, caracteres especiales, espacios y vacío en ZIP deben rechazarse.

## Reglas de Negocio

1. Los campos son obligatorios.
2. No se permiten campos vacíos ni espacios en nombres.
3. Se requiere sesión iniciada.
4. El carrito no puede estar vacío al continuar.
5. Confirmar vacía el carrito.
6. Cancelar vuelve al carrito.

## Notas Técnicas
Usar Playwright en Chrome, Firefox y Safari; cubrir responsive móvil, validaciones, navegación y botón atrás.
