# Modulo de Empleados y Equipos de Trabajo.

## Requerimientos.

### Introducción:
Este módulo se encargará de Administrar la mayoría de las entidades del sistema (Empleados, Equipos de Trabajo, Clientes, Ordenes de Compra y Tipo de Recurso) mediante las acciones típicas de un CRUD es decir Listar, Ver detalles, Guardar, Editar y Eliminar, por lo que es el módulo más extenso del sistema sin embargo también es el menos complejo.

### Consideraciones:
* La información se debe conservar de alguna manera aun ante eliminaciones.
* El campo de nombre y apellido del empleado debe siempre coincidir con el campo nombre y apellido de su usuario asignado.
* La disponibilidad de todas las acciones de los catálogos dependerán si el usuario en cuestión tiene el permiso para realizar esa acción.
* La fotos son deseables pero no indispensables.
