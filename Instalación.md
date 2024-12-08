## ¿Cómo instalar el ambiente de desarrollo?

**Para instalar el ambiente de desarrollo necesitas todo lo que se solicita en la wiki de "Requerimientos".**

**-IDE Eclipse**

**-Se puede utilizar Java SE Development Kit (JDK) 17 o superior**

**-Apache Tomcat 9.0.89 (Puerto 8080)**

**-MySQL 8.0.40**

**-MySQL Workbench 8.0.40**

**-mysql-connector-j-8.0.33.jar**

**Para poder modificar la aplicación necesitas instalar y configurar cada uno de los componentes, una vez que todod esté listo puedes empezar a trabajar en el proyecto, recuerda que el package es "mus" en vez de lo que se muestra en Github. No olvides el connector de MySQL.**

## ¿Cómo ejecutar pruebas manualmente?

* Primero debes asegurarte de que el servidor (Tomcat) y la base de datos (mySQL) estén bien configurados y en funcionamientos. Dentro de Eclipse, inicia el servidor haciendo clic derecho sobre el proyecto y seleccionando la opción Run as > Run on Server. Esto te dará un error 404 pero no te asustes, es normal.
Para entrar al sistema ingresa la URL http://localhost:8080/InventarioMussas1/login.jsp o directamente dale clic derecho a el JSP de login.jsp. Introduce las credenciales (por pedido del cliente solo existen unas), que son Cami18 como usuario y 011003 como contraseña, y haz clic en el botón "Iniciar Sesión". Esto te llevará al menú principal del sistema.
En el menú podrás ver 3 opciones, primero selecciona la opción "Registrar Producto" para probar el registro de productos. Para registrar un producto tienes que añadir el nombre del producto, la cantidad y la marca del producto, recuerda llenar todos los espacios correctamente. Después haz clic en el botón "Registrar" y debería salir una pantalla que dice que el producto se registró con éxito.
Posteriormente, selecciona la opción "Consultar Productos" desde el menú principal para probar la consulta de productos y verificar que nuestro producto recién registrado aparece en la lista. 
En esta pantalla, verifica que la tabla muestre correctamente todos los productos registrados, incluyendo el nombre, la cantidad, la marca y el ID del producto (este último no será importante para la tercera opción del menú). Si los datos coinciden con los productos que registraste, Todo está trabajando en orden.
Para probar la eliminación de productos, selecciona la opción "Eliminar Producto" en el menú principal. Ingresa el ID del producto que deseas eliminar (el ID lo puedes consultar desde la opción de "Consultar Producto"), y haz clic en el botón "Eliminar". 
Después, vuelve a la pantalla de "Consultar Productos" para confirmar que el producto ya no aparece en la tabla.
Como prueba adicional puedes intentar pruebas el manejo de errores. Por ejemplo, intenta registrar un producto dejando algunos campos vacíos y verifica que el sistema muestre mensajes de error apropiados. 
Estas pruebas manuales garantizan que todas las funcionalidades del sistema funcionen correctamente. Si alguna funcionalidad no responde como se espera, revisa que tu servidor y base de datos estén bien conectados y si es necesario revisa el código en si (que realmente no debería tener fallos). 

## ¿Cómo implementar la solución en producción en un ambiente local o en la nube como Heroku?
**Por algunos asuntos ajenos al desarrollador, no se pudo continuar con el programa desde IntelliJ. Para que el programa funcione es necesario utilizar la IDE Eclipse y que el puerto sea el 8080. Todos los pasos antes mencionados se tiene que seguir en Eclipse.**

