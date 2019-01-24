### Be in the desired project directory <br></br>
**In terminal** <br></br>

    npm init                    //Initializes NPM in that directory
    touch webpack.config.js     //A Configuration file for Webpack
    mkdir public                //Makes a folder to hold Bundle and Index.html 
    cd public                   //Travel into the public folder
    touch bundle.js             //Make Bundle
    touch index.html            //Make Index.html
    cd ..                       //Travel back out to root directory
    mkdir src                   //New folder to hold our react app
    cd src                      //Travel into the src folder
    touch index.jsx             //Make the root of your React App
    mkdir components            //Create new folder to hold all your Components
    cd components               //Travel into components folder
    touch App.jsx               //Main Source of truth file for React 
    cd ..                       //Travel out of Component
    cd ..                       //Travel out of src


//should end up in Root Directory

***

**Open index.html "should be in public"** <br></br>
Incorporate something like this 

    <!DOCTYPE html>
        <html>
            <head>
                <title>The Minimal React Webpack Babel Setup</title>
            </head>
            <body>
                <div id="app">Hello World</div>
                <script src="./public/bundle.js"></script>
            </body>
       </html>

***
**Set up webpackConfig.js**
>Remember to change the file paths in red

```diff
    const path = require('path');
    module.exports = {
-      entry: path.resolve(__dirname, 'INSERTFILEPATH'),
      output: {
        filename: 'bundle.js',
-        path: path.resolve(__dirname, 'INSERTFOLDERNAME'),
      },
      mode: 'development',
      devtool: 'inline-source-map',
      module: {
        rules: [
          {
            test: /\.jsx?$/,
            exclude: /(node_modules|bower_components)/,
            use: {
              loader: 'babel-loader',
              options: {
                presets: ['@babel/preset-env', '@babel/preset react']
              }
            },
          }
        ],
      }
    };
```
***


### Installing WebPack
npm install --save-dev webpack webpack-dev-server webpack-cli

***

### Installing BABEL
npm install --save-dev @babel/core @babel/preset-env babel-loader @babel/preset-react

***

### Installing REACT

npm install --save react react-dom

***

### Open Package.Json and Add this to scripts
"build:dev": "webpack --watch"

***
All done now run `npm build:dev` and webpack will bundle your react app to bundle.js.
Open index.html and you'll see 

 Hello world


