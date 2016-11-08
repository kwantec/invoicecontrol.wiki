# Requerimientos.

## Introducción.

Este módulo se encargara de administrar los logs de los empleados en el sistema, los cuales son el registro de actividades que realizan en un día, es por eso que cada registro que se tenga en el sistema, hace referencia a un día de trabajo del empleado. Además se llevará a cabo un módulo de timesheets el cual registrará una serie de datos de un equipo de desarrollo en particular en un periodo de tiempo establecido, entre los cuales está: días laborales por periodo, equipo de trabajo, miembros del equipo de trabajo y la lista de logs registrados en el sistema organizados por día dentro del periodo de trabajo.

## Consideraciones.

Logs
* 1. Los logs una vez registrados en el sistema no se podrán modificar por el empleado, únicamente tendrán una lista donde podrán ver las entradas que registraron.
* 1. El sistema les debe permitir realizar una entrada de los días aunque este ya haya concluido.
* 1. El sistema le debe mandar un mensaje de confirmación al usuario cuando este quiera guardar la actividad que realizo en un día, y este mensaje debe incluir el texto que el empleado registro.

Timesheets

* Para crear un timesheet es necesaria la siguiente información: Fecha de inicio y fecha final del periodo, equipo de trabajo, y el nombre que tendrá el timesheet.
* La información de un timesheet es única e independiente de los dejas módulos, por lo tanto una vez creado el timesheet la información no se modifica a menos que un usuario con permiso de hacerlo requiera cambiar algún dato proveniente del timesheet, y este cambio únicamente se ve reflejado en ese timesheet.
* La información del timesheet puede ser modificada por un admin con permiso para hacerlo, la información modificable es: entrada de los logs de los empleados, eliminar o agregar un empleado al timesheet aunque no pertenezca al equipo que esta seleccionado, los días de trabajo , etc.

## Modelos

```javascript
Logs: {
    idEmpleado: Number,
    idEquipo: Number,
    nombreEquipo: String,
    fecha: String,
    actividades: String
}
```

```javascript
Timesheet:{
    idEquipo: Number,
    nombreEquipo: String,
    fechaInicio: String,
    fechaFin: String,
    logs: Array
}
```

### Permisos que se necesitarán:

Logs
* empleadoActivo
* logs.usar
* logs.editar

Timesheet
* timesheets.crear
* timesheets.listar
* timesheets.editar
* timesheets.ver
* timesheets.eliminar

Mockups

Logs
![]([url=https://postimg.org/image/3v6ozqu2j/][img]https://s17.postimg.org/3v6ozqu2j/Full_Size_Render_2.jpg[/img][/url])

Timesheet
![]([url=https://postimg.org/image/wjjn2yw8r/][img]https://s17.postimg.org/wjjn2yw8r/Full_Size_Render_3.jpg[/img][/url])
![]([url=https://postimg.org/image/mxq2mo52z/][img]https://s17.postimg.org/mxq2mo52z/Full_Size_Render.jpg[/img][/url])