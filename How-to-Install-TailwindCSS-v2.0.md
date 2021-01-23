### Installing Tailwind CSS v2.0

Because the current version of Rails leverages PostCSS 7 we need to install some different node packages to provide the best compatibility possible.

```
yarn add tailwindcss@npm:@tailwindcss/postcss7-compat postcss@^7 autoprefixer@^9
```

Once Rails gets an update on the PostCSS front you can revisit your Tailwind CSS installation and upgrade by running:

```
yarn remove tailwindcss @tailwindcss/postcss7-compat
yarn add tailwindcss@latest postcss@latest autoprefixer@latest
```

### Create your configuration file
With the node modules installed we can generate a new `tailwind.config.js` file.

```
npx tailwindcss init
```

That will create a new `tailwind.config.js` file at the root of your Ruby on Rails project.

That file can remain there but I like to move it into where we will be working more with our styles that Tailwind CSS brings us.

Inside `app/javascript/` I'll create a new folder called `stylesheets` and move the configuration file there.

Additionally I'll create a new `application.scss` stylesheet within `app/javascript/stylesheets`.

Our folder structure should resemble the following:

```
app/
  javascript/
    packs
    stylesheets/
    - application.scss
    - tailwind.config.js
```

### Include Tailwind CSS
Inside the `application.scss` we just create we will need to add these import statements for Tailwind to includes all of its defaults.

```
/* app/javascript/stylesheets/application.scss */
@import "tailwindcss/base";
@import "tailwindcss/components";

/* Add any custom CSS here */
@import "tailwindcss/utilities";
```

You can add any custom CSS after the `components` import but before the `utilities` import.

### Import the stylesheet inside your packs file of choice

Ruby on Rails ships with an `application.js` file inside `app/javascript/packs`. You can add another file or import it inside `application.js` all the same. We'll need to import the `application.scss file here and leverage Webpack loaders to compile things down.

```
/* app/javascript/packs/application.js */

require("@rails/ujs").start()
require("turbolinks").start()
require("@rails/activestorage").start()
require("channels")

import "stylesheets/application" // Add this line
```

### Require TailwindCSS inside `posts.config.js`

To add TailwindCSS tot he Ruby on Rails project's `posts.config.js` file, you need to required it. You can pass the relative path to your configuration file. Because I added our configuration in the folders within `app/javascript`, I need to pass the full relative URL: `app/javascript/stylesheets/tailwind.config.js` to make this work.

```
/* postcss.config.js */
module.exports = {
  plugins: [
    require("tailwindcss")("./app/javascript/stylesheets/tailwind.config.js"),
    require("postcss-import"),
    require("postcss-flexbugs-fixes"),
    require("postcss-preset-env")({
      autoprefixer: {
        flexbox: "no-2009",
      },
      stage: 3,
    }),
  ],
}
```


### Update your layout file

New Ruby on Rails projects doesn't assume you'll need to account for stylesheets in your `app/javascript` folder. As a result, we need to add a `stylesheet_pack_tag` to our project.

```
<!DOCTYPE html>
<html>
  <head>
    <title>Tailwind 2</title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

    <%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= stylesheet_pack_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>
  </head>

  <body>
    <%= yield %>
  </body>
</html>
```

The `stylesheet_pack_tag` refers to the `application.scss` file we created and imported into the `application.js` file inside `app/javascript/packs`. Styles will be injected dynamically thanks to the default Webpack and PostCSS configuration that now comes by default in Rails 6 applications.

### Make sure you purge those files
Once you have TailwindCSS up and running, I highly recommend setting up the `purge` feature which is now built-in. Simply pass in the paths to files you user TailwindCSS inside. The utility will traverse those files and remove any classes you aren't making use of.

This reduces file sizes and increases your website's performance dramatically.

```
/* app/javascript/stylesheets/tailwind.config.js */
module.exports = {
  purge: [
    "./app/**/*.html.erb",
    "./app/helpers/**/*.rb",
    "./app/javascript/**/*.js",
    "./app/javascript/**/*.vue",
  ],
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
}
```

[Resource Link](https://web-crunch.com/posts/how-to-install-tailwind-css-2-using-ruby-on-rails)