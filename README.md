Spring Boot MVC Application. Task 1

This project is a Spring Boot web application developed as part of the first assignment at Vistula University.
The goal of this task was to create a simple but complete example of a Spring MVC application that shows how controllers, views, and static resources work together in a real project.

The application is built around a basic controller that handles incoming HTTP requests and prepares data for the view layer.
The view is rendered using the Thymeleaf template engine, which allows dynamic values to be inserted directly into the HTML page.
This makes it possible to display different content depending on the parameters provided by the user.

One of the main features of the project is a greeting page that accepts a query parameter called name.
When this parameter is included in the request, the application displays a personalized greeting message.
If the parameter is missing, a default value is used instead, so the page still works correctly without any input from the user.

Apart from dynamic text, the page also contains an image that is loaded from the static resources directory.
This part of the project demonstrates how Spring Boot serves static files such as images, styles, or scripts without any additional configuration.
All static content is handled according to the standard conventions of the framework.

The project follows the typical structure of a Spring Boot application.
All Java source files, including the main application class and the MVC controller, are located in the src/main/java directory.
HTML templates used by Thymeleaf are stored in src/main/resources/templates, while images and other static files are placed in src/main/resources/static/images.
For dependency management and project configuration, Maven is used.

To run the application, the project can be opened in IntelliJ IDEA and started by running the main application class.
Another option is to launch the project from the command line using the mvn spring-boot:run command.
After the application starts successfully, it becomes available locally on port 8080.

The functionality of the application can be tested by sending requests from a web browser.
For example, accessing http://localhost:8080/greeting?name=Vistula displays a greeting page with personalized content.
Opening the same page without the name parameter shows the default greeting message.
The image used on the page can also be accessed directly via http://localhost:8080/images/vistula.jpg, which confirms that static resources are served correctly.

## Screenshots

### Greeting with name
![Greeting with name](screenshots/result_name_is_Vistula.png)

### Greeting without name (default)
![Greeting without name](screenshots/result_without_name.png)



The repository includes a .gitignore file that prevents committing generated files, build artifacts, and IDE-specific configuration files.
This helps keep the repository clean and focused only on the source code and configuration that are relevant to the project.

This application represents Task 1 of the assignment and is implemented as a standalone project.
It does not depend on other tasks and can be run independently.

Author:
Maksym Odazhiu
Computer Engineering, Vistula University