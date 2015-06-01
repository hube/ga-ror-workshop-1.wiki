The `rails generate scaffold` command allows you to generate a model, controller and view all at once. Let's start by scaffolding a Post.

1. Navigate into the your Rails app folder with `cd blog`
2. Our Post model will have a title, a body, an author and a date published. We can generate the Post model with 
  * `rails generate scaffold post title:string body:text author:string published_date:datetime`

Take a look at the output of this command to see what was generated.

Continue to [[Step 3: Database Migrations|Step 3: Database Migrations]]