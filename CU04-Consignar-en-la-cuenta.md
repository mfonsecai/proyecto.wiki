| Campo| Información|
| -----| ---- |
| Nombre | Consignar en la Cuenta |
| Descripción |Consignar dinero en la cuenta de ahorros previamente buscada, se necesita que el monto a consignar sea mayor a 0.|
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | Cliente |
| Requerimiento  base  | RQ04|
| Precondiciones  | Cuenta Existente|
| Postcondiciones | N/A |
|Mockup|![image](https://user-images.githubusercontent.com/102571303/169210898-f4cf4aa2-57fc-478f-a0ba-ad5faf609f30.png)
|Autor|Maria Jose Fonseca Ibañez|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Consignar"| 2.1 Validar que los datos no estén vacíos o inconsistentes |
| | 2.3 Validar transacción|
|  3. Modificar saldo|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No se realizo la consignación |
|  | 3.2. Mensaje en pantalla "No se pudo completar su transacción "|
|  | 3.3. Volver a la pantalla de inicio|