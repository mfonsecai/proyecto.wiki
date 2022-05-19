| Campo| Información|
| -----| ---- |
| Nombre | Retirar de la cuenta |
| Descripción |Se buscara una cuenta existente con el numero de identificación. Si se encuentra una cuenta asociada al numero se mostrara los datos. |
| Datos entrada| Numero de identificación |
| Datos salida| N/A |
| Actor | Cliente |
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
|Mockup|![c2](https://user-images.githubusercontent.com/102571303/169193307-6bca4af6-ee48-466c-aeea-d078e2a543b5.PNG)
|Autor|Maria Jose Fonseca Ibañez|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Buscar Cuenta"| 2.1 Validar que los datos no estén vacíos o inconsistentes |
| | 2.2 Buscar cuenta de ahorro con numero de identificación|
| 3. Mostrar datos relacionados con el numero de identificación ingresado|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No se encontró  |
|  | 3.2. Mensaje en pantalla "No se encontró la cuenta "|
|  | 3.3. Volver a la pantalla de inicio|