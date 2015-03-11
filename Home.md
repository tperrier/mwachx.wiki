# Code Overview
Mobile WACh<sub>x</sub> is a web-based platform for tracking participants in a randomized control trial and managing incoming and outgoing SMS for those participants. This guide gives some details about how to the code is setup.

## Style Guide
The overarching goal for any of the style guidelines in this document are to make the code more readable and maintainable. There are two obvious ommissions in this document: inline documentation in the code, and testing. Here are a few general thoughts to guide us before we jump into specific thoughts for different languages:
  
  - The goal is reduced code and increased reability.
  - Whenever possible we should encapsulate reusable functionality.

### Frontend
The frontend is built using [AngularJS]. Dependencies are managed using [nodejs] for the build tools and [bower] for external libraries. The build system is put together using [Gulp]. Code organization (directory structure) roughly follows the [recommendations from scotch.io].

#### Common styles
There are a few guiding principles that should make the code more manageable. I will start with points applicable to HTML, CSS and JS:

  - All files should have 2 spaces for indentations. No tabs in the frontend files. This is [intentional] [1].
  - Choose a larger number of smaller files to keep files short and more manageable. 
  - CSS class names and custom directives should use hyphens (e.g., `col-sm-6`, `msg-header`, `<mw-message>`).
  - When something needs to be changed or updated, mark it with a `TODO`.
  
##### CSS specific
  - All CSS is written in [LESS].
  - CSS styles should come from class names, not from IDs.
  - Use bootstrap whenever possible. There is a [grid system] that should be able to handle **all** of the layout needs. If not, we're doing something wrong. Similarly, we should override their color system and generate new buttons/labels using their mixins.
  - Use mixins whenever possible to reduce code and increase readability. See the `mixins.less` file. A good example of this (modeled off of Bootstrap's btn-variant mixin) is the `.message-variant`.
  - Use the `variables.less` file to store any parameters.
  - Include only what is necessary. The `bootstrap-mwachx.less` file should remove any components of bootstrap we're not actively using.
  
##### HTML specific
  - No unnecessary markup. If we can get rid of a containing tag, let's do it.
  - Write for legibility. For example:

    ```html
    <label 
      ng-if="message.is_translated && !message.translation_skipped" 
      class="btn btn-xs mw-toggle-btn" 
      ng-class="{'active': message.show_translation}" 
      ng-click="message.show_translation = !message.show_translation" 
      tooltip="Toggle between original text and translation">
        <i class="mw mw-language"></i>
    </label>
    ```
  By putting each attribute on a separate line, the code is significantly more readable.
  - No Javascript in the HTML, with the obvious exception of Angular attributes (e.g., `ng-class`).

### Backend
The backend is built on top of [Django] using the [Django REST Framework].

### Installation

You need to install [nodejs] first. [nvm], the node analog to [rvm] can be useful for getting node installed. 

You need Gulp installed globally:
```
$ npm i -g gulp
```

Clone the repo:
```
$ git clone https://github.com/tperrier/mwachx.git
$ cd mwachx
```

Install dependencies:
```
$ npm install
```

Behind the scenes this will also call `bower install`.  You should find that you have two new
folders in your project.

* `node_modules` - contains the npm packages for the tools we need
* `contacts/static/app/bower_components` - contains the libraries (e.g., Angular) that we are relying on

> **Note:** the `bower_components` folder would normally be installed in the root folder but
we change this location through the `.bowerrc` file.  Putting it in the `static/app` folder makes
it easier to serve the files by a webserver.

Start the backend and build the frontend with Gulp:
```
$ ./manage.py runserver
$ gulp
```

The default gulp command will start a [livereload] server on `localhost:8000`. The [chrome extension] is very useful.

### TODO

 - Write tests
 - Add inline documentation for the code

License
----

Apache 2


[LESS]:http://lesscss.org/
[AngularJS]:http://angularjs.org
[Gulp]:http://gulpjs.com
[nodejs]:https://nodejs.org/
[bower]:http://bower.io/
[1]:http://mdo.github.io/code-guide/#html-syntax
[grid system]:http://getbootstrap.com/examples/grid/
[recommendations from scotch.io]:https://scotch.io/tutorials/angularjs-best-practices-directory-structure
[nvm]:https://github.com/creationix/nvm
[rvm]:https://rvm.io/
[livereload]:http://livereload.com/
[chrome extension]:https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei?hl=en
[Django]:https://www.djangoproject.com/
[Django REST Framework]:http://www.django-rest-framework.org/