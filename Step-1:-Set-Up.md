Create a New DOT NET Core Project.

Make sure you have NPM installed,
install the Vue CLI with npm install -g vue-cli@2.9.6

If you haven't already installed Visual Studio, go to the Visual Studio downloads page to install it for free.



Create a root folder for your project inside your project folder create two more folders called Vue, and dotnet

Inside of Vue folder, initialize the new Vue application from the command line:

vue init pwa calorie-checker 

click enter a few times until prompted with the following and input as follows
? Install vue-router? Yes
? Use ESLint to lint your code? No
? Setup unit tests with Karma + Mocha? No
? Setup e2e tests with Nightwatch? No


You can now proceed with the instructions you get from the CLI:

cd food-tracker
npm install
npm run dev
Your default browser should now open up at http://localhost:8080/#/ and display the homepage of starter Vue.js PWA template.

navigate back to your root folder then to your dotnet folder
run the command:
dotnet new webapi

add your database Conection with
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 2.1.1


Move on to part two.


