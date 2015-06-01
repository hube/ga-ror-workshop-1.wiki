The `config/routes.rb` describes the URLs (routes) that your Rails app responds to. We'd like to customize the home page to show all our posts.

1. Open `config/routes.rb`
2. Add `root to: 'posts#index'` before the comments in the file (comments are lines that begin with `#`)
3. Now visit http://localhost:3000 again (if you see an error on Windows, please see the note at the bottom of this page)

What is your homepage now?

You can view all the routes in your Rails app using `rake routes` or by visiting [http://localhost:3000/rails/info/routes](http://localhost:3000/rails/info/routes). 

For more details on how routing in Rails works, check out the [Rails Guide](http://guides.rubyonrails.org/routing.html).

Continue to [[Step 6: Trying It Out|Step 6: Trying It Out]]

##Errors on Windows
If you see the `ExecJS::ProgramError` error on Windows, change this line in `app/views/layouts/application.html.erb`:
```erb
<%= javascript_include_tag "application", 'data-turbolinks-track' => true %>
```
to
```erb
<%= javascript_include_tag "default", 'data-turbolinks-track' => true %>
```
