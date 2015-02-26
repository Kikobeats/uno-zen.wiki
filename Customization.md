## Google Analytics

Edit `partials/google-analytics.hbs` put your [Google Analytics](http://www.google.com/analytics) domain ID in the line 6 like:

```
ga('create', 'UA-YOURIDHERE', 'auto');
```

## Comments

Edit `partials/comments.hbs` and put your [Disqus](https://disqus.com) shorcut in the line 5 like:

```
var disqus_shortname = 'myShorcut';
```

## Sidebar Name

Edit the file `partials/aside.hbs` and change the name to show modifying the `h1` header. 

The description is automatically obtained from the description of the blog.

## Colors

Edit the file `assets/scss/modules/_variables.scss`.

## Social Networks

Edit the file `partials/social.hbs`.

## Links

Edit the file `partials/links.hbs`

## Favicon

Create your favicons with [Favicon Generator](http://realfavicongenerator.net/) and puts it in `assets/img`.

## Cover

Replace the `assets/img/cover.jpg` file. If you put another with different extensin remember modify the CSS for do it.

## Multiaccount support

You can enable the multiaccount support for post editing the `posts.hbs` and editing the code commented inside the meta post information.



