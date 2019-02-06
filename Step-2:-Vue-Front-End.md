# Vue front End

## Start Here
In Visual studio o Vs code open your Root folder. 
Navigate to your vue/src folder and look at the App.vue file.

This file is the core of your vue app.
This file is essentially like a HTMl file all of the traditional HTML commands will work in here except you will also find the element router-view. This is a special element that route our components to this app file.  
### Important things to note:
* Notice how the entirety of the template is contained in a single element. This is a requirement for all vue components.
* Notice also how the ID of the div is app. This is important, as it is how our vue application will know to use this as our root component, navigate to the main.js file.
* You will see this found there.


new Vue({

  el: '#app',

  router,

  render: h => h(App)

})


notice how the el contains the Id #app. This gives vue control of everything happening within the element App.

## Routes
Navigate to the Vue/src/Routes folder and observe it contents. 
It should contain the file index.js.
The vue router found in this file controls which components to 'route' to the route-view element in App.vue.

there is a specified path '/' that routes the hello component to App.vue. 

Navigate to the hello component found in the components folder. 
Look at what it contains.

Navigate back to index.js and change hello's path to '/hello'

and run your application from the command line with 
npm run dev
 open a browser and go to the local host specified by the the prompt. (most likely 8080)
notice how now the compnenet doesnt show up and only the html found in the App.vue file shows up. 
navigate to http://localhost:8080/#/hello 
and the component will show up again. This a way to create pages within a vue application. 

Routes can also have children that lead to other paged futher down the list. We will not be using this for our project but if you are interested you can find an example here https://jsfiddle.net/yyx990803/L7hscd8h/

Change the path for hello back to '/'

## Start Editing Files
Change the template of your App.vue to look like the following

`<template>`

  `<div id="app">`

    `<header>`

      `<span>Check the how tasty it is!</span>`

    `</header>`

    `<main>`

      `<router-view></router-view>`

    `</main>`

  `</div>`

`</template>`

And Add `background-image: linear-gradient(right,#C4FEF1, #4595DB);` to the header style. 


This will make it so we have a simple heading bar at top of each page. 

 
Navigate to Hello.Vue this is where we will be making the majority of our changes.
If you haven't already I again highly recommend this video series.
https://www.vuemastery.com/courses/intro-to-vue-js/vue-instance/