# Planning 10-02-2024

Definición de tareas/issues a realizar:

* Definir tareas tanto en front como en back.
* Creación de la BD en SQLite.
* Lógica general de la app.


# CEREMONIAS

# Daily 11/02
- Día de diseño en XML de las dos activities, el lógin y el register.

# Daily 13/02 
- Conectamos la app con la BD.
- Creación de DbHelper y el UsuarioDAO para poder administrar a los usuarios registrados.

# Daily 16/02 
- Implementación de la lógica en el DbHelper y UsuarioDAO.
- Implementación de la lógica en el LoginActivity, donde compara con el UsuarioDAO si ese usuario existe, y en caso de existir, si coincide la contraseña.
- Implementación de la lógica en el MainActivity (activity donde está el register), donde compara con el UsuarioDAO si ese nombre de usuario está registrado, y también exige una contraseña con ciertos caracteres.




