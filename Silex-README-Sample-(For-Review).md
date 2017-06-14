# Silex Website Builder

The Silex HTML5 website builder is a free, open-source, browser-based website editor created by [Silex Labs](https://www.silexlabs.org/silexlabs/). We make it easy to get started by providing templates, widgets, an array of WYSIWYG drag and drop tools, and an intuitive interface. Our built-in HTML, CSS, and JavaScript editors enable full customization and control over your website.


<p align="center"><img src="https://cloud.githubusercontent.com/assets/715377/25554650/a8d8e3ee-2cd2-11e7-89e1-92d60ca57ed9.png" alt="Silex Logo" height="180"/><p>


## Table of Contents
- [Features](#features)
- [Getting Started](#getting-started)
- [Built With](#built-with)
- [Contributing](#contributing)
- [Authors](#authors)
- [License](#license)
- [Additional Links](#additional-links)

<h2 id="features">Features</h2>

* Easy to use WYSIWYG environment 
* Simple drag and drop tools
* Built-in HTML, CSS, and JavaScript code editors
* Free templates and widgets
* Open source - power to (and from) the people


<h2 id="getting-started">Getting Started</h2>

These instructions will get you set up with a copy of the Silex project on your local machine for development and testing purposes. Remember, these instructions are for developers wishing to help build or improve upon the Silex website builder. If you are a developer or designer wishing to use Silex to build your own website, go to our [website builder](http://www.silex.me/) and start creating!

### Clone the Repository
First you'll need to get a local copy of the [Silex repository](https://github.com/silexlabs/Silex) from [Github](https://github.com/). If you're new to this, follow our [step-by-step instructions](https://github.com/silexlabs/Silex/blob/develop/CONTRIBUTING.md). Otherwise, follow along here. 

Clone the repository. Include the `--recursive` command to ensure that submodules are cloned. From command line:

```
$ git clone --recursive https://github.com/<your-username>/Silex.git

```

Next, navigate to the `/Silex` root directory of the local repository you just created. 

```
$ cd Silex
```

Now, select one of the methods below to install.

### Install and Run Option 1: Docker (Recommended)
Prerequisites:  [Docker](www.docker.com)

##### Install

First, start Docker.

Next, from command line:

```
$ docker run -p 6805:6805 silexlabs/silex
```
##### Run
Run Silex from the browser of your choosing: http://localhost:6805/ 

### Install and Run Option 2: npm client

Prerequisites: <br>
Linux or Mac - [Node.js](http://nodejs.org/), [npm](https://npmjs.org/), [Python(v2.7+)](https://www.python.org/downloads/), [Java(v7+)](https://www.java.com/en/download/index.jsp) 
<br>Windows - [Node.js](http://nodejs.org/), [npm](https://npmjs.org/), [Python(v2.7+) ](https://www.python.org/downloads/) 

##### Install 
From command line:

```
$ npm install
$ npm run build
```

##### Run
```
$ npm start

```
Run Silex from the browser of your choosing: http://localhost:6805/ 

##### Useful npm commands
* `npm start` - starts the server
* `npm run start:debug` - starts the server in debug mode 
* `npm run build` - builds the client-side code (HTML, CSS, JavaScript)
* `npm run build:server` - verifies that the server scripts are correct
* `npm run watch:client` - runs a build when client-side files change

	These commands are defined in [package.json](https://github.com/silexlabs/Silex/blob/develop/package.json).

<h2 id="built-with">Built With</h2>

* [Ace](http://ace.c9.io/) - embedded code editor written in JavaScript
* [Cloud Explorer](https://github.com/silexlabs/cloud-explorer) - free customizable file browser and a self-hosted node.js API server
* [GLYPHICONS](http://glyphicons.com/) - library of precisely prepared monochromatic icons and symbols 
* [Google Closure Library](https://developers.google.com/closure/library/) - JavaScript library for building web applications 
* [Google Closure Compiler](https://developers.google.com/closure/compiler/) - tool for improving JavaScript performance 
* [jQuery](https://jquery.com/) - library that makes using JavaScript for web development easier
* [jQuery UI](https://jqueryui.com/) - curated set of user interaction tools built on jQuery
* [Prodotype](https://github.com/silexlabs/Prodotype) - tool that generates UIs for built templates
* [Unifile](https://github.com/silexlabs/unifile) - Node.js library for accessing cloud storage services with a common API


<h2 id="contributing">Contributing</h2>

Check out our [CONTRIBUTING.md](https://github.com/silexlabs/Silex/blob/develop/CONTRIBUTING.md) to see how you can submit pull requests to us. 

<h2 id="authors">Authors</h2>

See the list of [contributors](https://github.com/silexlabs/Silex/blob/master/docs/contributors.md) who make this project a success. Are you interested in being on this list? Good news - we'd love that! Find out how you can [help out](https://github.com/silexlabs/Silex/wiki/Contribute).


<h2 id="license">License</h2>

We are licensed under the [GNU General Public License](https://github.com/silexlabs/Silex/blob/develop/LICENSE). 

<h2 id="additional-links">Additional Links</h2>

* [Silex Website Builder](https://silex.me "target="_blank")
* [Documentation](https://github.com/silexlabs/Silex/wiki "target="_blank")
* [Issue Tracker](https://github.com/silexlabs/Silex/issues "target="_blank")
* [Getting Involved](https://github.com/silexlabs/Silex/wiki/Contribute "target="_blank")
* [Source Code](https://github.com/silexlabs/Silex "target="_blank")
* [Silex Labs](https://www.silexlabs.org "target="_blank")