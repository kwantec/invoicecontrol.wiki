# Módulo de Invoices
## Requerimientos
### Introducción
Este modulo administrará las facturas(Invoices) de los integrantes de los equipos de trabajos registrados en el sistema.
### Consideraciones
* La información de las facturas debe de coincidir con la información en los timesheets.
* La información que se comparte con los timesheets puede ser modificada desde este módulo. 
* La información podrá ser exportada en formato PDF

### Permisos
* invoice.create
* invoice.update
* invoice.view
* invoice.list
* invoice.delete
* invoice.export

## Mockups
![Invoce List](http://imageshack.com/a/img921/8726/3rm1o3.png)
Los invoices son listados con algunos de sus datos más relevantes. Se puede seleccionar un invoice para exportarlo directamente a PDF o también se puede generar un nuevo invoice.

![Select timeSheet to invoice](http://imageshack.com/a/img921/9495/JwQ4UN.png)
Al oprimir el botón para crear un nuevo invoice, aparecerá un modal con los timesheets registrados en el sistema. Se selecciona uno para hacer su respectivo invoice.

![Invoice Form](http://imageshack.com/a/img923/5738/BxvLgR.png)
Formulario para crear o editar los datos del invoice.

![Invoice view](http://imageshack.com/a/img924/8296/fyBhE3.png)
El view del invoice. Desde esta página también se puede exportar el invoice en formato PDF

## Modelo
# Staff Billing
Modelo de la tabla Staff Billing dentro del módulo de Invoice
```javascript
var mongoose = require('mongoose'),
  Schema = mongoose.Schema;

var StaffBillingSchema = new Schema({
  team:{
  	type: Schema.ObjectId,
    ref: 'Team'
  },
  periodStart:{
  	type: date,
  	default: Date.now
  },
  periodEnd:{
  	type: date,
  	default: Date.now
  }
  totalDaysPeriod:{
  	type: number,
  	default: '',
    trim: true
  }
  totalDaysMonth:{
  	type: number,
  	default: '',
    trim: true
  },
  staffBilling:{[
  	firstName:string,
  	lastName:string,
  	rate:number,
  	daysWorked:number,
  	vacationDays:number,
  	cargesWithoutDicount:number,
  	dicount:number,
  	cargeswithDiscount:number
  ]},
  totalChargesNoDiscount:{
  	type: number,
  	default: ''
  },
  totalDicount:{
  	type: number,
  	default: ''
  }
  totalCargesDiscount:{
  	type: number,
  	default: ''
  },
  paymentDue:{
  	type: date,
  	default: Date.now
  },
  dueOn:{
  	type: date,
  	default: Date.now
  }
});

mongoose.model('StaffBilling', StaffBillingSchema);
```