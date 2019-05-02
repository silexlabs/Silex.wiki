> This document is a work in progress, we need your help, ask questions in the issues and add info here please

> Please read the page [[How to Host An Instance of Silex]] before trying to create your own components

## About components

Silex components are elements you can add to a website through the "+" menu. They are created with a tool called "Prodotype" which compiles them for Silex and generates the UI.

![Screenshot from 2019-03-15 15-32-05](https://user-images.githubusercontent.com/715377/57109014-fb488080-6cf9-11e9-853d-81604976fe40.png)

## Why components

* Empower your users with new tools
* The UI is generated, you just need to describe the parameters
* It is like a widget (simple HTML code you put in an HTML box) but your users can not view the code, and can edit parameters in a UI

## How to contribute components

The components files live in src/prodotype/components/. Each component is made of an HTML template (.ejs file) and a description file in a markdown file (.md). 

Components files are compiled with the command  `npm run build:prodotype`

If you add components - thank you! Please make a pull request and after it is merged update the documentation wiki.

## Add components to your own instance

You can also add components on your instance only and for your users only. There is [an example of this in this repo](https://github.com/internet-de-france/silex-for-hosting-company).

In short, Silex is included in your project as an npm dependency. You add components in Silex folder and rebuild components.

## How to create components

Components are made of 2 files: a text file which describes its properties, and an HTML template which use the properties to render the component.

Links:

* [The components included in Silex](https://github.com/silexlabs/Silex/tree/develop/src/prodotype/components)
* [Prodotype, the tool used to "compile" the components](https://github.com/silexlabs/Prodotype)

This is how it looks like when you add a component:

![customize silex add component](https://user-images.githubusercontent.com/715377/53307105-96386080-385a-11e9-8b81-3913a6a07d99.gif)
