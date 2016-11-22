# Módulo de Logs y Timesheets.

## Requerimientos.

## Introducción.

Este módulo se encargara de administrar los logs de los empleados en el sistema, los cuales son el registro de actividades que realizan en un día, es por eso que cada registro que se tenga en el sistema, hace referencia a un día de trabajo del empleado. Además se llevará a cabo un módulo de timesheets el cual registrará una serie de datos de un equipo de desarrollo en particular en un periodo de tiempo establecido, entre los cuales está: días laborales por periodo, equipo de trabajo, miembros del equipo de trabajo y la lista de logs registrados en el sistema organizados por día dentro del periodo de trabajo.

## Consideraciones.

Logs
* Los logs una vez registrados en el sistema no se podrán modificar por el empleado, únicamente tendrán una lista donde podrán ver las entradas que registraron.
* El sistema les debe permitir realizar una entrada de los días aunque este ya haya concluido.
* El sistema le debe mandar un mensaje de confirmación al usuario cuando este quiera guardar la actividad que realizo en un día, y este mensaje debe incluir el texto que el empleado registro.

Timesheets

* Para crear un timesheet es necesaria la siguiente información: Fecha de inicio y fecha final del periodo, equipo de trabajo, y el nombre que tendrá el timesheet.
* La información de un timesheet es única e independiente de los dejas módulos, por lo tanto una vez creado el timesheet la información no se modifica a menos que un usuario con permiso de hacerlo requiera cambiar algún dato proveniente del timesheet, y este cambio únicamente se ve reflejado en ese timesheet.
* La información del timesheet puede ser modificada por un admin con permiso para hacerlo, la información modificable es: entrada de los logs de los empleados, eliminar o agregar un empleado al timesheet aunque no pertenezca al equipo que esta seleccionado, los días de trabajo , etc.

## Modelos

```javascript
var LoggySchema = new Schema({
  activity: {
    type: String,
    default: '',
    required: 'Please fill activity input',
    trim: true
  },
  created: {
    type: Date,
    default: getNow
  },
  employee: {
    type: Schema.ObjectId,
    ref: 'Employee'
  },
  workTeam: {
    type: Schema.ObjectId,
    ref: 'WorkTeam'
  },
  created_at: {
    type: Date,
    default: getNow
  }
});
```

```javascript
var TimesheetSchema = new Schema({
  team: {
    type: Schema.ObjectId,
    ref: 'Team'
  },
  startDate: {
    type: Date,
    default: getNow
  },
  finishDate: {
    type: Date,
    default: getNow
  },
  logs: [{
    type: Schema.ObjectId,
    ref: 'Loggy'
  }],
  employees: [{
      employee: {
          type: Schema.ObjectId,
          ref: 'Employee'
      },
      billing: {
          level: {
              type: String,
              default: '',
              trim: true
          },
          monthly: {
              type: String,
              default: '',
              trim: true
          },
          daysWorked: {
              type: Number,
              default: 0
          },
          vacationSickDays: {
              type: Number,
              default: 0
          },
          currentPeriodCharges: {
              type: Number,
              default: 0.00
          },
          discount: {
              type: Number,
              default: 0.00
          },
          totalPeriodCharges: {
              type: Number,
              default: 0.00
          }
      }
  }],
  created_at: {
    type: Date,
    default: getNow
  }
});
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

## Mockups

### Logs
![](https://s17.postimg.org/ir587c5hb/FullSizeRender_2.jpg)

### Timesheet
![](https://s17.postimg.org/ljyfrd5tr/FullSizeRender_3.jpg)
![](https://s17.postimg.org/ocrnbe667/FullSizeRender.jpg)