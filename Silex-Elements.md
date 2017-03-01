> this page needs more details (help needed)

Silex elements are the building blocks with which you can create content in your website.

The different types of elements:
* Text box
* Image
* HTML box
* Container
* Sections
* Components

You can add elements with the "+" [[menu]]

![the + menu](https://cloud.githubusercontent.com/assets/6483546/22599370/0010270a-ea37-11e6-94e2-1178f6c2cebd.png)

## Sections

Sections have a background and a foreground, which are both containers in which you can drop elements and which you can style as you like. The background container is 100% width and behind the foreground. The foreground container is centered and you can change its width in with the mouse like any container. 

![screenshot from 2017-03-01 13-43-37](https://cloud.githubusercontent.com/assets/6483546/23460325/2303f9aa-fe85-11e6-956e-df257d5d3462.png)

There is a way to force the width of the foreground container of all sections of the website: got to settings and "website width".

![screenshot from 2017-03-01 13-42-24](https://cloud.githubusercontent.com/assets/6483546/23460333/2eee5486-fe85-11e6-88bd-8e61904f1d72.png)

Sections are meant to do the following

* header/footer pattern
* stripes layouts like in these [great website designs](http://www.land-of-web.com/inspiration/web-design/eye-catching-website-designs-based-on-horizontal-stripe-layout.html)
* hero images (see [wikipedia definition of hero images here](https://en.wikipedia.org/wiki/Hero_image))
* websites with pages of different height
* rearrange content (move sections up/down with keyboard arrow keys)

> help wanted: tutorials for each possibility, e.g. "websites with pages of different height", ask in [the forum](https://github.com/silexlabs/Silex/issues) to know more

## Components

Components are like elements in that they can be added to the stage and manipulated like the base elements, e.g. the text box.

A component is based on an element, but it adds special functionality. It has additional parameters which depend on the component, e.g. a list of images for a slideshow.

Components are [defined here in Silex code base](https://github.com/silexlabs/Silex/tree/develop/src/components), they are made of two files:
* a template file (.ejs) which contains HTML code (it may include Javascript and CSS)
* a yaml file (.yml) which holds all the info about the component, the description of its parameters, etc

Silex uses [Prodotype](https://github.com/lexoyo/Prodotype) to compile the components and create the UI to edit it.
