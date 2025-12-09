### Ventajas y desventajas de usar JSON Server
JSON Server es útil para simular un backend rápido sin configuraciones complicadas.  
La desventaja es que no es seguro ni soporta lógica compleja, solo datos planos.  
Lo usaría para pruebas o prototipos, pero no en producción o proyectos grandes.

### ¿Para qué usamos el hook useNavigate?
useNavigate sirve para movernos entre rutas desde el código sin usar enlaces.  
Debe ser un hook porque necesita acceder al contexto interno del Router.  
Una función normal no podría leer ese contexto ni actualizar la navegación correctamente.

### ¿Qué otras opciones podrían mejorar el proyecto?
Podemos crear servicios separados para manejar la API y evitar repetir código.  
También usar custom hooks para encapsular lógica como formularios o peticiones.  
Además, agregar validaciones, loaders y manejo global de errores mejora la experiencia.
