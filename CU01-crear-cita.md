## # ## 
| Campo| Información| 
| -----| ---- | 
| Nombre | Aplicación Credito Bancario |
| Descripción | Se construirá una aplicación para simular un crédito bancario con los datos de número de identificación, nombres y dinero que desea solicitar. Se deberá ingresar un valor inicial, ya sea cero. La aplicación permitirá adicionar o retirar de la cuenta de ahorros. Luego de haber digitado correctamente los datos se asignara un número y una fecha de creación. | 
| Datos entrada| Nombres completos, numero de identificación, valor inicial. |
| Datos salida| Numero de cuenta y fecha de creación.| 
| Actor | Usuario | 
| Requerimiento  base  | RQ01| 
| Precondiciones  | N/A| 
| Postcondiciones | N/A | 
| Mockup| ![mockupcuentas](![image](https://user-images.githubusercontent.com/102571303/162123987-d4e97163-5124-43bf-838d-7328603705c6.png))| 
| Autor |Mariajose-28/03/2022 | 
## Flujo 
| Actor | Sistema| 
| -----| ---- | 
| 1. Registrar los datos entrada |  | 
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos. | 
|| 4.Validar el numero y la fecha de creación.|| 
||5. Generar el mensaje de asignación y creación. | 
## Excepciones
| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos. | 3.1. No almaceno.  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"| 
|  | 3.3. Volver a la pantalla de cuenta de ahorros.|