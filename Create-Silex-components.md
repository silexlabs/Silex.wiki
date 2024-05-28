<hr>

## This wiki is obsolete, it concerns Silex v2

> ⚠️ WARNING: Support for Silex v2 has stopped.
> 
> [Go to Silex v3 documentation instead](https://short.silex.me/docs),
>
> [Try Silex v3 here](https://short.silex.me/v3),
>
> [Read about it](https://short.silex.me/blog),
>
> [Subscribe to the newsletter](https://short.silex.me/news_en) (En [francais ici](https://short.silex.me/news_fr)

<hr>
> Please read the page [[How to Host An Instance of Silex]] before trying to create your own components

## About components

Silex components are elements you can add to a website through the "+" menu. They are created with a tool called "Prodotype" which compiles them for Silex and generates the UI.

![Screenshot from 2019-03-15 15-32-05](https://user-images.githubusercontent.com/715377/57109014-fb488080-6cf9-11e9-853d-81604976fe40.png)

## Why components

* Empower your users with new tools
* The UI is generated, you just need to describe the parameters
* It is like a widget (simple HTML code you put in an HTML box) but your users can not view the code, and can edit parameters in a UI

## Add components to your own instance

Here is [the code which is explained in this section](https://github.com/silexlabs/custom-silex-components)

### Create a project

You can add components to your instance for your users. Start by creating a new nodejs project as explained in the page [[How To Add Silex To Your Node.js Project]]. In short, Silex is included in your project as an npm dependency. 

### Create a simple component 

For now here is a simple component example. Below your will find more info about how to create components.

Create a folder `components/` at the root of your project.

components/test.ejs:

```ejs
<h1><%= title %></h1>
<p><%= paragraph %></p>
```

components/test.yml:

```yaml
---
name: Test component
description: A simple component which displays a title and a paragraph.
doc: https://github.com/silexlabs/Silex/wiki/Create-Silex-components
category: Test
faIconClass: fa-square
props:
- name: title
  type: string
- name: paragraph
  type: string
  description: 'This is a help text for Silex UI'
  default: 'This is the default value'
```

### Custom index.html to pass options to Silex client side app

Then you need to change the HTML which loads Silex, in order to pass options to Silex. There is a proper way to do this without altering the code of Silex, so that you can keep your changes when updating Silex for example.

Create a [pug](https://pugjs.org/) file called `index.pug` which will "extend" Silex index.html page:
```html
extends ./node_modules/silex-website-builder/src/html/index.jade
append silex-options
  script.
    silex.config.componentFolders.push('components/')
```
In order to serve the new HTML page in place of Silex `index.html`, add this line **before `silex.start`** to your `index.js` (the file which creates the Silex server). It will also serve the dist/components folder
```nodejs
// serve modified html
const path = require('path');
const serveStatic = require('serve-static');
// this needs to be before silex.start
silex.app.use('/', serveStatic(path.resolve('./dist/')));
```

### Build your project

Add necessary npm packages to your project with 

```sh
$ npm install --save prodotype pug-cli serve-static
```

Add the pug build to your `package.json` in order to generate a new HTML page to serve Silex and the components
```json
{
    "build": "npm run build:components && npm run build:html",
    "build:html": "pug index.pug -o dist/",
    "build:components": "prodotype components/ dist/components"
}
```

> Note: if you need to build on windows, you will want to get rid of the `&&` so either call both `npm run build:html` and then `npm run build:components` or [read this article](https://medium.com/@chillypenguin/running-node-npm-scripts-sequentially-on-windows-8737dc24da1f)

Now you can do 

```sh
$ npm run build
```

If you have any questions [please get in touch with Silex issues](https://github.com/silexlabs/Silex/issues/new)

Now run `npm start` and open `http://localhost:6805/`, look for your component in the `+` menu


## How to contribute components

Install Silex sources, see [[Silex Developer Guide]]

The components files live in src/prodotype/components/. Each component is made of an HTML template (.ejs file) and a description file in a markdown file (.md). 

Components files are compiled with the command  `npm run build:prodotype`

If you add components - thank you! Please make a pull request and after it is merged update the documentation wiki.


## How to create components

Components are made of 2 files: a text file which describes its properties, and an HTML template which use the properties to render the component.

Links:

* [The components included in Silex](https://github.com/silexlabs/Silex/tree/develop/src/prodotype/components)
* [Prodotype, the tool used to "compile" the components](https://github.com/silexlabs/Prodotype)

This is how it looks like when you add a component:

![customize silex add component](https://user-images.githubusercontent.com/715377/53307105-96386080-385a-11e9-8b81-3913a6a07d99.gif)
