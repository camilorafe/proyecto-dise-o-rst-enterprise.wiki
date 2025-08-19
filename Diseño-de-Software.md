# 3. Diseño de Software

## Principios **SOLID**
- **S (Single Responsibility):** Cada clase tiene una responsabilidad clara (ej. `Producto` gestiona datos del producto, `Proveedor` maneja abastecimiento, `Observer` se encarga de actualizaciones del stock).  
- **O (Open/Closed):** El sistema es abierto a extensiones (agregar nuevos tipos de productos, reportes, alertas) sin modificar el código existente.  
- **L (Liskov Substitution):** Las interfaces (`Producto`, `Proveedor`, `Cliente`, `Observer`) permiten intercambiar implementaciones concretas sin afectar el comportamiento del sistema.  
- **I (Interface Segregation):** Se definen interfaces específicas (ej. `Observer`, `Cliente`, `Proveedor`) evitando que las clases implementen métodos que no necesiten.  
- **D (Dependency Inversion):** El sistema depende de **interfaces y abstracciones**, no de implementaciones concretas, facilitando la escalabilidad y mantenibilidad.  

## Patrones de diseño utilizados
- **Abstract Factory:** Se utiliza
<img width="860" height="1547" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/8f584089-0c70-4694-a8e7-bda4f3f04673" />
<img width="860" height="1547" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/a6d66c0c-98e0-4f25-9bd7-17e4df5b3e48" />
 para la creación de objetos relacionados (productos y proveedores) sin acoplar el código a clases concretas.  
- **Factory Method:** Permite a las subclases decidir qué tipo de objeto crear, facilitando la extensión del sistema con nuevos productos o proveedores en el futuro.  

## Diagramas UML
El diseño de clases incluye los siguientes elementos:
- Interfaces (`Producto`, `Proveedor`, `Cliente`, `Observer`, `InventarioFactory`)  
- Implementaciones concretas (`ConcreteProduct`, `AlertaSistema`, `ReporteAuditoria`)  
- Patrón **Observer** aplicado para mantener actualizado el inventario y generar alertas/reportes cuando cambie el stock.  

![Diagrama UML](img/diagrama.png)

➡️ [Siguiente: Implementación](Implementacion.md)
