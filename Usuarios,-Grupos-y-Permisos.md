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
