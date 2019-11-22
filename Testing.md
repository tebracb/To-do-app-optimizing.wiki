**1.Manual testing**

 During the manual testing of the application I located the bugs and weak points of the application.
I corrected the typo in controller.js. I fixed the issue with the possible duplicate ID’s by changing the way the ID is generated.

I replaced the following code:
`    var newId = ""; 
	    var charset = "0123456789";

        for (var i = 0; i < 6; i++) {
     		newId += charset.charAt(Math.floor(Math.random() * charset.length));
		}`

with this:

`newId = new Date().getTime();`

The new ID is a timestamp, therefore can never get repeated.

I also noticed that the toggle all functionality (clicking the ˅ symbol) doesn’t work. I fixed the problem by adding the missing id to the checkbox and label.

**2. Jasmine**

The second part of testing was executed by Jasmine, the open source testing framework for JavaScript. 
Here I complemented the already existing tests with new ones based on pre-defined specifications. All the testing in place is unit testing, the testing should include integration tests in the future, especially if the functionality of the app will be extended.

