The `rails generate scaffold` command allows you to generate a model, controller and view all at once. Let's start by scaffolding a Post and a Comment.

1. Our Post model will have a title, a body, an author and a date published. We can generate the Post model with 
  * `rails generate scaffold post title:string body:text author:string published_date:datetime`
2. Our Comment model will have a title, a body and an author. We can generate the Comment model with 
  * `rails generate scaffold comment title:string body:text author:string`

Take a look at the output of these commands to see what was generated.

Continue to [[Step 3: Database Migrations|Step 3: Database Migrations]]