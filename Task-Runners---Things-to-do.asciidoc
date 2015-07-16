Task runners like Grunt or Gulp

- Work in as small chunks of CSS and JavaScript as makes sense to you, then concatenate them together for the production website.
- Compress your CSS and minify your JavaScript to make their file sizes as small as possible for your production website.
- Optimize your images to reduce their file size without affecting quality.
- Use Sass for CSS authoring because of all the useful abstraction it allows.
- Running your CSS through Autoprefixer (A+ Would recommend) instead of a preprocessor add-ons.
- Writing and running JavaScript unit tests (example: Jasmine).
- Build your image sprites and SVG icons automatically (example: Grunticon).
- Start a server, so you can link to assets with proper file paths and use services that require a real URL like TypeKit and such, as well as remove the need for other tools that do this, like MAMP.
- Check for code problems with HTML-Inspector, CSS Lint, or JS Hint.
- Have new CSS be automatically injected into the browser when it ever changes.
- Help you commit or push to a version control repository like GitHub.
- Add version numbers to your assets (cache busting).
- Help you deploy to a staging or production environment (example: DPLOY).

You might level up by simply understanding more about Grunt itself:

Read Grunt Boilerplate by Mark McDonnell.
Read Grunt Tips and Tricks by Nicolas Bevacqua.
Organize your Gruntfile.js by splitting it up into smaller files.
Check out other people’s and projects’ Gruntfile.js.
Learn more about Grunt by digging into its source and learning about its API.