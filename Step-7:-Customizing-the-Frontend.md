Our Rails app is functional, but it doesn't look very good. Fortunately there are plenty of great resources out there that can help us beautify our pages. One such resource is [Zurb Foundation](http://foundation.zurb.com/), a CSS library that works well with Ruby on Rails. 

Foundation provides a Rubygem that we can install in our Rails app. Rubygems are a packages of code that provide additional features to your app.

1. Add the line `gem 'foundation-rails'` to the bottom of your `Gemfile`.
2. Run `bundle` and review the output. Did the `foundation-rails` gem get installed?
3. Run `rails generate foundation:install`. This command installs additional files that Foundation requires.
4. Restart your Rails server and visit your app pages again. Has anything changed?

Now that Foundation is installed, let's take advantage of it.

Continue to [[Step 8: Using Foundation|Step 8: Using Foundation]]