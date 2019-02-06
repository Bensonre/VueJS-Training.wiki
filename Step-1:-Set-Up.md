Create a New DOT NET Core Project.

Make sure you have NPM installed,
install the Vue CLI with npm install -g vue-cli@2.9.6

If you haven't already installed Visual Studio, go to the Visual Studio downloads page to install it for free.

If you need to install the workload but already have Visual Studio, click the Open Visual Studio Installer link in the left pane of the New Project dialog box (select File > New > Project). The Visual Studio Installer launches. Choose the Node.js development workload, then choose Modify.

If you don't have it installed, install the LTS version from the Node.js website. In general, Visual Studio automatically detects the installed Node.js runtime. If it does not detect an installed runtime, you can configure your project to reference the installed runtime in the properties page. (After you create a project, right-click the project node and choose Properties).

Create a folder inside your prject called Vue.

Inside of Vue folder, initialize the new Vue application:

vue init pwa calorie-checker 

click enter a few times until prompted with the following and input as follows
? Install vue-router? Yes
? Use ESLint to lint your code? No
? Setup unit tests with Karma + Mocha? No
? Setup e2e tests with Nightwatch? No