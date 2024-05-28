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

## Description

The Silex editor is where you build and edit your website. Here we'll go through the various components that make up the editor UI.  

## <h2 id="table-of-contents">Table of Contents</h2>

[Editing Techniques](#editing-techniques)  
[Context Menu](#context-menu)  
[Dashboard](#dashboard)  
[Elements](#elements)  
[Components](#components)  
[Text, fonts and styles](#text-editor)  
[Main Menu](#main-menu)  
[Pages and links](#pages)  
[Properties](#properties)  
[Settings](#settings)  
[Stage](#stage)   
[Widgets](#widgets)

## <h2 id="editing-techniques">1 Editing Techniques</h2>

> Update this section  

You can edit, add, remove, or re-size elements using the mouse, [properties](#properties), or the [context menu](#context-menu).

In the mobile editor use the keyboard arrow keys to move elements up/down in a container. 
   
Resizing elements, changing background-color, and changing images in the mobile editor will not take effect in the desktop version of your webpage. 
   
Adding or removing elements or moving elements into different containers will take effect in the desktop version of your webpage.    
[Back to Top](#table-of-contents)
<hr></hr>


## <h2 id="context-menu">2 Context Menu</h3>

The context menu allows designers to access frequently used editing functions without having to navigate the main menu bar. The context menu provides the following functions:
* **quick page navigation** - allows designers to select a page from a multi-page website
* **text editing window** - opens a text editing window with standard text formatting options 
* **copy and paste**
* **layer change** - moves elements up and down from the bottom of a set of page layers to the top or vice-versa.

![Silex UI](https://user-images.githubusercontent.com/10900318/27765859-de6e27d6-5e72-11e7-9fe6-def5b4c922f7.png)  
[Back to Top](#table-of-contents)  
<hr></hr>



## <h2 id="dashboard">3 Dashboard</h3>
The dashboard opens when Silex starts.

![Silex dialog: create a new website](https://user-images.githubusercontent.com/715377/49300343-3d0e9a00-f4c2-11e8-8b48-f164607bbd75.png)

The dashboard provides the following options:

#### File History
* Select an html file from the recent html file history listing to open for further editing (files are pulled from cloud storage).   

#### Import
* The import button allows users to open Silex projects from the storage service they are using: GitHub, Dropbox, WebDav or ftp services are currently available. 

#### Templates

Below the html file history is a set of web pages that can be used to start designing a new website from scratch or from a template.

The pre-made templates provided for Silex users are licensed under the creative commons license.

A set of thumbnails is listed that gives users a quick preview of the templates available for use. 
Under each thumbnail the template name is listed on the left and users can click on three other options to the right to get more information about the template they are interested in
* **_Preview_** opens the template demo website in a new browser tab so users can review the sections of each template in detail.
* **_Detail_** opens up the readme.md file associated with the template on GitHub so users can get background info for each template.
* **_Select_** opens a chosen template the Silex editing window. 

Once a blank layout or community template is selected, the primary Silex editing window (below) will open and users can begin designing and exploring the full functionality of Silex. 

![Blank Silex Editor](https://cloud.githubusercontent.com/assets/22356441/25876498/70f96f7c-34d2-11e7-8ffb-7901b45e0c59.png)

For further information, you can find these short dashboard-related videos under [Tutorials and Guides](https://github.com/silexlabs/Silex/wiki/Tutorials-and-Guides):   
* [Opening a Website from Cloud Storage via the Dashboard](https://github.com/silexlabs/Silex/wiki/Opening-Website-from-Cloud-Storage-via-Dashboard)   
* [Starting a Website from a Blank Layout](https://github.com/silexlabs/Silex/wiki/Starting-a-Website-From-a-Blank-Layout)   
* [Using the Dashboard to Edit a Template](https://github.com/silexlabs/Silex/wiki/Using-the-Dashboard-to-Edit-a-Template)   
[Back to Top](#table-of-contents)  
<hr></hr>

## <h2 id="elements">4 Elements</h2>
> this section needs more details - [help needed](https://github.com/silexlabs/Silex/issues/608)

Think of Silex elements as building blocks. You use them to create your website content. You can add an element by simply pressing the "+" from the left vertical menu bar in the [editor](https://editor.silex.me/). Double click on an element to edit its content.

### 4.1 Element Types

Basic elements:  
* [Text](#text)   
* [Images](#images)  
* [Containers](#containers)  
* [HTML](#html)  
* [Sections](#sections)

![the + menu](https://cloud.githubusercontent.com/assets/6483546/22599370/0010270a-ea37-11e6-94e2-1178f6c2cebd.png)

### <h3 id="text">4.1.1. Text</h3>

When you create a text element a re-sizable and movable text box will appear in the middle of the stage. Double click the text box to open it in the text editor. 

### <h3 id="images">4.1.2 Images</h3>

Images can be added to a page in two ways:

* A re-sizeable, movable image element can be added to the stage.
* To create a static image element that will not re-size simply create a container element and set the background to an image of your choosing.  
  
Images used in Selix are all stored in cloud storage. To use an image double click the image thumbnail in the file explorer window.

### <h3 id="containers">4.1.3 Containers</h3>
Containers are used to group elements.  
To move elements inside the container: 
* add the container 
* select elements and drag and drop them in the container in the order you would like them to appear
* send the container to the back layer  
An element border can be set when it is put in a container. 

### <h3 id="html">4.1.4 HTML</h3>

When you want to add HTML code to your website, embed code for a Youtube video, embed an open-street or twitter map then you will need to use an HTML element.

Double click on the HTML element to edit its content in the HTML editor.

### <h3 id="sections">4.1.5 Sections</h3>

Sections have a background and a foreground container. Each container allows you to drop in elements and style them using standard Silex functions. The background container uses 100% browser width and is set to the background. The foreground container is centered within the background container. You can change its width just as you would any other container. 

![screenshot from 2017-03-01 13-43-37](https://cloud.githubusercontent.com/assets/6483546/23460325/2303f9aa-fe85-11e6-956e-df257d5d3462.png)

Sections are designed to be used for:

* Header/footer patterns
* Stripes layouts - here are some great [examples](http://www.land-of-web.com/inspiration/web-design/eye-catching-website-designs-based-on-horizontal-stripe-layout.html)
* [Hero images](https://en.wikipedia.org/wiki/Hero_image)
* Websites containing pages of different heights
* Easy rearranging of content - move sections up/down with keyboard arrow keys

> help wanted: Write a tutorial for any of the options above - check [here](https://github.com/silexlabs/Silex/issues/608) to learn more.

*Tip*: You can force the width of the foreground containers for all sections of the website: 
 * Open **Settings**
 * Under **Website Width**, enter the desired width value

![screenshot from 2017-03-01 13-42-24](https://cloud.githubusercontent.com/assets/6483546/23460333/2eee5486-fe85-11e6-88bd-8e61904f1d72.png)  
[Back to Top](#table-of-contents)
***

## <h2 id="components">5 UI Components</h2>

Components can be added to the stage like elements. They are also manipulated like base elements, e.g. the text box.

A component is based on an element, but it adds special functionality. Components have additional parameters which depend on the component type, e.g. a list of images for a slideshow.

Components can be added using the "+" menu bar. They have [properties](#properties) and parameters, which can be changed in the params panel. Double click on a component to display the params panel.

Here are the available components:
* [Contact Form](#contact-form)
* [Hamburger menu](#hamburger-menu)
* [Live Map](#live-map)
* [Share Bar](#share-bar)
* [Slideshow](#slideshow)
* [Skill Bar](#skill-bar)



### <h3 id="technical-overview">Technical overview of Silex components</h3> 

In Silex, components are made of two files:
* a template file (.ejs) which contains HTML code (it may include Javascript and CSS)
* a yaml file (.yml) which holds all the info about the component, the description of its parameters, etc

See the [component files in Silex source code](https://github.com/silexlabs/Silex/tree/develop/src/components).

Silex uses [Prodotype](https://github.com/lexoyo/Prodotype) to compile the components and create the UI which allows you to edit their parameters.  
[Back to Top](#table-of-contents)



### <h3 id="contact-form">Contact Form</h3>

This is a form which let your visitors get in touch with you.

By default it is configured to use the [Formspree (not open source) service](https://formspree.io/) to make it easy for you to test it. This will forward the incoming messages to your email for free. But you are encouraged to host your own back-end or use a FAAS service such as AWS Lambda to handle the submitted data.

> help wanted: this page needs to be documented

* Preview

![Contact form component](https://cloud.githubusercontent.com/assets/715377/25810348/2721bc00-3410-11e7-9633-32083ddfcf8f.png)

* Edition

![Contact form component](https://cloud.githubusercontent.com/assets/715377/25810349/2727a1ce-3410-11e7-978a-f69fdd6eaafc.png)

* Parameters

![Contact form component](https://cloud.githubusercontent.com/assets/715377/25810350/272883f0-3410-11e7-989f-0070bae2befd.png)    

**Send To:** Enter the email address or the URL of the server you would like the contact form to sent the message entered into the form to.  
**submitButtonLabel:**   This field allows users to change the text on the contact form button.  
**textBackgroundColor:**   Sets the color of the contact button text.   
**buttonBackgroundColor:**   Sets the color of the contact button background.   
**buttonBorderColor:**   Sets the color the contact button border.  
* Users can replace the hexcode in any of the color fields to change the color of the element.  
* Clicking on the color selection box allows users to select a color from the color wheel.  
* There is also an eyedropper available that allows users to select a color from any image currently visible on the computer screen.  
      
  
There are three input fields included that allow users to customize the titles and colors of each input field included with the contact form component.  
    
**field:**   The checkbox allows users to include or remove an input field in your contact form.  
**label:**   Allows users to edit the title text for each input field in the contact form.  
**placeholder:**   Allows users to edit the placeholder text listed by default in each user input field.    
**onsubmit** 
****
[Back to Top](#table-of-contents) 

### <h3 id="hamburger-menu">Hamburger menu</h3>

The hamburger menu component is a button you add to your website, when clicked it opens a panel on the side, which contains links.

In the preview, when you click the button, the hamburger's side panel slides in:

![The hamburger's side panel](https://user-images.githubusercontent.com/715377/155699392-368a68c1-f8a6-4eda-b4c1-983f04dca9bc.png)

Here is how it looks on mobile:

![The hamburger's side panel on mobile](https://user-images.githubusercontent.com/715377/155699328-95b57573-377a-4aa0-ad43-b4d1857942ef.png)

#### How to use the hamburger component

1. Open the "+" menu
1. Click "Hamburger menu" to create a button on the stage (![The hamburger's button](https://user-images.githubusercontent.com/715377/155698822-a2e0288b-5291-4717-8296-02f39895b8be.png))
1. Double click this new button to open its parameters on the right panel
1. click the "+" button in the parameters to add links

#### Hamburger menu design

In the parameters you can change the button colors and the side panel's background color, for example:

![The hamburger menu parameters](https://user-images.githubusercontent.com/715377/155700721-94f60e76-5e4e-4175-8231-89b9a237d7b4.png)

![Hamburger menu custom design](https://user-images.githubusercontent.com/715377/155700735-e728de30-1b92-4985-a8aa-88abe73f85f7.png)

> Pro tip: if you remove the background color, the side panel's background will be transparent

To change the links appearance / design, just do the same as for any element, select it and open the [Style manager](https://github.com/silexlabs/Silex/wiki/editor-ui#style-manager), select the links styles (
![Button for links styles](https://user-images.githubusercontent.com/715377/155701538-75f7fee6-b1b1-4b87-adf9-55d44338a6da.png)
) and change the properties - color, line height... 

For example, this style:

![style editor](https://user-images.githubusercontent.com/715377/155711056-465702de-33ab-490f-b067-4cd4df518d85.png)

Will look like this:

![styled hamburger menu](https://user-images.githubusercontent.com/715377/155711105-52888d4a-7e36-4a9a-9898-f129190ffdab.png)


You can also edit the hover style in this same editor :

![Edit hover style](https://user-images.githubusercontent.com/715377/155701729-ef9586ca-9fc0-4651-af70-805c7f9beabd.png)

[Back to Top](#table-of-contents) 

### <h3 id="live-map">Live Map</h3>

This component is based on the great [OpenLayer project](https://openlayers.org/) by [OpenStreetMap](http://www.openstreetmap.org/).

Creating a Live Map component can be split into two parts:

1. Create a map on the [Open Street Map website](https://www.openstreetmap.org). 
2. Import the map in Silex with the live map component

#### Create a map

Open Street Map is an open-source mapping tool useful in creating maps of any scale that provide useful geographical data in many different contexts. In most cases Silex users will be creating street maps that help their website users find the location of a business or event. 

Setting up a map for the Silex Live Map Component is quite simple.
1. Click and drag the map to the proper region.
2. Press the plus button at the top of the right menu to zoom in.   
* You can drag the screen left and right to properly center it on your location.  

3. Once the map is set at the correct scale right click on your location on the map, and select the Centre Map Here option.    
* Once the map is setup, you can change the geographic data available by selecting different types of map layers.   
* The coordinates of your map are included in the URL. You don't have to save the map to import it into your Silex page.  
* When you are happy with your map copy the Open Street Map URL.  

Full Open Street Map documentation is available [here](http://wiki.openstreetmap.org/wiki/Main_Page). OSM licensing requires developers to credit OSM for all maps used in other websites.   



![Live map component](https://cloud.githubusercontent.com/assets/715377/25810351/272f1e68-3410-11e7-80f2-2a2356529d9c.png)  
_Open Street Map Example_


#### Import the map in Silex with the live map component

1. Add a "live map" component to the stage ("+" menu)
2. Copy the URL from the Open Street Map page.   
3. Paste the URL into the Silex Editor URL field.

![Live map component](https://cloud.githubusercontent.com/assets/715377/25810359/27962086-3410-11e7-8750-7d609a95ea52.png)  

The OSM map will appear in the component block on the Silex page that is being edited. The size of the block can be resized like any other component, and the map will maintain its scale. When the page is previewed or published users can zoom in and out to change the map scale, and drag to other locations on the OSM map. This allows users to get oriented with the larger area your location is in.

[Back to Top](#table-of-contents) 


### <h3 id="share-bar">Share Bar</h3>

This component is based on the awesome project [Simple Sharing Buttons Generator](https://simplesharingbuttons.com/#info)

> help wanted: this page needs to be documented

* Preview

![Share bar component](https://cloud.githubusercontent.com/assets/715377/25810345/270c289a-3410-11e7-9145-c6bdc120dd54.png)

* Edition

![Share bar component](https://cloud.githubusercontent.com/assets/715377/25810347/271275ce-3410-11e7-81c0-7a4f0275c756.png)

* Parameters

![Share bar component](https://cloud.githubusercontent.com/assets/715377/25810346/2711e42e-3410-11e7-8ddf-f9e470da6fea.png)

[Back to Top](#table-of-contents) 

### <h3 id="slideshow">Slideshow</h3>

This component lets you display pictures with captions. It has many parameters to play with.

It is based on the great [Unslider project](http://idiot.github.io/unslider/)

> help wanted: this page needs to be documented

* Preview

![Slideshow component](https://cloud.githubusercontent.com/assets/715377/25810355/274919da-3410-11e7-89fe-b84b9e0de0a3.png)

* Edition

![screenshot from 2017-05-08 16-49-57](https://cloud.githubusercontent.com/assets/715377/25810728/490fed54-3411-11e7-9ab2-700c42879eff.png)

* Parameters

![Slideshow component](https://cloud.githubusercontent.com/assets/715377/25810352/272fe384-3410-11e7-8864-2946bf608d3d.png)

[Back to Top](#table-of-contents) 

### <h3 id="skill-bar">Skill Bar</h3>

A skill bar is often used in online CV's/resumes to display your skills in different subjects: HTML. 90%. CSS. 80%. JavaScript. 65%. PHP. 60% ...

> help wanted: this page needs to be documented

* Preview

![Skill bar component](https://cloud.githubusercontent.com/assets/715377/25810344/270bdafc-3410-11e7-8af4-3b12dd6d3918.png)

* Edition

![Skill bar component](https://cloud.githubusercontent.com/assets/715377/25810343/27072552-3410-11e7-9fc8-921ae969cbd3.png)

* Parameters

![Skill bar component](https://cloud.githubusercontent.com/assets/715377/25810353/2744d988-3410-11e7-9a7a-b83be87bfd11.png)

[Back to Top](#table-of-contents)
<hr></hr>

## <h2 id="text-editor">6 Text, fonts and styles</h2>

To edit texts in Silex, double click on a text box and start editing in place:

![screenshot from 2018-09-10 17-11-31](https://user-images.githubusercontent.com/715377/45306288-9519ae00-b51c-11e8-9a48-addb2962aaa2.png)

### <h3 id="text-format-bar">6.1 The text format bar</h3>

Here is where you can add semantic and style to the selected text:

![Silex text format button bar](https://user-images.githubusercontent.com/715377/45305720-3a338700-b51b-11e8-9553-002e8ca017ef.png)

The available options identify HTML text style tags.

1. "P": the the paragraph tag < p >."P" is used to style body text on a webpage.    
2. link button: sets selected text to a hyper-text link to other html pages.   
3. "B": the bold tag < b >. "B" is used to change the selected font style to bold.  
4. "U": the bold tag < u >. "U" is used to create underline markup for selected text.  
5. "I": the italics tag < i >. "I" is used to change the selected font style to italics.  
6. "H1": the largest heading tag < h1 >. "H1" is used to set a page or section title.  
7. "H2": the second largest heading tag < h2 >. "H2" is used to set a page or section title.    
8. "H3": the third largest heading tag < h3 >. "H3" is used to set a page or section title.  
9. "UL": the unordered list tag < ul >. "UL" sets up a bulleted list.  
10. "OL": the ordered list tag < ol >. "OL" sets up a numbered list.  
11. image button: select an image to add in the middle of the text  

### <h3 id="text-image-options">6.2 Image options</h3>

When an image is selected in a text box, you can change the options of the image

![screenshot from 2018-09-10 17-05-24](https://user-images.githubusercontent.com/715377/45305968-be860a00-b51b-11e8-9f60-ad25fec1764b.png)

Here are the available options for the image in a text box:

* alt: a desctiption which will be visible only to screen readers and search engines
* floating options: 
  * no float: text goes on a new line, not on the same line as the image
  * float left or right: the text goas "around the image", on the left or right

### <h3 id="link-editor">6.3 Link editor</h3>

When you select text and click the link button in the [text format bar](#text-format-bar), the link editor opens and your link is added to the selected text:

![screenshot from 2018-09-10 17-15-35](https://user-images.githubusercontent.com/715377/45306501-2721b680-b51d-11e8-8930-4db216c608c2.png)

#### The external link tab

Select the external link tab like this:
![screenshot from 2018-09-10 17-17-35](https://user-images.githubusercontent.com/715377/45306636-74058d00-b51d-11e8-83cc-1267f60f071f.png)

Links are added using 3 main properties:

> help wanted here

* The URL: help wanted here
* A target which can be
  * _self: help wanted here
  * _blank: help wanted here
* The link title: help wanted here

#### The "Link to a page" tab

![screenshot from 2018-09-10 17-20-51](https://user-images.githubusercontent.com/715377/45306849-e7a79a00-b51d-11e8-949e-d8a11dc974d2.png)
The Link to a page tab  allows you to link to a specific page on your website using the selected text.  

#### The "advanced params" section

![screenshot from 2018-09-10 17-20-35](https://user-images.githubusercontent.com/715377/45306823-d8c0e780-b51d-11e8-8630-8f8aa03294fc.png)

Here you can define the following link attributes:

> help wanted, extract [the definition of these attributes from mdn](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)

* rel
* type
* download

### Style manager

The style manager is located on the right of the website editor. The style manager makes it easy to make style changes to specific blocks. These style choices can be applied on every page of your website, or just on one text box. To begin edit text and format it with the text format bar (see description above). You can change text styles here:

![screenshot from 2018-09-20 11-47-25](https://user-images.githubusercontent.com/715377/45810497-fbe05980-bcca-11e8-9b62-d1ad69cf9aac.png)

> help wanted to write more doc here

Use cases and FAQ

> In my website I want all my P to be grey, my H1 green and my H2 red

Deselect everything (esc key) and edit the styles: 
* "All Style" will be selected
* select "P" and color => grey
* select "H1" and color => green
* select "H2" and color => red

> In my website I want all my P, H1 and H2 to be red

Deselect everything (esc key) and edit the styles: 
* "All Style" will be selected
* select "All" and color => red

This is like a CSS rule saying `h1,h2,p {color:red;}`

> I try to edit "All Style" but when I select it, Silex complains "The style 'All style' is a special style, it is already applyed to all text elements."

![Silex warning "The style 'All style' is a special style"](https://user-images.githubusercontent.com/715377/52372341-8f69bb00-2a1d-11e9-964c-d9a882e70b10.png)

This is because when you select a text box, then select "All Style", Silex understands that you want to apply "All Style" to the text box. What you want to do is Deselect everything (esc or click on "Body" in the bread crumbs as shown in screen shot bellow), then "All Style" will be selected in the style manager.

![Silex bread crumbs](https://user-images.githubusercontent.com/715377/52372561-17e85b80-2a1e-11e9-9259-9837bc9373b1.png)

### Embedded fonts

Located in the website settings, here is how the embedded fonts manager looks like:

![Screenshot: the embedded fonts manager](https://user-images.githubusercontent.com/715377/105605984-ff061b80-5d96-11eb-965b-9e5d7b78ca34.png)

You can add and remove fonts from [google fonts](https://fonts.google.com/), [the open font library](https://fontlibrary.org/) or other web font sites (feel free to add some to the list)

![Screenshot of a font site](https://user-images.githubusercontent.com/715377/105606075-805dae00-5d97-11eb-8638-f08b9af28469.png)

Each web font has a URL (`http://fontlibrary.org/face/absortile-bold` in the example above) and a name, which can include "backup" fonts used while the font is loading (`'AbsortileBoldBold'` in the example above, which should be `'AbsortileBoldBold', serif` to be safe)

These URL and name are what Silex asks for when you add or replace a font:

![Screenshot of the first step to add a font in Silex](https://user-images.githubusercontent.com/715377/105606186-27424a00-5d98-11eb-84c2-799b415831dd.png)
![Screenshot of the second step to add a font in Silex](https://user-images.githubusercontent.com/715377/105606187-27dae080-5d98-11eb-8d6d-5e63532dbe96.png)




## <h2 id="main-menu">6 Main Menu</h2>

> This section needs a new main menu image


The main menu gives you access to all of the major elements and tools included with the Silex Website Editor. Here is the menu content:

* File

  * [Dashboard](#dashboard)
  * Save website - save current work on a webpage
  * Save website as - creates a new html file
  * Publish (see [Publishing and Releasing Your Website](https://github.com/silexlabs/Silex/wiki/Publishing-and-Releasing-Your-Website))
  * File explorer - opens the interface for the cloud storage service used to store files. All webpage assets can be managed from this window.

* Add elements  
    
  * **Elements**  
    * [Text](#text)
    * [Image](#images)
    * [Container](#containers)
    * [HTML](#html)
    * [Section](#sections)  
  
  * **Components**  
    * [Contact Form](https://github.com/silexlabs/Silex/wiki/Contact-form-component)  
    * [Live Map](https://github.com/silexlabs/Silex/wiki/Live-map-component)
    * [Share Buttons](https://github.com/silexlabs/Silex/wiki/Share-bar-component)
    * [Skill Bars](https://github.com/silexlabs/Silex/wiki/Skill-bar-component)
    * [Slideshow](#slideshow-component)
* Code Menu  
  *  Html Head Editor - allows you to add HTML, CSS, or javascript into the head of your html file
  * javascript editor - allows you to add javascript to your html file
  * CSS editor - allows you to link CSS styling to your html markup
* Pages - create a new page
* Undo - crtl + Z  
* Redo - ↑ + ctrl + Z  
* Preview - preview your website in your browser as the end user will see it
* Preview in Responsize - preview your website in a range of simulated devices to examine performance at differing 
* Mobile editor - enter mobile editor mode to change how your site will look on mobile phones
* Desktop editor - enter desktop editor mode to change how your site will look on desktop computers
* Settings
* Help - links connect you to the following information:
  * Github documentation wiki
  * Silex Labs website
  * user forum
  * widget and template downloads
  * newsletter and more!  
[Back to Top](#table-of-contents)
<hr></hr>

## <h2 id="pages">7 Pages and links</h2>

![Page panel opened](https://cloud.githubusercontent.com/assets/715377/21454592/047f018c-c91a-11e6-92ca-d36f25896003.png)

#### Description

List of the pages in the opened website. 

#### Usage

You can open this page panel from the side menu:

![open page panel](https://cloud.githubusercontent.com/assets/715377/21454519/855babda-c919-11e6-8a72-4ae8d4e0474a.png)

You can add, rename, delete, re-order pages with the buttons at the bottom:

![manage pages](https://cloud.githubusercontent.com/assets/715377/21454556/d369cb4a-c919-11e6-909a-1ac5dcecb055.png)

When you select an element, you can set which page is visible from [properties](#properties). You can also "link" the element to a specific page using the "link to" drop-down list in [properties](#properties). This allows you to use the selected element as a link.    
[Back to Top](#table-of-contents) 
<hr></hr>

#### Elements visibility

In Silex, all elements have a `Visible on` property. This is useful for exaple to have a footer and a header which are on all pages (sections with `Visible on` set to `all pages`) but other elements visible only on some pages, e.g. the contact form only on the contact page (component with `Visible on` set to `Contact`)

![Screenshot from 2019-05-21 11-09-20](https://user-images.githubusercontent.com/715377/58112340-ec4a4500-7bb8-11e9-9656-2e867d9f4671.png)

#### Links to pages

All pages need to have links which lead to them so that users can visit the page. In Silex you need to create these links. 

1- On any element you can define a link from the properties menu
![Screenshot from 2019-05-21 11-11-48](https://user-images.githubusercontent.com/715377/58112482-40552980-7bb9-11e9-9826-103f191189d7.png)

2- In the text editor you can add a link on the selected text
![Screenshot from 2019-05-21 11-13-23](https://user-images.githubusercontent.com/715377/58112605-785c6c80-7bb9-11e9-87d3-9dd70350f05e.png)
![Screenshot from 2019-05-21 11-13-01](https://user-images.githubusercontent.com/715377/58112606-78f50300-7bb9-11e9-9138-5760b230238b.png)

3- If you have several page, you probably have a hamburger menu component in the mobile version. You need to add links to the menu to of all your pages
![Screenshot from 2019-05-21 11-20-40](https://user-images.githubusercontent.com/715377/58113136-82cb3600-7bba-11e9-84a6-6dc016956d92.png)



## <h2 id="properties">8 Properties</h2>

### Description

This is where you can edit the properties of the elements selected on the [stage](#stage):

* **Position and size** - adjust X and Y values to change position on the stage. Adjust height and width to change element size

* **Layout** - make a container "flex" and some elements in it "position automatic, this will make elements stack on top of one another, center them automatically or distributed evenly.

* **SEO** - search engine optimization tha adds tool tips and alt-ids to images   

* **Visible on** - you can choose the pages where selected elements are visible, uncheck all for "always visible"  

* **Link** - link the selected elements to a specific page so that it opens the page when the element(s) is clicked  

* **Opacity** - sets the transparency of the selected element as a percentage: 0 is invisible and 100 is solid  

* **Background color** - uncheck transparent and click the box to the left to select a color from the palette   
  
* **Background image** - select an image from cloud storage to set as an element background, you can update several background positioning and display options from here   

* **Border** - add a border to selected elements, you can adjust the following properties:
  * the thickness of the border stroke
  * application of a border on the top, bottom, left or right
  * the corners of the element border can be rounded by adjusting the radius value, and selecting the corner(s) the radius will apply to  

* **Styles** - edit CSS linked to the element you are working with  
[Back to Top](#table-of-contents)
<hr></hr>

## <h2 id="settings">9 Settings</h2>

> this section needs to be updated with the latest version of Silex - [help needed](https://github.com/silexlabs/Silex/issues/608)

The settings button

![the settings button](https://cloud.githubusercontent.com/assets/715377/22371729/0bab0826-e499-11e6-9d1e-c1493a4e39a4.png)

The settings panel 

![Silex settings panel](https://cloud.githubusercontent.com/assets/715377/22371749/25de5806-e499-11e6-9f73-bd3aedae8c2d.png)

#### Description

This panel lets you change the settings of your website, such as

* enable or disable the mobile mode
* website width
* SEO info
* social networks info
* publish settings (see [Publishing and Releasing Your Website](https://github.com/silexlabs/Silex/wiki/Publishing-and-Releasing-Your-Website))
* embedded fonts manager

Please read the help text provided above each setting.  
[Back to Top](#table-of-contents)
<hr></hr>


## <h2 id="stage">10 Stage</h2>

### Description

The stage is where you see your website, and you can select, drag and drop the elements. 

Press shift (↑) and click on an element to select multiple elements. 

Press shift (↑) and drag elements around to keep them aligned.

Double click on a text, HTML box or image to open an editor and change it.

![Silex UI](screenshots/stage.png)  
[Back to Top](#table-of-contents)


## <h2 id="widgets">11 Widgets</h2>

### Description

> This section is written but needs to be copied over. [View the issue here](https://github.com/silexlabs/Silex/issues/605). (help needed)

### <h3 id="multi-column-section">12.1 Multi-Column Section</h3>

#### 12.1.1 Description
This widget is like a section element with multiple embedded containers:
![](https://cloud.githubusercontent.com/assets/715377/26037385/f0c3169a-38f1-11e7-90a9-838e709d0749.png)

Or like this:

![](https://user-images.githubusercontent.com/715377/100245720-a94cf880-2f38-11eb-9b02-dc61652cdbaf.png)

Each container attempts to fill the entire element space. All elements in the containers are centered.

#### 12.1.2 Setup

Open the CSS editor and add this code anywhere
```CSS
/* ********************* */
/* Column section widget */
/* ********************* */

body .editable-style.column-section.container-element {
    padding: 0;
    margin: 0;
}
/* section takes all width */
div.column-section {
  width: 100%;
}
div.column-section > div {
  width: 100%;
}
@media (min-width:481px) {
  .silex-editor div.column-section {
    /* leave space to drop, only in the editor */
    padding: 50px 0;
  }
  div.column-section > div {
    /* 3 elements per line */
    width: 33.333%;
  }
}
/* ********************* */
```  

#### 12.1.3 Create a multi columns section

Add a container to the stage as explained [here](https://github.com/silexlabs/Silex/wiki/Editor-UI#4-elements-1) move the container to the body element (move it somewhere where there is no section, like at the bottom of your site), set its class name to `column-section` like this:  

![](https://cloud.githubusercontent.com/assets/715377/26037427/9ffd7614-38f2-11e7-8bc2-8849a5bf7a5b.png)

Then change the container properties, in the layout section like this:

![](https://user-images.githubusercontent.com/715377/100248093-5b85bf80-2f3b-11eb-8e6b-5cfb4c58b06e.png)

#### 12.1.4 Add columns

Create additional containers and drop them into your column section. For each container, change its properties like this:

![](https://user-images.githubusercontent.com/715377/100248242-8b34c780-2f3b-11eb-8365-aa049eb8c83f.png)


It should look like this:  

![](https://cloud.githubusercontent.com/assets/715377/26037466/46975486-38f3-11e7-90c9-dd79814c9903.png)

#### 12.1.5 Add content

Add text or images into the containers like this:  

![](https://cloud.githubusercontent.com/assets/715377/26037355/863aecb2-38f1-11e7-87c7-d6f851dc630f.png)

For each new element, you need to set its layout property to `automatic` 

#### 12.1.6 Move your section around
Use the up/down arrows just like you do to move sections:	

![](https://cloud.githubusercontent.com/assets/715377/26079516/5438cd42-39c3-11e7-88b0-4ef998b5e6fc.png)


[Back to Top](#table-of-contents)

### <h3 id="details-cards">Details cards widget</h3>

#### About this widget

Here is a widget to create cards which are "foldable", i.e. they have open and closed states.

Here is an example of a closed "details card": 

![a closed "details card"](https://user-images.githubusercontent.com/715377/163976755-51292b82-442e-4166-8d4f-c3bfd0c9ae9f.png)

And here is the same card open:

![an open "details card"](https://user-images.githubusercontent.com/715377/163976895-09aeb0d2-7a9a-43d4-be29-0c33c7f098a2.png)

#### How to

Drop a container in your website and change its tag name to `DETAILS`:
![tag name setting](https://user-images.githubusercontent.com/715377/163977353-5bbf3548-2f4d-445a-8dac-5d7b03fa845b.png)

In the container properties, write `open` - this is to make it open while we are designing

![Screenshot from 2022-04-19 11-49-01](https://user-images.githubusercontent.com/715377/163977603-99953768-e88e-4fc2-8703-1a609bdd3b8f.png)

Inside this container you can add any content you want to the card, it will be hidden when the user clicks on the "details" header

#### Customize the "details" header

Here is the default "details" header: 
![widget header](https://user-images.githubusercontent.com/715377/163977915-bfbed441-3041-40f2-ba68-2062f2d08e0d.png)


In order to change this header, simply drag a new element in the card and set its tag name to `SUMMARY`. This element will then replace the default header

#### Animated arrow to show the open state

In the custom "details" header, add an arrow somewhere and add the css class `details-rotate` to it, like this:

![an arrow with the css class "details-rotate"](https://user-images.githubusercontent.com/715377/164224993-dba11bbd-2f77-4511-88b2-16933c4a3500.png)

Then paste this CSS code in the CSS editor

```css
details .details-rotate {
    transition: transform .25s ease;
}
details:not([open]) .details-rotate {
    transform: rotate(180deg);
}
```

This will rotate the arrow when the details widget opens / closes

![The details widget with custom summary and animated arrow](https://user-images.githubusercontent.com/715377/164226214-5281d58b-bac3-409a-b435-7bd8bc3018a9.png)
![The details widget with custom summary and animated arrow](https://user-images.githubusercontent.com/715377/164226281-5a694f18-7388-476f-903b-08d522febd1a.png)


[Back to Top](#table-of-contents)