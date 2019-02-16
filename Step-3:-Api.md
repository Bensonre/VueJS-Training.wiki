Now that you have a weird but decent application. We will add the Api to connect this to Dotnet Core. If you are already familiar with using Dotnet core as a web api. Just use it to create an Api and data base that that can delete reviews, create reviews and your training will be done. Otherwise follow the directions below.

First things first we need something to send our Http requests to our our the Api we are going to create. For this we will use axios.

 npm install axios --save

Now create a new APi.js file in the src folder and paste the following

``import Vue from 'vue'`

`import axios from 'axios'``

`const client = axios.create({`
 
 `baseURL: 'example url', //This `

  `json: true`

`})`

`export default {`

  `async execute(method, resource, data) {`

    `return client({`

      `method,`

      `url: resource,`

      `data,`

      `headers:{`

        `"Access-Control-Allow-Origin": "*" // so cors doesnt get made at us`

      `}`

    `}).then(req => {`

      `return req.data`

    `})`

  `},`

  `getAll(min, max) {`

    `const review=this.execute('get', '/');`

    `console.log(review)`

    `return review;`

  `},`

  `create(FoodId, id, review) {`

    `const data=({`

        `ID: id,`

        `foodId: FoodId,`

        `Text: review.text,`

        `Rating: review.rating,`

        `Name: review.name`

    `});`

    `console.log(data)`

    `return this.execute('post', '/', data);`

  `},`

  `update(id, data) {`

    `return this.execute('put', `/${id}`, data)`

  `},`

  `delete(id) {`

    `return this.execute('delete', `/${id}`)`

  `}`

`}`

Now We need to add the logic for calling these functions in our compontents

go back to hello.vue

After Data add an async created function

`data: {...}, async created() { this.getAll() },`
 
then in the methods add

 `getAll: async function (){`
         `const reviews = await api.getAll();`
         
        `let i=0`
        
        `for (i=0; i<this.Food.length; i++){`
        
              `const FoodID= this.Food[i].ID;`
           
              `this.Food[i].reviews= reviews.filter( review => review.foodId == this.Food[i].ID); `
         
         `};`
       
 `}`