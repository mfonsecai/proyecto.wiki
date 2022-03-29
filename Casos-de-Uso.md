| Campo| Información|
| -----| ---- |
| Autor |Mariajose-28-03-2022 |
| Nombre | AplicaciónCreditoBancario |
| Descripción | Se construira una aplicación para simular un crédito bancario con los datos de número de identificación, nombres y dinero que desea solicitar. Se asignara un número y una fecha de creación. Se tiene que permitir adicionar o retirar de la cuenta de ahorros. |
| Datos entrada| Nombres completos, numero de identificacion, valor inicial |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentas](https://i.picasion.com/pic92/e61ad26f68e57454727512a85bbf58cc.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
||4.Validar la fecha de creación|
||5. Validar la fecha de creación|
| |6. Generar el mensaje de asignación y creación. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de cuenta de ahorros|
