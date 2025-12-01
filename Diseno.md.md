# 3. Diseño de Software

## Principios **SOLID**

En este proyecto, los principios SOLID se consideran como guía para el diseño.  
Al inicio no todos se aplican de manera estricta, pero se busca que el sistema crezca manteniendo una base ordenada y fácil de extender.  

### S (Single Responsibility Principle)
- **Actualmente:** Cada clase o interfaz tiene un objetivo claro (ejemplo: `Producto` almacena información de un ítem, `Proveedor` gestiona abastecimiento, `ReporteAuditoria` solo genera registros).  
- **A futuro:** Se intentará evitar que una clase maneje múltiples tareas, separando responsabilidades. Por ejemplo, si más adelante se necesita generar reportes en PDF, se implementará una clase dedicada a ese formato en lugar de sobrecargar `ReporteAuditoria`.  

### O (Open/Closed Principle)
- **Actualmente:** El sistema se diseñó con interfaces que permiten añadir nuevas implementaciones (ejemplo: distintos tipos de `Producto` o `Proveedor`).  
- **A futuro:** Cuando se amplíe la aplicación (por ejemplo, inventarios para diferentes negocios como farmacias o tiendas), se podrán extender las clases existentes creando nuevas implementaciones, sin necesidad de modificar el código base.  

### L (Liskov Substitution Principle)
- **Actualmente:** Todas las clases que implementan una interfaz (`Producto`, `Proveedor`, `Observer`) pueden intercambiarse sin afectar el resto del sistema.  
- **A futuro:** Se mantendrá este principio creando siempre nuevas clases que respeten la misma interfaz, asegurando compatibilidad y evitando errores al sustituir componentes.  

### I (Interface Segregation Principle)
- **Actualmente:** Las interfaces están diseñadas con métodos específicos y no obligan a implementar funcionalidades innecesarias (ejemplo: `Observer` solo define la actualización de cambios en el inventario).  
- **A futuro:** Si surgen nuevas funciones (ej. notificaciones por correo o SMS), se crearán interfaces más pequeñas y enfocadas en lugar de añadir métodos innecesarios a una interfaz existente.  

### D (Dependency Inversion Principle)
- **Actualmente:** El sistema ya depende de interfaces y no de clases concretas, lo que reduce el acoplamiento.  
- **A futuro:** Esto permitirá sustituir implementaciones sin modificar el resto del código (ejemplo: cambiar la lógica de almacenamiento local a una base de datos en la nube sin alterar las clases que consumen esos datos).  

## Patrones de diseño utilizados
- **Abstract Factory:** Se utiliza para la creación de objetos relacionados (productos y proveedores) sin acoplar el código a clases concretas.  
- **Factory Method:** Permite a las subclases decidir qué tipo de objeto crear, facilitando la extensión del sistema con nuevos productos o proveedores en el futuro.  

## Diagramas UML
El diseño de clases incluye los siguientes elementos:
- Interfaces (`Producto`, `Proveedor`, `Cliente`, `Observer`, `InventarioFactory`)  
- Implementaciones concretas (`ConcreteProduct`, `AlertaSistema`, `ReporteAuditoria`)  
- Patrón **Observer** aplicado para mantener actualizado el inventario y generar alertas/reportes cuando cambie el stock.  

![Diagrama UML](img/diagrama.png)


➡️ [Siguiente: Implementación](Implementacion.md)
![Imagen de WhatsApp 2025-08-18 a las 21 21 52_d516f7ea](https://github.com/user-attachments/assets/e6d47f33-2bec-4c7b-91c8-fa23fb326369)

https://github.com/camilorafe/proyecto-dise-o-rst-enterprise/blob/06a3728517f2823beab279ecca8432ed886db4fb/WhatsApp%20Video%202025-11-18%20at%2023.02.21_17cd31af.mp4
