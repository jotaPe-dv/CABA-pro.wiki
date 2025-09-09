# Estructura de Paquetes y Nombres
* Los paquetes siguen la convención com.pagina.Caba.[modulo].
* Los nombres de clases usan PascalCase.
* Los nombres de paquetes y archivos son en minúsculas y sin acentos.
* Los controladores web se ubican en el paquete controller o subpaquetes como controller.admin.

# Convenciones de Clases y Métodos
### Clases:
* Una clase por archivo.
* El nombre de la clase coincide con el nombre del archivo.
* Uso de anotaciones de Spring (@Service, @Controller, @RestController, @Repository).

### Métodos:
* Nombres en camelCase ([findById](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [deleteById](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).
* Métodos CRUD explícitos: [save](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [findAll](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [findById](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [update](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [deleteById](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).
* Métodos adicionales descriptivos ([findByDateRange](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [findByTorneoId](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).

# Anotaciones
* Uso de @Autowired para inyección de dependencias.
* Controladores REST usan @RestController y rutas con @RequestMapping.
* Métodos HTTP explícitos: @GetMapping, @PostMapping, @PutMapping, @DeleteMapping.
* Uso de @Transactional en servicios.

# Frontend (Thymeleaf + HTML + JS)
* Archivos HTML bien estructurados, con uso de Bootstrap para estilos.
* Uso de atributos th:* de Thymeleaf para enlazar datos.
* JavaScript separado en <script> al final del archivo, con funciones descriptivas y validaciones básicas.

# Buenas Prácticas
* Separación de responsabilidades: controladores, servicios, repositorios y modelos.
* Uso de DTOs implícito en los controladores REST (aunque no se ven DTOs explícitos).
* Validaciones mínimas en frontend y backend.
* Uso de enums para estados ([EstadoLiquidacion](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [EstadoAsignacion](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).

# Configuración y Dependencias
* Uso de Maven para gestión de dependencias.
* Configuración de base de datos y JPA en [application.properties](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).
* Uso de H2 en memoria para desarrollo y pruebas.