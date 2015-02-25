1) Fork this repository and clone in local inside the `content/themes` folder of your Ghost installation.

```bash
$ git clone https://github.com/Kikobeats/uno-zen
```

2) Inside the folder exec `npm install && bower install` for install the dependencies.

3) In one terminal run your Ghost server for development and in other run `gulp`. This prepare the theme for development mode using BrowserSync.

5) Create your favicons with [Favicon Generator](http://realfavicongenerator.net/) and puts it in `assets/img`

6) For change the cover image you want to replace the `assets/img/cover.jpg` file. If you put another with different extensin remember modify the CSS for do it.

4) When you want to prepare a new build just run `gulp build`.

5) Deploy a new version!