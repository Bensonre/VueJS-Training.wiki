# Intro
Now that you have a decent application. We will add the Api to connect this to Dotnet Core. If you are already familiar with using Dotnet core as a web api. Just use it to create an Api and data base that that can delete reviews, create reviews and your training will be done. Otherwise follow the directions below, there will be less explanation instruction here as This is primarily a Vue tutorial. *** Warning, The delete function you wrote before will not be exactly like the one in this tutorial so you will most likely have to adapt the delete areas.

# Client Side
First things first we need something to send our Http requests to our our the Api we are going to create. For this we will use axios.

 npm install axios --save

Now create a new APi.js file in the src folder and paste the following
```javascript
import Vue from 'vue'

import axios from 'axios'

const client = axios.create({
 
 baseURL: 'example url', //change this 

  json: true

})

export default {

  async execute(method, resource, data) {

    return client({

      method,

      url: resource,

      data,

      headers:{

        "Access-Control-Allow-Origin": "*" // so cors doesnt get made at us

      }

    }).then(req => {

      return req.data

    })

  },

  getAll(min, max) {

    const review=this.execute('get', '/');

    console.log(review)

    return review;

  },

  create(FoodId, id, review) {

    const data=({

        ID: id,

        foodId: FoodId,

        Text: review.text,

        Rating: review.rating,

        Name: review.name

    });
    return this.execute('post', '/', data);

  },

  update(id, data) {

    return this.execute('put', `/${id}`, data)

  },

  delete(id) {

    return this.execute('delete', `/${id}`)

  }

}
```

Now We need to add the logic for calling these functions in our components.

Go back to hello.vue.

After Data add an async created function

`data: {...}, async created() { this.getAll() },`
 
Then in the methods add
```javascript
 getAll: async function (){
         
        const reviews = await api.getAll();
         
        let i=0
        
        for (i=0; i<this.Food.length; i++){
           
              this.Food[i].reviews= reviews.filter( review => review.foodId == this.Food[i].ID); 
         
         };
       
 }
```
Now that that is done  edit your delete function and Update Review functions to look like this
```javascript
updateReview: async function (productReview) {
             
             this.Food[this.selectedFood].reviews.push(productReview)

             let ID= parseInt(this.currFood.ID.toString() + this.currFood.reviews.length.toString())

             await api.create(this.currFood.ID, ID, productReview)
       },

      async deleteThis(index){

            let ID= parseInt(this.currFood.ID.toString() + (index+1).toString())

            this.currFood.reviews.splice(index,1);

            await api.delete(ID);

       },
```
That should do it for our client side Api now we need to make the server side. 

# Server Side
Go to your dotnet folder and open up visual studio

IF you haven't already Create a new project, select ASP.Net Core Web Application and then select Api.

Change your start up file to look like this
```csharp
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.EntityFrameworkCore;

using WebApplication3.Data;

using Microsoft.Extensions.Configuration;

namespace WebApplication3

{

    public class Startup

    {

        public IConfiguration Configuration { get; }

        public Startup(IConfiguration configuration)

        {

            Configuration = configuration;

        }

        // This method gets called by the runtime. Use this method to add services to the container.

        // For more information on how to configure your application, visit https://go.microsoft.com/fwlink/?LinkID=398940

        public void ConfigureServices(IServiceCollection services)

        {

            services.AddDbContext<ReviewsContext>(options => options.UseInMemoryDatabase("MyDatabase"));

            services.AddCors(options =>

            {
                options.AddPolicy("VueCorsPolicy", builder =>

                {

                    builder

                      .AllowAnyHeader()

                      .AllowAnyMethod()

                      .AllowCredentials()

                      .AllowAnyOrigin();

                });

            });


            services.AddMvc();

        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)

        {
            app.UseCors("VueCorsPolicy");

            if (env.IsDevelopment())

            {

                app.UseDeveloperExceptionPage();

            }


            app.UseMvc();

            app.Run(async (context) =>

            {

                await context.Response.WriteAsync("NO MVC");

            });

        }

    }

}
```

Create a data folder and inside it in the data folder create a class review.cs that looks like this.

We need to access which food its for and what its review is that is why we have ID and Food ID.

```csharp
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

namespace WebApplication3.Data

{
    public class Reviews
    {
        public int Id { get; set; }

        public int FoodId { get; set; }

        public string Name { get; set; }

        public string Text { get; set; }

        public int Rating { get; set; }
    }
}
```
Create another class for the context of the class called ReviewsContext.

it should look like this 


```csharp
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.EntityFrameworkCore;

namespace WebApplication3.Data

{

    public class ReviewsContext : DbContext

    {

        public ReviewsContext(DbContextOptions<ReviewsContext> options) : base(options)

        {


        }



        public DbSet<Reviews> Reviews {get; set;}

    }

}
```

Right click onto the controls folder and go to add then click on controller

Select API controller with actions, using Entity Framework and click add then for model class select reviews and it should auto-name itself to ReviewsController. 


Ensure that in the namespace above the class you include these to items
```csharp
[Route("api/[controller]")]
    
[EnableCors("VueCorsPolicy")]
```
Other than that the default api should work well enough.

Save your files and check your work by running both your api with visual studio and you client app using the command npm run build form the form within your Vue folder and it should work. For more detail on why this works all this works feel free to check out the youtube video microsoft put out on Web Apis in dot net https://youtube/aIkpVzqLuhA

Now as a final challenge add the ability to update a review both in the client and in the server with everything you have learned.