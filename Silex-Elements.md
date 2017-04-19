> this page needs more details (help needed)

# Elements

Think of Silex elements as building blocks. You use them to create your website content.

You can add an element by simply pressing the "+" from the left vertical menu bar in the [editor](https://editor.silex.me/).

Double click on an element to edit its content.

## Element Types

### Base Elements:
* [Text](#text) 
* [Images](#images)
* [Containers](#containers)
* [HTML](#html)
* [Sections](#sections)

![the + menu](https://cloud.githubusercontent.com/assets/6483546/22599370/0010270a-ea37-11e6-94e2-1178f6c2cebd.png)

### Specialty Elements:
* [Components](#Components)

### Text (`<p>`)

This is what you need to add text to your website. Double click to open it in the text editor. 

### Images (`<img>`)

When you want to add an image and move it and resize it freely you need an image element. In the contrary, when you need an image to cover a zone and keep the proportions you can use a container element and set its background image.

Double click on an image to select a new image with the file explorer.

### Containers (`<div>`)

When you want to group elements, or when you need to have a border around an element which is larger than the element itself, put it in a container. To move elements inside a container, add the container, select the elements and drag and drop them in the container.

### HTML (`<iframe>`)

When you want to add HTML code to your website, or an embed code which comes from Youtube or open street or twitter map or any service, then you will need an HTML element.

Double click on the HTML element to edit its content in the HTML editor.

### Sections (`<section>`)

Sections have a background and a foreground, which are both containers in which you can drop elements and which you can style as you like. The background container is 100% width and behind the foreground. The foreground container is centered within the background container. You can change its width just as you would with any other container. 

![screenshot from 2017-03-01 13-43-37](https://cloud.githubusercontent.com/assets/6483546/23460325/2303f9aa-fe85-11e6-956e-df257d5d3462.png)

Sections are designed to be used for:

* Header/footer patterns
* Stripes layouts - here are some great [examples](http://www.land-of-web.com/inspiration/web-design/eye-catching-website-designs-based-on-horizontal-stripe-layout.html)
* [Hero images](https://en.wikipedia.org/wiki/Hero_image)
* Websites containing pages of different heights
* Easy rearranging of content - move sections up/down with keyboard arrow keys

> help wanted: Add tutorials for the options above - ask in the [forum](https://github.com/silexlabs/Silex/issues) to learn more

*Tip*: You can force the width of the foreground containers for all sections of the website: 
 * Open **Settings**
 * Under **Website Width**, enter the desired width value

![screenshot from 2017-03-01 13-42-24](https://cloud.githubusercontent.com/assets/6483546/23460333/2eee5486-fe85-11e6-88bd-8e61904f1d72.png)

### Components

Components are like elements in that they can be added to the stage and manipulated like the base elements, e.g. the text box.

A component is based on an element, but it adds special functionality. It has additional parameters which depend on the component, e.g. a list of images for a slideshow.

So the components can be added the same way ("+" menu) and they also have properties (editable with [property panel](https://github.com/silexlabs/Silex/wiki/properties)). But they also have parameters, which can be changed with the params panel. Double click on a component to display the params panel.

#### Technical overview of Silex components 

In Silex, components are made of two files:
* a template file (.ejs) which contains HTML code (it may include Javascript and CSS)
* a yaml file (.yml) which holds all the info about the component, the description of its parameters, etc

See the [component files in Silex source code](https://github.com/silexlabs/Silex/tree/develop/src/components).

Silex uses [Prodotype](https://github.com/lexoyo/Prodotype) to compile the components and to create the UI which allows you to edit their parameters.


