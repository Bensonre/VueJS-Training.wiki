# Vue front End

## Start Here
In Visual studio or Vs code open your Root folder. 
Navigate to your vue/src folder and look at the App.vue file.

This file is the core of your Vue app.
This file is essentially like a HTMl file, all of the traditional HTML Elements and tags will work in here. You will also find the element router-view. This is a special element that route our components to this app file.  
### Important things to note:
* Notice how the entirety of the template is contained in a single element. This is a requirement for all Vue components.
* Notice also how the ID of the primary div is app. This is important, as it is how our vue application will know to use this as our root component, navigate to the main.js file.
* You will see this found there.

```javascript
   new Vue({

     el: '#app',

     router,

     render: h => h(App)

   })

```

Notice how the el contains the Id app. This gives vue control of everything happening within the element app.

## Routes
Navigate to the Vue/src/Routes folder and observe it contents. 
It should contain the file index.js.
The vue router found in this file controls which components to 'route' to the route-view element in App.vue.

There is a specified path '/' that routes the hello component to App.vue. 

Navigate to the hello component found in the components folder. 
Look at what it contains.

Navigate back to index.js and change hello's path to '/hello'

and run your application from the command line with 

```shell
npm run dev
```

open a browser and go to the local host specified by the the prompt. (most likely 8080)
notice how now the component doesn't show up and only the html found in the App.vue file shows up. 
navigate to http://localhost:8080/#/hello 
and the component will show up again. This a way to create pages within a Vue application. 

Routes can also have children that lead to other pages further down the list. We will not be using this for our project but if you are interested you can find an example here https://jsfiddle.net/yyx990803/L7hscd8h/

Change the path for hello back to '/'

## Start Editing Files
Change the template of your App.vue to look like the following

```html
<template>

  <div id="app">

    <header>

      <span>Check the how tasty it is!</span>

    </header>

    <main>

      <router-view></router-view>

    </main>

  </div>

</template>
```
And Add `background-image: linear-gradient(right,#C4FEF1, #4595DB);` to the header style. 


This will make it so we have a simple heading bar at top of each page. 

 
Navigate to Hello.Vue this is where we will be making the majority of our changes.
If you haven't already I highly recommend this video series.
https://www.vuemastery.com/courses/intro-to-vue-js/vue-instance/
Underneath each video is also a text tutorial if that's more your style.

Go ahead and Delete everything within the primary hello div.

Put in an image of a scrumptious food at top of the page. I recommend a gif of pie, but any image will due. 

Next create a div that will contain our food nav-bar. Inside that div create an h1 tag.

Inside that H1 Tag add {{Food}} like this ```<h1>{{Food}}</h1>```

Scroll down to your data function and add Food as a return 
like this 

```javascript
data(){
 name: 'hello',
 return{
    Food: `A Food you like`
 }
}
```

Save your file and check it out in the Browser. Notice how the the H1 contains the food you specified. 

This is great, but not quite what we need, we want to display multiple foods and it would be a hassle to code a h1 for each type of food we want so we are going to use a v-for loop to create a selection of foods.

Scroll back down to the Data () function 
in its return we want to have a selected food value and an array of foods. 

Set selected food to default to 0 like this 

```selectedFood:0```

Then replace the food variable with an array of foods like this
```
Food:[

{

type:...

ID: ...

des: ...

CalCount:...

taste: ...

},

{

....

}

]
```
With a few different entries. Ensure there is a comma between selectedFood and Food.

Back up at the h1 element add 
```html
<h1 v-for="(food) in Food"
         :key="food.Id">
         {{food.type}}
</h1>
```
The v-for creates a for loop that creates a h1 take for each of the the items in the Food array.
The key value is binded using v-bind:key or shorthanded :key to the Id attribute of vue. This allows for dynamic updates of the key we will see more of this later. Following that we see what will actually be printed to page {{food.type}} contains the attribute type food.

Save your file and navigate back to the local host. Now you should a list of h1's with each food type you added to the array. 

Go ahead and add this style if you want: 
```css
.food-nav {

    display: flex;
    align-items: center;
    justify-content: center;

  }

h1 {

  font-weight: normal;
  margin: 10px;
  text-decoration:underline;

}
```
to the style element at the bottom.


Now we want to be able to select a food. We can do this using the V-on: or its shorthand the @ directive. This will allows to handle onClick or on mouse over events.
```html
<h1 v-for="(food, index) in Food"
      
         :key="food.Id"

         class="foodtypes"

         @mouseover="updateFood(index)">
 
 {{food.type}}

</h1>
```
Add the following code after the data function and 
```javascript
methods: {
        updateProduct: function (index) {
        this.selectedFood = index
        console.log(this.Food[this.selectedFood].type)
      }
}
```
Save this file and go back to your browser. The selected food is printed in the console and changes whenever you hover a different food.

We are getting to an interesting application but selecting the food doesn't due anything for us at the moment So we need to add some details under the header. 
```html
<div>
        
   <h2>Food: {{currFood.type}}</h2>
        
   <div>
        
      <div>
        
          <span><em>Description:</em>{{currFood.des}}</span>
        
      </div>
        
      <div>
        
          <span><em>calories:</em>{{currFood.CalCount}}</span>
        
      </div>

      <div>
        
          <span><em>Taste: </em>{{currFood.taste}}</span>
        
      </div>
        
  </div>

</div>

```
Now we want to compute what the current food (currFood) is. Scroll down to the methods area. under it add the following:
```javascript
computed: {
     
      currFood() {
        return this.Food[this.selectedFood]
      }
 }
```
This is a computed value computed values are useful to connect or combine multiple pieces of data into a single property to use in our template. 

Save this and view your page again. Now we should see all the data displayed underneath the food nav-bar for what ever food we hover over.

This gives a simple silly application. However, now we want to ad some more interaction. Lets say, for Example, one of your foods doesn't have a Calcount listed. Then we will ask the user what the amount of Calories in the food is.  

To do this we want to add some sort of conditional. So we know that if a food has a listed amount of calories to just display the calories and if not to display a form instead. Vue has an awesome built in directive for this call V-if:, V-else-if: and v-else:  
``` html
<span v-if="calories"><em>calories:</em>{{calories}}</span>
<form v-else>
            <p>

              <em>Calories not found!</em>
              <label for="CurrFood.CalCount">Input Calories:</label>
              <input id="Calories" v-model.number="currFood.CalCount" placeholder="0">
            </p>
          </form>
```
V-model allows for two way data binding so we can actually update the Calories count. 
The issue with this two way binding the way we are using it, is it will auto update after we type in our first number. so we can only have calories from 0-9. We need to add the lazy directive.
```html
<span v-if="calories"><em>calories:</em>{{calories}}</span>

<form v-else>

            <p>

              <em>Calories not found!</em>

              <label for="Calories">Input Calories:</label>

              <input id="Calories" v-model.number.lazy="currFood.CalCount" placeholder="0">

            </p>

          </form>
```
The .lazy forces the Model to wait until a submission event occurs. 

### Adding another Component

This is looking good. Now we want to add reviews for each food. However, our hello component is getting a little long and we would rather not bloat it. 

To do this create a new .Vue file in the components Folder called Reviews.vue

Lets create a Standard form, an input for Name, and review description, a selection drop down for rating and a submit button.

add a v-model to each of them.  

now add the script tag and  the export default function.
make it look like the following.
```javascript
 <script>

   export default{

     name: 'review-form',

     data(){

       return{

         name: null,

         review:null,

         rating:null,

         errors: []

       }

     }

   },

 methods: {

         onSubmit(){

               let productReview = {

                 name: this.name,

                 review: this.review,

                 rating: this.rating

               }

              this.name=null

              this.review= null

              this.rating= null

         }

     }
  
 </script>
```
Now lets go back to the hello component

We want to put this review component on our page

So in the script we want to import our new component

` import Reviews from './Reviews.vue'`

and add 
```javascript
components: {
      "review-form":Reviews
}
```
Under our methods

Now if we go back up to our template add the review forms component

`<review-form></review-form>`

Before the closing Div

Now check out your page, you should have a new review form at the bottom of the page but all we are doing currently with the review when it is submitted is resetting it back to Null. We want to display this review on the page. 

So lets add another component to display The reviews called ReviewsList


Simply create an Unordered list with a V-for: Loop. If you want you can add a v-if and v-esle for weather or not to display the reviews based of if there are any yet. And in that list Access the name, review and rating. It should look something like this
 ```html
<template>
<div>
        <ul v-if="FoodReview.length">
            <li v-for="(review, index) in FoodReview" :key=index>
         <div>Name: {{review.name}}</div>
         <div>Review: {{review.review}}</div>
         <div>Rating: {{review.rating}}</div>
            </li>
        </ul>
        <div v-else>No Reviews Yet!</div>
</div>
</template>
```
Now we have to get the reviews passed in as a prop from the parent prop. 
in the script tag we need to add a props object. that contains all the props that will be passed in. With something like this. 
```javascript
<script>
  export default{
    name: 'review-list',
    props:{
        FoodReview: {
          type: Array
        }
    }
  }
</script>
```
We can also if we desire add other tags other than Array to specify more things about FoodReview like making it required with required: true or many other options. 

No we are expecting to receive a prop from the parent but we haven't set up this child to receive anything from the parent yet. 

Go back hello.vue and add the new component as we did before with the review-form. Except this time include
:FoodReview in the tag like so:
```html
<review-list :FoodReviews="currFood.reviews"></review-list>
```
With this we are binding the prop FoodReviews to the reviews in the current food.

Now on each of the Foods in the return section add reviews: [] like so 
```
Food: [

        {

          ....

          reviews: []

        },

        .
        .
        .

     ]
```
Now each food will have a review section that can be passed as a prop.

We need to ensure that the Hello component receives the reviews when submitted. Go back the Reviews.vue file. We need the information to move back up to its parent. We can do this with the $emit directive this will "Emit" the information back up to the parent of the component calling it. 
```javascript
onSubmit(){

            if (this.name && this.review && this.rating){

              let productReview = {

                name: this.name,

                review: this.review,

                rating: this.rating

              }

                _this.$emit('review-submitted', productReview)_

                this.name=null

                this.review= null

                this.rating= null

                ...

}
```
Now that this will be emitting the product review we need to make sure it is received by its parent. 

On the review-form add @ or v-on: review-submitted="updateReview" to the Tag like so 
```html
<review-form @review-submitted="updateReview"></review-form>
```
This will call the function updateReview when we submit the review from the review-form component. Now lets create the updateReview function in methods.
```javascript
 updateReview: function (productReview) {

             this.Food[this.selectedFood].reviews.push(productReview)

       }
```
Now the page should be able to update with each new review. Go ahead and run the application an check to see that this is true.

Now as a challenge make it so the User can delete a review. Refactor where you deem necessary. Also Add something to prevent bad submissions from the Reviews forms. Once this is complete move on to step 3.   