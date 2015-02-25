1) Fork this repository and clone in local inside the `content/themes` folder of your Ghost installation.

```bash
$ git clone https://github.com/Kikobeats/uno-zen
```

3) Inside the folder exec `npm install && bower install` for install the dependencies.

4) In one terminal run your Ghost server for development and in other run `gulp` command. You should see something like this:

![](http://i.imgur.com/Gf4gPR2.png)

4) For development we use [BrowserSync](http://www.browsersync.io/). This make easy try the theme between different devices (mobile, laptop, tablet,...) and reload the code under changes. Enter in `http://localhost:3001/` to see the BrowserSync panel.

5) When you consider that the development is done and you want to deploy a new version, package your code using `gulp build` command, that minify and concatenate all necessary code.

Happy coding!