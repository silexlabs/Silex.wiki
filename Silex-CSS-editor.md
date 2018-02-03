![Silex CSS editor](https://cloud.githubusercontent.com/assets/715377/4041026/6b462a26-2cf0-11e4-84d7-f0e4fe1494de.png)

## What for?

The CSS editor in [Silex free website builder](http://www.silex.me/) is useful when you want to add CSS rules to your website:

- to add interactivity, i.e. change the style of an element on mouse over, when a link has been visited already, when a given page is opened, etc...
- give several elements the same style
- use advanced styles not available in Silex with a click of the mouse

It is the complementary to the HTML and Javascript languages, which are also available in Silex. See [Silex and HTML](https://github.com/silexlabs/Silex/wiki/Silex-and-HTML) and [Silex and Javascript](https://github.com/silexlabs/Silex/wiki/Silex-and-Javascript) pages.

## How to?

Open the editor with the view menu, `CSS style editor` item.

![](https://cloud.githubusercontent.com/assets/715377/4041027/6b49152e-2cf0-11e4-8c4b-a81dd6d9319a.png)

There you can add standard CSS rules. Feel free to get started with CSS [here](http://kwaweb.com/en/articles/9-css-lesson-1-initiation/).

## Silex CSS classes

When you add a CSS rule to your website in the CSS editor, it is applied to the whole website, not just an element - e.g. this changes the border of all the elements of your website:

```CSS
div{
    border: 1px solid black;
}
```

You also can target specific elements with the CSS classes which are applied by Silex:

* elements
  * `background`= the main container which is by default in a new website
  * `editable-style`= the elements which you have added in your website (images, texts, containers, html boxes)
  * `container-element` = containers
  * `text-element`= text fields
  * `image-element`= images
  * `html-element`= HTML boxes
* pages
  * `paged-element`= elements which are visible only in some pages, not everywhere in the website
  * `paged-element-hidden`= elements which are hidden in the current page
  * `paged-element-visible`= elements which are visible in the current page
  * `page-link-active` = links which open the current page when clicked
  * `page-[page name]`= elements wich are visible on the page `[page name]`
* editor vs website
  * `silex-selected`= selected elements - in the editor only, not in the produced website
  * `silex-runtime`= applied to the body only outside Silex editor (when the site is live)
* text styles 
  * `title`
  * `heading1`
  * `heading2`
  * `heading3`
  * `normal`

This is an example of what can be added in the CSS editor to change the font of all titles in your website

```css
.title,
.heading1,
.heading2,
.heading3 {
    font-family: "calibri", Garamond, 'Comic Sans';
}
```

To discuss these classes and know more about how to use them, see [https://github.com/silexlabs/Silex/issues/129](https://github.com/silexlabs/Silex/issues/129 "this") discussion about styles in Silex.

## Custom CSS classes  ##
The CSS rules may select an element, e.g. this changes the background color of the elements with class name `my-css-class`:

```CSS
.my-css-class{
    background-color: blue;
}
```

To apply this style to an element, you will want to add the class name `my-css-class` to it. To do so, enter Silex advanced "Apollo" mode with **Tools** > **Apollo mode**.

Then select an element. In the properties you will see a text filed named "CSS classes" (the single line text input). Add a class name there, for example my-css-class.



[This page is an issue here](https://github.com/silexlabs/Silex/issues/184)

We need help to move this page from its old issue to here, [read this if you want to help: Move Docs to Wiki](https://github.com/silexlabs/Silex/issues/607)
