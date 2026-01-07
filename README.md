Welcome to the Spring Boot Web Application
This project demonstrates the fundamentals of building a web application using Spring Boot, showcasing different approaches for handling web requests and responses.

Application Overview
The application implements basic web functionality through Spring Boot controllers, illustrating key concepts like MVC architecture, REST endpoints, and HTML templating.

Core Features
1. First REST Controller
A simple REST endpoint that returns plain text directly to the browser.

Controller Code:

@RestController: A specialized Spring annotation that indicates methods return data directly as HTTP responses

@GetMapping(value = "/"): Maps HTTP GET requests to the root URL to the hello() method

Result: When accessing the application root, the browser displays the simple text response.

2. MVC Implementation
Transitioned from REST to traditional MVC pattern for HTML-based responses.

Key Changes:

Switched from @RestController to @Controller

Added @RequestParam to extract URL parameters

Used model.addAttribute() to pass data to HTML templates

Returned view names (like "greeting") to render HTML templates

How It Works:

The controller looks for a name parameter in the URL

Adds this parameter to the model for the view

Spring Boot automatically finds and renders the corresponding HTML template

3. Static Resources and HTML Templates
Configured static file serving and HTML template rendering.

Project Structure:

Added images to resources/static/images/ directory (including Vistula.png)

Created HTML templates in the templates/ directory

Used @ResponseBody annotation to return direct content when needed

Result: The application now serves static files and dynamically generates HTML pages using Thymeleaf templates.

Technical Implementation
The project demonstrates practical Spring Boot concepts:

Annotation-based configuration with @RestController, @Controller, @GetMapping

Model-View-Controller pattern implementation

Parameter handling with @RequestParam

Template rendering with Thymeleaf

Static resource serving from the static/ directory

This serves as a foundation for building more complex Spring Boot web applications with proper separation of concerns and scalable architecture.

Code :
![](Screenshots/step1.png)
![](Screenshots/step2.png) 
![](Screenshots/step3.png) 
Results :
![](Screenshots/website.png)
![](Screenshots/step4.png) 