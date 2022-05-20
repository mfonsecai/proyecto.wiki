| Campo| Información|
| -----| ---- |
| Nombre | Crear Cuenta |
| Descripción | Crear una cuenta de ahorros, con los datos nombre completo, tipo y numero de identificación, monto inicial "Puede ser 0". Luego se asigna automáticamente un número de cuenta y la fecha de creación, posteriormente le permitirá adicionar o retirar dinero de la cuenta. |
| Datos entrada| Nombres completos, tipo de identificación y valor inicial |
| Datos salida| Fecha de creación y numero de cuenta  |
| Actor | Cliente |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
|Mockup|![image](https://user-images.githubusercontent.com/102571303/169190937-682fcdce-5b7a-4485-82d4-4a7ab07eedfb.png)
|Autor|Maria Jose Fonseca Ibañez|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Nueva cuenta"|
| 3. Hacer click en "Crear Cuenta"|3.1 Validar que los datos no estén vacíos o inconsistentes |
| | 3.2 Generar número de cuenta  y fecha de creación|
|4. Almacenar datos|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de inicio|