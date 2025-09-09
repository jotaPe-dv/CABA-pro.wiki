# Tecnologías Utilizadas
* Backend: Spring Boot 3.x
* Persistencia: Spring Data JPA
* Base de Datos: H2 (desarrollo), MySQL (producción)
* Frontend: Thymeleaf
* Seguridad: Spring Security
* Build: Maven

# Configuración y Dependencias
Las dependencias principales están en [pom.xml](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html):

* ``spring-boot-starter-data-jpa``
* ``spring-boot-starter-thymeleaf``
* ``spring-boot-starter-web``
* ``spring-boot-starter-security``
* ``spring-boot-starter-validation``
* ``h2 (desarrollo)``
* ``spring-boot-devtools (desarrollo)``


La configuración de la base de datos y JPA está en [application.properties](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).

# Guía de Ejecución
Prerrequisitos:
* Java JDK 17 o superior
* Maven 4.x

### Pasos:

`git clone https://github.com/jotaPe-dv/CABA-pro.git`

`cd CABA-pro/Caba`

`mvn spring-boot:run`

La aplicación estará disponible en [http://localhost:8081](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).

# Componentes Principales
* [com.pagina.Caba.CabaApplication](vscode-file://vscode-app/c:/Users/lgrgo/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html): Clase principal de arranque.
* Controladores en com.pagina.Caba.controller y com.pagina.Caba.controller.admin.
* Servicios en com.pagina.Caba.service.
* Modelos/Entidades en com.pagina.Caba.model.
* Repositorios en com.pagina.Caba.repository.

# Persistencia y Base de Datos
* Entidades JPA anotadas con @Entity.
* Repositorios extienden JpaRepository.
* Configuración para H2 en desarrollo y MySQL en producción.
* Acceso a la consola H2 en /h2-console.
