Welcome to the RealTimeSignalRDotNetAngular wiki!

This project contains two projects.

1. ASP.NET Core Web API project - this contains simple web APIs for employees and notifications with basic crud operations.

Clone the repository and run initial migration on the Nuget package console to create database and then run update-database command to create database.

2. Angular CLI project - This is a simple angular 11 cli application which connects the api project using signal r and listens for broadcast messages broadcasted by the api. In the environment.ts file, please replace the port number with api local host port number

Open the CLI project in multiple browsers and Delete or add new employees from one browser and you can see the updates on the different browser without refreshing.

