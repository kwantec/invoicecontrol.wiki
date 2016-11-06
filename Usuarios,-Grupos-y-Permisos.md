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
![Main Group](https://lh4.googleusercontent.com/J8HM2o0gnUag6jDEeT--Um3YCRZgkl2ZyWzLca2sFMFaPsRBADeD9KAXLZjJe-VjaIgjr1F2QUOaYpA=w1366-h638 "Página principal")
##### Crear usuario
- Página para tras hacer clic en el botón agregar (el que tiene el ícono + )
![Main Group](https://lh4.googleusercontent.com/aGg38oZOJaamHo3lb3vV-YWvEnXmoL0SJP0hAiDGkFDRNa0lXvn3v72FaeVeCMxKMLq2Pn-r52EoE28=w1366-h638 "Modal para crear un usuario")
##### Seleccionar usuario
- Página para tras hacer clic en el botón agregar (el que tiene el ícono + )
![Main Group](https://lh6.googleusercontent.com/6C38ZTQTvTbEYP2_KNput1241JfH8a-4bUw2epBZodBpDuZeXNq5ea02jWEywI5VOZ_o75kaNEot8Ts=w1366-h638 "Modal para seleccionar a un usuario")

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