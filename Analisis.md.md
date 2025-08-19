# 5. Análisis Técnico

## Cohesión
El diseño mantiene un **alto nivel de cohesión**: cada clase tiene una función bien definida (ej. `ReporteAuditoria` se limita a registrar información de inventario, `AlertaSistema` a notificar cambios críticos). Esto mejora la mantenibilidad y claridad del código.  

## Acoplamiento
El sistema busca **bajo acoplamiento** gracias al uso de interfaces y patrones de diseño. Esto permite que los módulos sean independientes y fáciles de modificar o reemplazar (ejemplo: cambiar el sistema de alertas sin afectar la lógica de productos).  

## Atributos de calidad
- **Rendimiento:** Se optimiza al manejar solo la información necesaria de los productos y proveedores, evitando sobrecarga en memoria.  
- **Escalabilidad:** Gracias a los patrones Abstract Factory y Observer, el sistema puede ampliarse con nuevos tipos de reportes, productos o proveedores sin reestructurar la base del código.  
- **Seguridad:** Se planteará control de acceso para garantizar que solo usuarios autorizados puedan modificar o eliminar inventario.  

➡️ [Siguiente: Créditos y Roles del Equipo](Creditos.md)
