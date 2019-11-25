## 1.Manual testing

 During the manual testing of the application I located the bugs and weak points of the application. The following changes were made: 

**1.1 I corrected the typo in controller.js:**

`Controller.prototype.adddItem = function (title) {
...
}`

To this:

`Controller.prototype.addItem = function (title) {
...
}`

**1.2 I fixed the issue with the possible duplicate ID’s by changing the way the ID is generated:**

I replaced the following code:

`var newId = ""; 
	    var charset = "0123456789";`

`for (var i = 0; i < 6; i++) {
     		newId += charset.charAt(Math.floor(Math.random() * charset.length));
		}`
       

with this:

`newId = new Date().getTime();`

The new ID is a timestamp, therefore can never get repeated.

**1.3 Toggle All:**

 I also noticed that the toggle all functionality (clicking the ˅ symbol) doesn’t work. I fixed the problem by adding the missing id to the checkbox and label in index.html.

`<input class="toggle-all" type="checkbox">`

got changed to:

`<input id="toggle-all" class="toggle-all" type="checkbox">`

## 2. Jasmine

The second part of testing was executed by Jasmine, the open source testing framework for JavaScript. 
Here I complemented the already existing tests with new ones based on pre-defined specifications. 

One test needed to be extended. In the original spy setup in ControllerSpec.js an important functionality was not mimiced, therefore an otherwise correct test could not pass.

The following changes were made:


`model.update.and.callFake(function (id, updateData, callback) {
			callback();
		});`

was changed to:

    model.update.and.callFake(function(id, updateData, callback) {
      if (id) {
        for (var i = 0; i < todos.length; i++) {
          if (todos[i].id === id) {
            for (var key in updateData) {
              todos[i][key] = updateData[key];
            }
            break;
          }
        }
      }
      callback();
    });


All the testing in place is unit testing. The testing should include integration tests in the future, especially if the functionality of the app will be extended.

