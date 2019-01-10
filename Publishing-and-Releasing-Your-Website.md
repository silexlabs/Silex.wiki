The publication is a way to prepare your website for the web so that you can make it available online with a hosting service.

> this documentation is outdated, some params are missing and the screenshots should be updated, drop us a line if you feel like helping with that or if you need more up to date info

## Publishing your website

When you click on the File menu (☁ cloud symbol) and then Publish, Silex will generate an optimized version of your website, without the data needed to edit the file, and with several improvements for the search engines and users.

![screenshot from file menu](https://user-images.githubusercontent.com/715377/28025572-122c58c2-6594-11e7-8c88-17dbc0edb5c4.png)

## Hosting providers

When you click the "publish" button from the "file menu", Silex asks you to choose a "hosting provider". Hosting providers make it easy to push your website from within Silex to a hosting service such as Github pages. This will be done after the website has been cleaned up and optimized in the first phase of the publication process.

![Choose a hosting provider](https://user-images.githubusercontent.com/715377/49521747-66ef0480-f8a6-11e8-893e-94921933e6e0.png)

Here are the default hosting providers in Silex:

* Choose from a folder: it opens the file picker for you to choose a folder where the optimized files will be pushed. This is a good option if you bought web hosting from a hosting company such as [Gandi](https://gandi.net) or [indie hosters](https://indie.host), and they provided you with an FTP or SFTP access to your files.
* Github Pages: this is the free hosting service provided to the community by Github. You will need a Github account to be able to push there. Learn more [about Github pages on their website](https://pages.github.com/)
* Jekyll layout: this is a publication option to publish your website as a jekyll layout, so each page will become a layout available in your Jekyll pages and posts. There is an [example Jekyll site](https://github.com/lexoyo/Jekyll-Silex) which can be used to start with this option: follow the instructions there.

## Make your website available online

The next step for you will probably be to make it available to the public. If you want to make your site available online, you will need a hosting. With Silex you have several options:

### Publish to github pages

As explained in the [videos of the "Silex + Github = ♡" series](https://github.com/silexlabs/Silex/wiki/tutorials-and-guides#videos) here is a quick guide to host your site on Github pages, which is free and let you use your own domain name for free. Please open an issue to discuss this if you need more info. Note that github pages do not support https.

To start, publish your site as described above, in a folder on github, let's call it `test-github`, and in a sub folder called `master` (this is important). Your publish settings should look like this:

![Your website's publish settings in Silex](https://cloud.githubusercontent.com/assets/715377/26556069/afa14ac6-4498-11e7-955e-e7cd75ba948c.png)

Then open github.com and go to the `test-github` repository which has been created by silex, and open its settings. In the "github pages" section, choose "master branch" as the source and then click "save". This should look like this:

![Your repository's settings, github pages section](https://cloud.githubusercontent.com/assets/715377/26556063/ab42f646-4498-11e7-9d26-bb24a92e9713.png)

Finally click the adress which is given to you by github (as in the picture above), and you should see your website. Every time you publish your site, it will update it on github pages so be careful ;)

### Use Dropbox + a service provider

If you do not want to deal with the complexity of a "real" hosting, you can publish to your Dropbox, and then use a service like [My.DropPages](http://my.droppages.com/), [Site 44](http://www.site44.com/), [Pancake.io](https://pancake.io/) or [Forge](https://getforge.com/), to get it live on the web. Or you can use [Bitballoon](https://www.bitballoon.com/) or [netlify](https://www.netlify.com/), but these do not support Dropbox.

These services let you make a dropbox folder available online, with a domain name like yourname.site44.com. They are free to use, but you need to pay to use your own domain name, and it is a little bit more expensive than a "real" hosting - around $10/year instead. In fact the only drawback I see for these services is that the companies behind them are very fragile and may close from one day to another.

### Host it yourself

It is recommended that you host your site yourself. This means that you will let a web hosting company or a non profit organization to put your data online - this may be free or paid service. You will then receive codes to access the folder they provide, so that you can transfer your data through FTP (automatic with Silex).

In the settings panel described above, click the browse button to open the file browser, and select FTP from the side bar - the third icon in the picture below.

[[https://cloud.githubusercontent.com/assets/715377/5568518/f3b5e656-8f5d-11e4-8e44-c09de9d7b1a7.png]]

Then publish your site. Silex will transfer all the files to the remote folder.

Any web host can host the web sites you published, since it is only HTML, CSS and Javascript files. In case you need one, Silex Labs foundation recommends these hosting companies:

* [Toile libre](http://www.toile-libre.org/) (website in french), french non profit organizations which offers a web hosting service for free, accepting donations and using only free software
* [Ouvaton](http://ouvaton.coop/Hebergement) (website in french), french cooperative hosting company
* [Arvixe](http://www.arvixe.com/2933.html) which supports Silex development since 2010.
