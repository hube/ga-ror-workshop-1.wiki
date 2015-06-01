The [Foundation documentation](http://foundation.zurb.com/docs/) describes all of the features that Foundation provides. There are many different elements that we could include to customize our page. 

Let's start by providing a basic layout to the whole Rails app.

1. Open `app/views/layouts/application.html.erb`
2. Replace the contents within the `<body>` tag with:
  ```html
  <body>

    <div class="row">
      <div class="small-10 columns small-centered">
        <%= yield %>
      </div>
    </div>

  </body>
  ```
3. Go back to your browser and refresh the page. What changed?
4. Now customize the form page! Can you make it look nicer?

You can learn more about Foundation's grid system in the [documentation](http://foundation.zurb.com/docs/components/grid.html). There are many examples that can help guide you.

