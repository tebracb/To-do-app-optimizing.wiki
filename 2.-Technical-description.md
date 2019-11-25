**1.Model–view–controller pattern**
 
The application is designed with the Model–View–Controller (MVC) software design pattern. The program logic is separated into three interconnected elements. The main advantage of the pattern is easy code-reuse and parallel development.

![visual representation of the MVC pattern, source:wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/300px-MVC-Process.svg.png)

The components of an MVC application: 

_Model_

The central component of the pattern, responsible for the data logic. It’s independent of the user interface.  It receives user input from the controller.

_View_

A (visual) representation of its model in a particular format.

_Controller_

A controller is the link between the user and the system, as well as the Model and the View. The controller receives input and converts it to commands for the Model or View.
 
**2.File structure**

HTML: 
* Index.html – the text file giving the basic structure of the page

CSS:
* index.css in the todomvc-app-css folder 
*  base.css in the todomvc-common folder 
Both of the files are loaded within the node moduls.

JS:
Separate files for the separate components of the MVC model:
*  controller.js
*  model.js
*  and view.js

Other js files:
* app.js
* helpers.js
* store.js
* template.js


***
