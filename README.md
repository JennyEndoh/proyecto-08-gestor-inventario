### **Proyecto 08: Gestor de Inventario y Alerta de Reposición**

1. #### Descripción del proyecto

Este proyecto consiste en desarrollar un programa en Python que permita gestionar el inventario de un almacén.

El sistema procesará ventas y devoluciones, actualizará las existencias de los productos y comprobará la gestión de stock.

Además, permitirá identificar productos que necesitan reposición y calcular el valor del inventario disponible.



#### 2.Dataset inicial



Se han definido dos estructuras de datos utilizando exclusivamente Python estándar:



inventario: diccionario principal que contiene cuatro productos identificados mediante su SKU.



transacciones: lista de cinco operaciones diarias, incluyendo ventas y devoluciones.



Cada producto contiene su nombre, stock actual, stock mínimo y coste unitario.



Cada transacción contiene el tipo de operación, el SKU del producto y la cantidad de unidades.



#### 3\. Primera funcionalidad: procesamiento de transacciones



Se ha implementado la función procesar\_transacciones(), encargada de gestionar los movimientos del inventario.



La función permite:



Recorrer las transacciones mediante un bucle.



Comprobar que las cantidades sean enteros positivos.



Validar que los SKU existan en el inventario.



Comprobar que haya stock suficiente antes de aceptar una venta.



Actualizar las existencias mediante ventas y devoluciones.



Registrar las operaciones rechazadas como incidencias.





La función devuelve tres resultados: el inventario actualizado, las transacciones aceptadas y las incidencias detectadas.





Prueba con el dataset inicial:



Operaciones aceptadas: 3.



Operaciones rechazadas: 2.



Incidencias: 2.





#### 4\. Segunda funcionalidad: cálculo del valor económico



Se ha implementado la función calcular\_valor\_inventario(), encargada de calcular el valor económico total de las existencias disponibles.



Para ello, se recorre el diccionario del inventario mediante el método .items() y se multiplica el stock actual de cada producto por su coste unitario.



Los resultados individuales se acumulan para obtener el valor total.



Resultado obtenido con el dataset inicial tras procesar las transacciones:



Valor económico del inventario: 995 €.



Esta métrica permite conocer el valor de las existencias que permanecen disponibles en el almacén.



#### 5\. Tercera funcionalidad: detección de reposición



Se ha implementado la función detectar\_reposicion(), que identifica los productos cuyo stock actual está por debajo del stock mínimo establecido.



La función calcula automáticamente las unidades necesarias para alcanzar el nivel mínimo de existencias.



Resultados obtenidos:



Productos que necesitan reposición: 3.



Unidades totales que se necesitan reponer: 7.



Productos identificados: Teclado RGB, Monitor 24 y Audífonos Pro.



Esta funcionalidad permite detectar posibles roturas de stock y anticipar las necesidades de compra.



#### 6\. Cuarta funcionalidad: generación del informe final



Se ha desarrollado la función mostrar\_informe(), encargada de presentar de forma organizada los resultados obtenidos por las funciones anteriores.



El informe incluye:



Inventario actualizado después de procesar las transacciones.



Número de transacciones aceptadas e incidencias detectadas.



Detalle de los errores encontrados.



Valor económico total del inventario.



Productos que necesitan reposición y unidades necesarias.



Esta funcionalidad permite visualizar rápidamente el estado del inventario y facilita la toma de decisiones relacionadas con las compras y el control de existencias.

