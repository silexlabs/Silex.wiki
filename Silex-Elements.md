> this page needs more details (help needed)

# Elements
Think of Silex elements as building blocks. You use them to create your website content.


## Element Types


### Base Elements:
* [Text](#Text) 
* [Images](#Images)
* [Containers](#Containers)
* [HTML](#HTML)
* [Sections](#Sections)

![the + menu](https://cloud.githubusercontent.com/assets/6483546/22599370/0010270a-ea37-11e6-94e2-1178f6c2cebd.png)

### Specialty Elements:
* [Components](#Components)


## Text

## Images

## Containers


*Tip*: You can force the width of the foreground containers for all sections of the website: 
 * Open **Settings**
 * Under **Website Width**, enter the desired width value

![screenshot from 2017-03-01 13-42-24](https://cloud.githubusercontent.com/assets/6483546/23460333/2eee5486-fe85-11e6-88bd-8e61904f1d72.png)

## HTML


## Sections

Sections have a background and a foreground, which are both containers in which you can drop elements and which you can style as you like. The background container is 100% width and behind the foreground. The foreground container is centered within the background container. You can change its width just as you would with any other container. 

![screenshot from 2017-03-01 13-43-37](https://cloud.githubusercontent.com/assets/6483546/23460325/2303f9aa-fe85-11e6-956e-df257d5d3462.png)

Sections are designed to be used for:

* Header/footer patterns
* Stripes layouts - here are some great [examples](http://www.land-of-web.com/inspiration/web-design/eye-catching-website-designs-based-on-horizontal-stripe-layout.html)
* [Hero images](https://en.wikipedia.org/wiki/Hero_image)
* Websites containing pages of different heights
* Easy rearranging of content - move sections up/down with keyboard arrow keys

> help wanted: tutorials for each possibility, e.g. "websites with pages of different height", ask in [the forum](https://github.com/silexlabs/Silex/issues) to know more

## Components

Components are like elements in that they can be added to the stage and manipulated like the base elements, e.g. the text box.

A component is based on an element, but it adds special functionality. It has additional parameters which depend on the component, e.g. a list of images for a slideshow.

[Components](https://github.com/silexlabs/Silex/tree/develop/src/components) are made of two files:
* a template file (.ejs) which contains HTML code (it may include Javascript and CSS)
* a yaml file (.yml) which holds all the info about the component, the description of its parameters, etc

Silex uses [Prodotype](https://github.com/lexoyo/Prodotype) to compile the components and create and edit the UI.


### Adding an Element
You can add an element by simply pressing the "+" from the left vertical menu bar in the [editor](https://editor.silex.me/).

