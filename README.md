# MeetUp App

## Description
The MeetUp App is my version of a kind of "dating app" where I could practice Angular and have a project as proof of experience in the framework alongside ASPNET Core.

## Technologies Used
- C#
- Angular (22.2.6)
- ASP.NET Core (11.0.100)
- Microsoft SQL Server 2025 LocalDB
- Postman
- Node.js (26.13.0)
- Tailwind
- daisyUI
- mkcert (simple tool for making locally-trusted development certificates.)
- Chocolatey (for installing mkcert)
- heroicons (free app icons)

## Useful Sites
- For practicing writing css => https://flexboxfroggy.com/
- Free icons for the app => https://heroicons.com/
- CSS plugin site => https://daisyui.com/
- JSON web token debugger for testing => https://www.jwt.io/
- Explanation of Middleware used for error handling => https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-10.0
- Angular browser extension DevTools => https://angular.dev/tools/devtools
-


<!-- ## Installation
1. Clone the repository: `git clone https://github.com/kdiaz1744/.git`
2. Navigate to the project folder: `cd `
3. Open the project in Visual Studio or your preferred IDE.
4. Build and run the project. -->

## API Endpoints
- **POST /api/account/register:** Register user.
- **GET /api/account/login:** Confirm login of user.
- **GET /api/members/{id}:** Lookup individual user using Id.
- **GET /api/members:** Get list of all members.

All responses are in JSON format.