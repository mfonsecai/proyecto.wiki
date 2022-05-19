| Campo| Información|
| -----| ---- |
| Nombre | Retirar de la Cuenta |
| Descripción |Retirar dinero de la cuenta de ahorros previamente buscada, se requiere que el monto a retirar sea menor o igual al saldo existente en la cuenta.|
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | Cliente |
| Requerimiento  base  | RQ03|
| Precondiciones  | Cuenta Existente|
| Postcondiciones | N/A |
|Mockup|![image](https://user-images.githubusercontent.com/102571303/169210829-6972077c-0676-4ccd-a777-e54c3bdbbadb.png)
|Autor|Maria Jose Fonseca Ibañez|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Retirar"| 2.1 Validar que los datos no estén vacíos o inconsistentes |
| | 2.2 Validar que el monto a retirar sea menor o igual al saldo en la cuenta|
| | 2.3 Validar transacción|
|  4. Modificar saldo|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No se realizo la transacción |
|  | 3.2. Mensaje en pantalla "No se pudo completar su transacción "|
|  | 3.3. Volver a la pantalla de inicio|