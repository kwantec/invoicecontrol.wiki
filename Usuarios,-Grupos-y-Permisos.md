## Módulo de Usuarios, Grupos y Permisos ( Equipo: Lucaritos )

REQUERIMIENTOS:
- Deberán poderse Listar, crear, consultar, editar, suspender y eliminar Usuarios
- Deberá poder reestablecerse la contraseña de un usuario
- Deberá poder asignársele o cambierle un "Grupo" al usuario
- Deberán poderse Listar, crear, consultar, editar, suspender y eliminar Grupos
- Se deberá poder listar, agregar o quitar usuarios de un grupo
- Se deberá tener un catálogo de permisos de la aplicación. 

LIMITACIONES:
- Usuario solamente podrá pertenecer a 1 grupo
- Permisos solo se asignan al grupo y de ahi las heredan los usuarios. No pueden asignarse los permisos directamente a un usuario
- No pueden hacerse excepciones de permiso por usuario
- Un usuario puede quedarse sin grupo, pero en ese caso no se le permite el login, Mostrarle un mensaje adecuado pidiéndole que contacte al administrador y proporcionar el email del administrador (que viene de la tabla de configuracion del sistema)
- No se requiere hacer pantallas CRUD para el catálogo de permisos, pero si lo sacan sería excelente. Incluso podemos manjear puntos extra si lo sacan (siempre que sea después en prioridad de todo lo demás)

## Mockups (deseados)
### Grupos
#### Crear un nuevo grupo
![Main Group](https://s12.postimg.org/i6o2vr3y5/group_Main.png "Página principal")
##### Crear usuario
- Página para tras hacer clic en el botón agregar (el que tiene el ícono + )
![Main Group](https://s11.postimg.org/7noooq4b7/create_User_From_Group.png "Modal para crear un usuario")
##### Seleccionar usuario
- Página para tras hacer clic en el botón agregar (el que tiene el ícono + )
![Main Group](https://s3.postimg.org/tdifig4ur/select_User_From_Group.png "Modal para seleccionar a un usuario")

## Modelos (por ahora)
### Module
```javascript
  Module: {
    _id: Number,
    name: String,
    description: String,
    permissions: [permissionId: ObjectId]
  }
```
### Permission
```javascript
  Module: {
    _id: Number,
    permissionId: String, // Este vamos a usar (module.action) @ejemplo('employee.create')
    label: String, // de 30 caracteres máximo
    description: String // de 150 caracteres máximo
  }
```
### Group
```javascript
  Module: {
    _id: Number,
    name: String,
    description: String,
    permmisions: [
      {moduleId: ObjectId, permissionId: Objectid}
    ]
  }
```
### Employee
```javascript
  Employee: {
    name: String,
    lastname: String,
    // Otros atributos aún por definir...
    userId: ObjectId
  }
```

Permisos (borrador)
- user.create
- user.delete
- user.edit
- user.update
- group.create
- group.delete
- group.edit
- permision.assign

 # Definicion de rutas (borrador).
get /permission
```{
  "module": {
    "id",
    "label": string,
    "permission": [id:,label:string]
  }
```}
get /usergroups

```{
  "Id",
  name:string
  description: string
```}

get /usergroups/:usergroupId
```{
  name:string,
  description: string,
  users:[{username,name,lastname}],
  yel resto de usergroup usando populate.
```}

delete /usergroups/:usergroupId
```200 message: ok
post /usergroups
```{
  name:string,
  description: string,
  y los permisos.
```}
put /usergroups/:usergroupId
```{
  name:string,
  description: string,
  users:[{id,username,name,lastname}],
  y los permisos.
```}

post /usergroup/addnewuser
 nota: validar la existencia del id del usuario para crearlo de ser necesario.

