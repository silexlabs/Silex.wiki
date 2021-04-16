# Frequently Asked Questions
Here are some frequently asked questions to help you along your way. Feel free to add to the FAQ here, or on social media.

You might also be interested in [[Silex vocabulary]].

### What is Silex and what can it be used for?

Whether you’re a maker about to create your project's website or you’re a designer making websites for customers, you will love Silex.

Your Design, Your Way! Free is not just about price. #Freedom

### How does Silex work?

Silex can be used online or installed on your computer. You can use drag and drop to create a website, then click publish to push it online.

### Can users take payments using Silex?

Silex integrate well with [Snipcart](https://snipcart.com) and Paypal for example. Use the HTML box to paste the code these tools give you for the "add to cart" button.

### Does Silex offer templates?

It does offer a few basic templates, see this section to know [Why is Silex so crude compared to other web page/site building tools?](https://github.com/silexlabs/Silex/wiki/FAQ/#why-is-silex-so-crude-compared-to-other-web-pagesite-building-tools-)

### What's included?

A drag and drop editor, nothing more. You will need to bring in hosting, domain name, design...

### Does Silex offer custom domains?

Silex integrates well with Netlify and Github pages, which offer free custom domains along with quality hosting (and no ads).

### How to get started with Silex?

You probably want to check the tutorials, guides and collaborative documentation
https://github.com/silexlabs/Silex/wiki

### Is Silex really free?

We are passionate project contributors and designers who use Silex for personal and professional projects. Silex Labs uses Silex to teach web design to beginners. We work together as a community to develop our tool our way.

There are no hidden costs, no need to monetize developers or their website's users. No decisions are driven by business interests. Because Silex is open-source, no one will prevent you from adding features or doing business with Silex tools.

###  Why do you need my Dropbox or an FTP username and password? How will I know that my information will be kept safe?

On your first attempt to save a web page you will be asked to provide either your Dropbox or FTP user name and password.

In the case of Dropbox, we do not gain access to your Dropbox credentials. We use the OAuth mechanism they provide, giving you a path to log-in at dropbox.com.

In the case of FTP, we keep your data in a session cookie which lasts one week. After the week ends, it is deleted.  FTP access requires us to save your log-in information in a session cookie; you have to trust Silex Labs (we are a non-profit organization well known in France by open source contributors).

Remember Silex is open-source, so you can host it yourself and keep your data to yourself. See the [readme](https://github.com/silexlabs/Silex/blob/develop/readme.md) for more information about hosting an instance.

### Why do you say Silex is "mobile friendly"? Is it the same as "responsive"?

Mobile friendly means that your websites will look good on any device, and will be presented to Google bots as they expect it.

Responsive is a technical term meaning that the website elements size changes with the size of the windows. In the case of Silex this is not completely true: Silex has 2 states (breakpoints), which are "mobile" and "not mobile". The websites scale as a whole when the window width is too small, not every element resizes independently. This keeps Silex sites always pixel perfect. [See how Silex websites are scaled here](http://www.responsize.org/?url=https://www.silex.me)

### Why am I routed to GitHub when I select the help menu? I want to ask a question, but I don't want to have to log into GitHub. 

If you don't want to ask a question on GitHub, you can ask on [Twitter](https://twitter.com/silexlabs) or 
[Facebook](https://www.facebook.com/silexlabs) or even email us at contact[at]silexlabs[dot]org.

### Will you sell my personal information or the information of my site visitors? 

Never!
We don't have your data anyway, it is stored in your account and served by your hosting company or server. The websites created with silex do not send or receive any data from us.

### Why is Silex so crude compared to other web page/site building tools? ﻿

Silex is developed by its users. We are a team of volunteers, giving our time and energy freely, so the Silex Website Builder has fewer features than commercial web development tools. In addition to its price (FREE), and its customizability, Silex allows you to roll up your sleeves, and start to learn web design standards and understand code.

### I'm new to GitHub, but I want to contribute. How can I get up to speed? 

No matter what your background is, you can [give back and help Silex](https://github.com/silexlabs/Silex/wiki/Contribute). 

If you're feeling technical, here is a great video on [how to contribute to an open source project with GitHub](https://egghead.io/courses/how-to-contribute-to-an-open-source-project-on-github).

### I'm ready to publish my website! How do I do that? 

First of all, congratulations, you made a website! Now go celebrate by reading the article on [how to publish your website](https://github.com/silexlabs/Silex/wiki/Publishing-and-Releasing-Your-Website/).

### How do I propose a code change or open a bug? 

You can [open a GitHub issue](https://github.com/silexlabs/Silex/issues/) here.

If you're interested in contributing your time to make Silex a more robust product, we'd love to have your [help](https://github.com/silexlabs/Silex/wiki/Contribute). 

### About Silex HTML files

> I saved my website with silex editor on github. I get a unique .html file. (It looks like "editable.html" files in templates.) How can I get the full website to host it?

You need to [publish your website and make it available online as described here](https://github.com/silexlabs/Silex/wiki/Publishing-and-Releasing-Your-Website/)

Silex HTML "editable" files contain all your pages and the elements and components

### Elements visible on multiple pages

> When I add a new page it clones the existing one so each change I make on one page persist in the other. How can I design a new page with a different style?

The idea is to use the `Visible on` property of elements to control which is on every page and which is only on 1 or some pages.

There is documentation about this here: [Silex UI, "pages and links" section](https://github.com/silexlabs/Silex/wiki/Editor-UI#pages)

### About the color picker

> I don't like the color picker for text color and background color

it is up to your operating system and browser, e.g. on firefox linux I have ![Color picker firefox linux](https://user-images.githubusercontent.com/715377/58181208-f92a6f80-7c70-11e9-94f2-fcd041fbef46.png)

On windows 10 apparently it is not as good:

![color picker win 10](https://user-images.githubusercontent.com/715377/58182018-786c7300-7c72-11e9-9a39-9d31a1854d45.png)

But @ceubri found a way to change it: https://github.com/silexlabs/Silex/issues/950

### Why do I get the error "Could not open this website for edition as it is a published Silex website"

This is an error which ocures when you try to open a published website for edition. After [publishing a website](https://github.com/silexlabs/Silex/wiki/Publishing-and-Releasing-Your-Website/) Silex can not edit the generated files, only the original file created with Silex.

### Why should I use sections?

Sections in Silex is an important element. They have 2 parts: the background element which is a container with a 100% width, and a container inside the background element which is centered and always visible at any screen size.

Here is [a screenshot of 2 sections in Silex editor](https://user-images.githubusercontent.com/715377/115021433-3da20280-9ebc-11eb-8995-3477a4efe383.png)

Here is [a screenshot of 2 sections in Silex editor, the second section has its background element in green and the centered element in blue](https://user-images.githubusercontent.com/715377/115021429-3c70d580-9ebc-11eb-8fb7-1c2c42341c81.png)

Here is [a screenshot on a wide screen](https://user-images.githubusercontent.com/715377/115021428-3bd83f00-9ebc-11eb-8bbf-a9dc4683a9eb.png)

Here is [a screenshot on a medium size screen](https://user-images.githubusercontent.com/715377/115021425-3b3fa880-9ebc-11eb-883d-1a3ca41b31d2.png)

Here is [a screenshot on a small screen](https://user-images.githubusercontent.com/715377/115021424-3a0e7b80-9ebc-11eb-83ac-a939d936e50b.png)

You can see that the inner element is always visible on all screens, and centered

