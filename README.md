ASP.NET Core Simple Project (Lab 01)

This is a simple educational project in ASP.NET Core MVC that demonstrates the basic concepts of the framework.

Description of the lab01 branch

In this branch, the initial project setup was implemented and the following functionality was added:

Logging Middleware: A simple middleware was added that outputs the method and path of each incoming HTTP request to the console.

Time Service: An ITimeService was created and registered in the DI container, which is responsible for getting the current time. This demonstrates how the Dependency Injection mechanism works.

HomeController Update: The main controller now receives the ITimeService via the constructor and passes the current time to the view.

View Update: The main page (Index.cshtml) displays a welcome message, the current time (obtained from the service), and a link to another page.

How to run the project

To run this project locally, follow these steps.

1. Check for .NET SDK

Make sure you have the .NET SDK (version 6.0 or newer) installed. You can check this by running the following command in your terminal:

dotnet --version

2. Clone the repository (if needed)

git clone <your-repository-URL>
cd <project-folder-name>


3. Run the application

Navigate to the project's root folder (where the .csproj file is located) and execute the command:

dotnet run
