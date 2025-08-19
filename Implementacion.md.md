# 4. Implementación

Aquí se documentará la implementación con:  
- Estructura del código : 
Estructura del Proyecto (Maven - Java)

pom.xml
Archivo de configuración de Maven, donde se definen las dependencias y la configuración del proyecto.
src/main/java/com/inventariosdiseno/app/
Carpeta que contiene el código fuente principal del proyecto. Aquí se encuentran todas las clases e interfaces que representan la lógica y estructura del sistema, basadas en el diagrama de clases:
• App.java → Clase principal con el método main.
• InventarioFactory.java, TemplateFactory.java → Interfaces y clases abstractas para la creación de productos y proveedores.
• Producto.java, Proveedor.java, Cliente.java, Observer.java → Interfaces que definen los métodos y atributos principales de cada entidad.
• ConcreteProduct.java, AlertaSistema.java, ReporteAuditoria.java → Clases concretas que implementan las interfaces del sistema.
src/test/java/com/inventariosdiseno/app/
Carpeta destinada a las pruebas unitarias del proyecto.
• AppTest.java → Clase para pruebas básicas.
target/
Carpeta generada automáticamente por Maven al compilar el proyecto.
• Contiene los archivos .class y otros archivos generados.
• Puede eliminarse antes de comprimir el proyecto, ya que se regenera al compilar.
- Este es un proyecto con la estructura basica que se muestra en nuestro diagrama de clases

Para compilar y ejecutar el proyecto

mvn clean install
mvn exec:java "-Dexec.mainClass=com.inventariosdiseno.app.App"

Para verificar mas a fondo el codigo se puede encontrar en la seccion CODE de GitHub.

➡️ [Siguiente: Análisis Técnico](Analisis.md)
