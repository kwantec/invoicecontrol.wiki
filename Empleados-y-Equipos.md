``# Modulo de Empleados y Equipos de Trabajo.

## Requerimientos.

### Introducción:
Este módulo se encargará de Administrar la mayoría de las entidades del sistema (Empleados, Equipos de Trabajo, Clientes, Ordenes de Compra y Tipo de Recurso) mediante las acciones típicas de un CRUD es decir Listar, Ver detalles, Guardar, Editar y Eliminar, por lo que es el módulo más extenso del sistema sin embargo también es el menos complejo.

### Consideraciones:
* La información se debe conservar de alguna manera aun ante eliminaciones.
* El campo de nombre y apellido del empleado debe siempre coincidir con el campo nombre y apellido de su usuario asignado.
* La disponibilidad de todas las acciones de los catálogos dependerán si el usuario en cuestión tiene el permiso para realizar esa acción.
* La fotos son deseables pero no indispensables.

## Permisos
* employee.create
* employee.update
* employee.view
* employee.list
* employee.delete
* client.create
* client.update
* client.view
* client.list
* client.delete
* team.create
* team.update
* team.view
* team.list
* team.delete
* resourceType.create
* resourceType.update
* resourceType.view
* resourceType.list
* resourceType.delete
* purchaseOrder.create
* purchaseOrder.update
* purchaseOrder.view
* purchaseOrder.list
* purchaseOrder.delete

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

## Mockups

### Empleado (Editar/Agregar)
![employeeform](https://cloud.githubusercontent.com/assets/11744752/20122425/2d154422-a5dd-11e6-81d3-bf0de2930063.png)

### Empleado (Listar)
![employeelist](https://cloud.githubusercontent.com/assets/11744752/20122424/2cfb387a-a5dd-11e6-9346-51d810c22d82.png)

### Tipo de Recurso (Editar/Agregar)
![assetresourcetypecreateform](https://cloud.githubusercontent.com/assets/11744752/20103320/13b08cb0-a58f-11e6-8a42-b6a2b79523cd.png)

### Tipo de Recurso (Listar)
![assetresourcetypelist](https://cloud.githubusercontent.com/assets/11744752/20103324/19d66fc4-a58f-11e6-81a0-ae1c45da633f.png)

### Equipo de Trabajo (Agregar/Editar)
![assetteamcreateform](https://cloud.githubusercontent.com/assets/11744752/20103326/1d98a5a0-a58f-11e6-9287-c21328021fea.png)

### Equipo de Trabajo (Listar)
![assetteamlist](https://cloud.githubusercontent.com/assets/11744752/20103330/2008d044-a58f-11e6-9485-0618a0a862e9.png)

### Cliente (Agregar)
[[images/crear-cliente.png]]

### Cliente (Ver detalle)
[[images/ver-cliente.png]]

### Cliente (Listar)
[[images/listar-clientes.png]]

### Orden de compra (Agregar)
[[images/crear-orden-compra.png]]

##Modelos

###Empleado
```javascript
var mongoose = require("mongoose");
var Schema = mongoose.Schema;

var employeeSchema = new Schema({
	name: String,
	lastName: String,
	address : {
		city: String,
		state:String,
		country:String,
		zipCode:String
	},
	personEmail:String,
	workEmail:String,
	rfc: String,
	imss: String,
	curp: String,
	picture: String
	user:{type:Schema.Types.ObjectId, ref:"User"},
	resourceType:{type:Schema.Types.ObjectId, ref:"ResourceType"}
},
{ timestamps: {createdAt: 'created_at', updatedAt: 'updated_at', deleteAt: 'delete_at' }
 });

mongoose.model("Employee", employeeSchema);
```

###Equipo de Trabajo
```javascript
var mongoose = require("mongoose");
var Schema = mongoose.Schema;

var workTeamSchema = new Schema({
    name: String,
    description: String,
    leader: {
    	name:String,
    	phone:String,
    	office:String,
    	cellphone:String,
    	email:String
    },
    architect : {
    	name:String,
    	phone:String,
    	office:String,
    	cellphone:String,
    	email:String
    },
    technologies: [String],
    employees: [{type: mongoose.Schema.Types.ObjectId, ref: 'Employee'}],
    employeeLeader: {type: mongoose.Schema.Types.ObjectId, ref: 'Employee'}

},
{ timestamps: {createdAt: 'created_at', updatedAt: 'updated_at', deleteAt: 'delete_at' } }
);

mongoose.model("WorkTeam", workTeamSchema);
```

###Cliente
```javascript
var mongoose = require("mongoose");
var Schema = mongoose.Schema;
var email_match = [/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/,
    "Invalid Email"];

var clientSchema = new Schema({
	name:String,
	contact:{
		name: String
		officePhone: String
		cellPhone: String,
		email: String
	},
	address : {
		city: String,
		state:String,
		country:String,
		zipCode:String,
		street: String,
		colony: String,
		lot: String,
		crosses: String
	},
	taxId: String,
	phone: String,
	email: {type: String, required: "Write your email", match: email_match},
	url:String,
	workTeams: [{type: mongoose.Schema.Types.ObjectId, ref: 'WorkTeam'}]
	purchaseOrders: [{type: mongoose.Schema.Types.ObjectId, ref: 'PurchaseOrder'}]
},
{ timestamps: {createdAt: 'created_at', updatedAt: 'updated_at', deleteAt: 'delete_at' }
 });

mongoose.model("Client", clientSchema);
```

###Orden de Compra
```javascript
var mongoose = require("mongoose");
var Schema = mongoose.Schema;

var purchaseOrderSchema = new Schema({
	purchaseNumber: String,
	name: String,
	description: String,
	assignedAmount: Number,
	remainingAmount: Number
},
{ timestamps: {createdAt: 'created_at', updatedAt: 'updated_at', deleteAt: 'delete_at' } }

);
mongoose.model("PurchaseOrder", purchaseOrderSchema);
```

###Tipo de Recurso
```javascript
var mongoose = require("mongoose");
var Schema = mongoose.Schema;

var resourceTypeSchema = new Schema({
	name:String,
	rates: [{
		level: Number,
		name: String,
		description: String,
		qualities: [String],
		rate:Number
	}]
},
{ timestamps: {createdAt: 'created_at', updatedAt: 'updated_at', deleteAt: 'delete_at' } }

);

mongoose.model("ResourceType", resourceTypeSchema);
```