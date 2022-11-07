[![Ftp deployment](../../actions/workflows/ftp.yml/badge.svg)](../../actions/workflows/ftp.yml)
[![SFTP deployment](../../actions/workflows/sftp.yml/badge.svg)](../../actions/workflows/sftp.yml)
[![Github Pages deployment](../../actions/workflows/ghpages.yml/badge.svg)](../../actions/workflows/ghpages.yml)

# I2K static starter

## I2K stack

Tools we use @[Internet 2000](https://internet2000.net/)

* [11ty static site generator](https://www.11ty.dev/) 
* [Silex website builder](https://www.silex.me)
* [Directus headless CMS](https://directus.io/)
* Deployment and hosting on github pages with a Github action or Netlify
* Deployment to any hosting company (FTP) with a Github action

## About i2k starter

[This repository](https://github.com/internet2000/starter-silex-11ty) is a template repository, you can use it to create a site with [11ty](https://11ty.dev) and [Stastic](https://github.com/lexoyo/stastic-designer) which is based on [Silex website builder](https://www.silex.me), then deploy to FTP or Github pages or Netlify, with an integration with Forestry admin.

This is included:

* Basic structure for a site with pages and posts
* Directus headless CMS to edit the content - run locally or online
* Silex/Stastic to create layouts in no-code
* A sample Silex/Stastic editable file to edit with [Stastic designer](https://design.stastic.net/) - this lets you edit the 11ty layouts with a drag and drop interface
* Optimized images (webP, different sizes, requires modernizr lib to be loaded on the front end), including images uploaded through directus
* A slideshow with arbitrary HTML as slides
* Deploy to github pages, netlify, FTP, SFTP

## Get started

### Online installation 

> OLD

You can work 100% online, without installing anything on your local computer. This is a good way to start, but you probably will endup working on your local computer  because it is faster and you see the errors in the command line

Here is how to start:

1. Browse to [this repository](https://github.com/internet2000/starter-silex-11ty) and click "use this template" (/!\ be sure to select "Include all branches")

Then continue with online or local install

### Work online:

> OLD

1. Add hosting, see this readme "Github pages" or "Netlify" sections (Netlify is easyier)
1. Open `.silex/example.html` with [Stastic designer](https://design.stastic.net/) and publish from Stastic designer to the root of this repo on Github
1. Create a website on [Directus cloud](https://directus.cloud/) and ...TBD
1. Plug in your directus instance: [add a secret in github](./settings/secrets/actions/new) with the name `DIRECTUS_URL` set to your directus root URL, e.g. `https://l7ch6l.directus.app` and restart the repository action
1. Create a page: new page in directus 

...TBD

### Local installation (work on your local computer)

In order to have your browser reload when the site changes, you should install the [live reload browser extension](http://help.livereload.com/kb/general-use/browser-extensions)

#### Install

> Note: yarn may be much faster than npm, use `yarn install --ignore-engines` to install and then `yarn start`

1. Clone this repository to your local computer 
1. Open 2 terminal windows and `cd` in 11ty on one side and in directus on the other
1. Check the required version of node in [.nvmrc](./11ty/.nvmrc) or use `nvm i`
1. Install the dependencies with `npm i`
1. Start with `npm install`
1. If you see a file `local.env`, copy it to   `.env`

Finally open in your browser:

* Open http://localhost:8080/ to see the website
* Open `http://localhost:8055` and login with `admin@example.com` / `password`

#### Silex/Stastic

> OLD

Start a local instance

1. `npm run start:stastic`
1. Open http://localhost:6805/?service=fs&path=/.silex/editable.html to edit the website

## User guide

### About modules

Modules are a way for the end user to use the CMS and add sections

Good to know:

* in Silex/Stastic, all modules should be on the page `Page` (the layout used for pages)
* each module is made of 1 or more sections

#### Modules themes

In case you want to have several different styles for all modules, e.g. dark/light backgrounds: 

1. in directus, create a field `style` for each module, with a way for the user to select one of the style, e.g. dark and light
1. in Silex/Stastic, add to the module sections the CSS class `{% module-css modules forloop.index %}`
1. in Silex/Stastic, in the CSS editor, define the CSS classes, e.g. `.dark` and `.light`

This will let the user choose a CSS class which will style the module's sections

In case you want to have a module look like it is on top of the next module, e.g. [effect used in this site](https://eqwalgroup.com/), then you need to add to a section the style of the next module. Simply add this CSS class: `{% next-module-css modules forloop.index %}`

#### Modules implementation in liquid

Before all the modules, add a section with these liquid templates:

* Before: `{% comment %}`
* After: `{% endcomment %}{% for module in modules %}`

After all the modules, add a section with these liquid templates:

* Before: `{% comment %}`
* After: `{% endcomment %}{% endfor %}`

Before each module, add a section with these liquid templates:

* Before: `{% assign moduleName = "module-text" %}{% comment %}`
* After: `{% endcomment %}{% if module.template == moduleName %}`

After each module, add a section with these liquid templates:

* Before: `{% comment %}`
* After: `{% endcomment %}{% endif %}`

### About collections

Each collection in Directus is made available to 11ty templates (Silex pages)

> To be documented

### 11ty and liquid templates

We use 11ty with liquid templates in this repository. This means that can use [liquid templates](https://liquidjs.com/) in your layouts, i.e. add liquid in the `{ }` tab in Silex/Stastic:

![liquid templates in silex/stastic](https://user-images.githubusercontent.com/715377/165943701-e6cf25be-7c58-4ef3-a318-5ae69ce81e3a.png)

Bellow are details about the 11ty / liquid part of this starter. You can see examples in the file `/.silex/example.html` (to be opened in Silex / Stastic)

The content files which are already existing:

| content file | layout | permalink | description |
| -- | -- | -- |
| `content/pages/404.md` | `default` | `/404.html` | The page displayed for non existing pages. This is made the default page bu the file `.htaccess` or by the file permalink on netlify and github pages |
| `content/{{ collection }}.md` | the same as collection, e.g. `Page` layout for the `page` collection | defined in the file | This is where the collections become pages and posts |
| `content/category.md`  | `category` | This page display a paginated list of all the pages or posts of a given category. It is duplicated for each category found in the pages and posts. |
| `content/sitemap.md` | none | `/sitemap.xml` | This page lists all the other pages in a format that search engines understand |
| `content/robots.liquid` | none | `/robots.txt` | This page references the sitemap and disables SEO for the /admin/ folder which is used by forestry. |
| `_data/global.json` | none | none | This file contains all the data which is global to the whole website, which not related to a page. You can access the data in liquid with `{{ global.* }}` |

Here are the available collections by default as defined in Directus:

* `collections.page`
* `collections.post`
* `collections.languages`

Here are the available includes:

* `collection`: display a list of pages or posts of a given category. This will be useful for navigation and posts lists, [see the comment here](./_includes/collection.liquid)
* `pagination`: to be documented, does it work?
* `categories`: insert a list of page or posts filtered by category, [see the comment here](./_includes/categories.liquid)
* `nav`: insert a hamburger menu, [see the comment here](./_includes/nav.liquid)
* `hamburger`: insert a hamburger menu, [see the comment here](./_includes/hamburger.liquid)

Shortcodes

* `slideshow`: create a slideshow out of a container, [see the comment here](./scripts/slideshow.js)
* `module-css` and `next-module-css`: add CSS classes on modules sections, [see the comment here](./scripts/modules.js)
* `imgtag`: returns a responsive image tag with `{% imgtag src_attribute, alt_attribute, width_on_mobile, width_on_desktop %}`
* `bgimgtag`: returns a `<style>` tag with CSS code to create a responsive background image on an element with `{% bgimgtag src_attribute, css_selector, width_on_mobile, width_on_desktop %}` - this will create the css rules to apply an optimized bg image

There is [a bug with shortcodes and liquid tempaltes](https://github.com/11ty/eleventy/issues/2348), if you get errors like "Missing param mobileBP, check your liquid syntax (${src})" then try this workaround:

* replace `{% imgtag a, b, c, d %}` with `{% render 'imgtag.liquid', src: a, alt: b, mobileW: c, desktopW: d %}`, e.g. `{% render 'imgtag.liquid', src: module.image, alt: module.title, mobileW: 480, desktopW: 462 %}`
* replace `{% bgimgtag a, b, c, d %}` with `{% render 'bgimgtag.liquid', src: a, selector: b, mobileW: c, desktopW: d %}`, e.g. `{% render 'bgimgtag.liquid', src: module.image, selector: '.mycontainer', mobileW: 480, desktopW: 462 %}`


Filters

* `translate`: add the `translated` attribute in case it has not one already, for example when the item comes from the user selecting a page in the UI: `{% assign targetPagePerma = item.page | translate: lang, 'page' | permalink: true, 'page' %}`, see `_layouts/nav.js` for a real life example
* `permalink`: the permalink of any collection item, e.g. `{{ collections.page[0] | permalink }}` returns `/index.html` and `{{ collections.page[1] | permalink }}` returns `/name-or-title/index.html` and `{{ collections.post[0] | permalink }}` returns `/fr/post/name-or-title/index.html`. The collection need to be translated (`translate` filter) and to have the attribute `collection` set or use the optional `name` param, check the code in `scripts/utils.js`
* `absolute`: the absolute URL of a path, e.g. `{{ '/test/' }}` returns `http://localhost:8080/test/`, as per the site's `url` and `baseurl` properties (which comes from the env vars URL and BASE_URL)
* alternate: get all alternate versions of this page, e.g. all other languages, e.g. `{% assign alternates = current | alternates %}{{ alternates.en }}` => `/en/page-title-in-english/`
* `asseturl`: get the URL from an image object coming from directus collections, e.g. `{% assign url = item.image | asseturl: 'This is a text displayed when an error occures (i.e. to find missing images)' %}`
* `optimizeImage`: get the final image URL from a local image URL, e.g. `{{ site.url }}{{ site.baseurl }}{{ current.translated.share_image | asseturl: 'share image' | optimizeImage }}` will return something like `https://www.mysite.com/uploads/aacd7556-5b17-4c00-b35e-9a35bd9efc53.png`

Client side libraries (in Silex / Stastic)

* lightbox: you can include `js/iframe-lightbox.js` and `css/iframe-lightbox.css` then use [the iframe-lightbox lib as described here](https://github.com/englishextra/iframe-lightbox)
* modernizer is already included in the site, you can use it

### Directus

This repo contains a directus server for local development, see [.directus's README.md](./.directus/README.md)

By default this server is used, but you can set the environment variables `DIRECTUS_URL`, `DIRECTUS_PATH`, `DIRECTUS_PORT` to change this default, [as defined here](./scripts/directus-client.js#L16).

Every collection you create in directus will be made available to Silex/Stastic layouts by eleventy [as per this code](./.eleventy.js#L18), i.e in directus the collection `pages` has a `name` field which is available in the layouts as `{% for item in collections.pages %}{{ item.name }}{% endfor %}`

The 2 base collections created in this starter are pages and posts. [Pages are rendered with this file](./content/pages.md). [Posts are rendered with this file](./content/posts.md) 

### Stastic / Silex

In order to edit 11ty layouts, we use [Stastic](https://design.stastic.net), a fork of [Silex](https://www.silex.me) augmented with templates / layout editing features. In stastic you can use 11ty's builtin language "liquid" to create layouts.

> Tip: look at the tabs "{ }" and "CMS" in the properties on the right ![liquid templates in silex/stastic](https://user-images.githubusercontent.com/715377/165943701-e6cf25be-7c58-4ef3-a318-5ae69ce81e3a.png)

Start with the sample site `/.silex/example.html`, also called "the starter template". Open it in [Stastic](https://design.stastic.net) and publish at the root of this repo.

About pages: the pages in Silex/Stastic are published as layouts in 11ty. Here are the minimum required pages:

| page name in Silex | layout | description |
| -- | -- | -- |
| Default | `_layouts/default.html` | This layout is used by `content/pages/404.md` which is the page displayed for non existing pages. Use the default layout when you create other page which need simple design, e.g. just the header, footer and a text. |
| Page | `_layouts/home.html` | This layout is used by `content/pages/index.md` |
| Post | `_layouts/post.html` | This layout is used by `content/posts/*.md`. It displays the content of a post. |

Links:

* stastic latest version is [available online here](https://design.stastic.net/)
* [stastic source code](https://github.com/lexoyo/stastic-designer)
* [Silex documentation](https://github.com/silexlabs/Silex/wiki/)
* [Silex forums to ask for help](https://github.com/silexlabs/Silex/issues/)

## Deployment

This starter has everything setup to deploy to github pages, netlify and FTP. Github actions are used to build the site and deploy. You need to create github secrets for the actions to deploy to FTP or Github pages. Depending on where you deploy to, you might have to add environment variables.

About environment variables (env vars) and Github actions secrets

* For the production build, the build environment has to have the env var `NODE_ENV` set to `production` then any error will break the build (see [scripts/optimize.js](./scripts/optimize.js))
* In order for the sitemap to be generated, add the `URL` secret to your website, and set it to the final website URL. To do so, [open the settings of the website, "secret" section and create the "URL" secret](./settings/secrets/actions/new).
* `URL` optional website URL (defaults to `/`), is used in the `absolute` filter
* `BASE_URL` optional base url, when defined it should start with a `/`. In case you deploy your site *not* at the root of your domain name - e.g. https://my-name.github.io/my-site/, you will need to [open the settings of your new repository, in the "secret" section, create a new secret](./settings/secrets/actions/new), call it `BASE_URL` and set its value to your website path, e.g. `/my-site`. This path will be used for all links and image URLs, e.g. `<img src="/my-site/assets/image.png">`). Note: make sure you use {{site.baseurl}}{{site.url}} in all your links or use the `absolute` filter (`{{ '/my-path' | absolute }}`)

### host on github pages

This repository conains an action to deploy on github pages automatically

Here is what you need to do to activate it:

1. Create a [deploy token here](https://github.com/settings/tokens) with the access write `public_repo`
1. [In the settings of the website, "secret" section, create a new secret](./settings/secrets/actions/new), call it `DEPLOY_TOKEN` and paste the token as its value 
1. Enable actions in the settings of the repo and in the "Actions" tab

In order to use a custom domain, open your repository settings, "pages" section, set the custom domain there.

### host on Netlify

All you need to do is go to netlify.com and import your website from github (select this repository and "eleventy" if it asks for a static site generator)

### host on any hosting with FTP/SFTP deployment

Here is what you need to do to activate it:

1. Enable actions in the settings of the repo and in the "Actions" tab
1. [In the settings of the repository, in the "secret" section, create 1 new secret](./settings/secrets/actions/new), per option: ftp_host, ftp_port, ftp_username, ftp_password, ftp_protocol, ftp_path, ftp_local_path - see the [meaning of each option in the FTP deployment action docs here](https://github.com/marketplace/actions/ftp-deploy#settings) and the equivalent [docs for SFTP deployment](https://github.com/marketplace/actions/sftp-ssh-action)

| key | value |
| --- | ----- |
| ftp_host | `ftp.digitalforest.fr` |
| ftp_port | `21` |
| ftp_path | `/public_html/` |
| ftp_path_staging | `/public_html/staging/` |
| ftp_username | the one created in digital forest admin, e.g. ocr@ocr.internet2000.net |
| ftp_password | the one created in digital forest admin |
| sftp_private_key | the private key (the content of the private key file) |
| sftp_passphrase | key pass phrase |

This is what the secret section should look like:

![settings of the repository, "secret" section, create 1 new secret](https://user-images.githubusercontent.com/715377/149593587-1e5497c0-a52c-49c0-8196-23b87bf67a9b.png)

