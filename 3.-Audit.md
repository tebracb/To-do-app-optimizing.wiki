## Comparison of todo-app with todolistme.net

I compared our site’s (todo-app) performance with a competitor site. That comparison can be a bit misleading, since the competitor site’s functionality is exceeding ours in many ways.
Unlike our current site, todolistme.net enables the following functionality:

* creating different lists
* creating/having different categories
* drag and drop to-do’s and lists to reorganize or move between categories
* different sorting options
* setting up to-do’s for later days
* creating account and syncing between different devices
* copying lists
* remote view – app opening in small window
* printing

## Main metrics

Todolistme.net:
![](https://i.imgur.com/oOj1Tcc.png)

Todo-app
![](https://i.imgur.com/DCK4Ean.png)

I compared the two sites with the lighthouse tool in the chrome developer tools. Comparing the results in the 5 main categories already gives us an idea about the strengths and weaknesses of each site. Both sites do very well in terms of performance. Todolistme.net scores significantly lower in terms of accessibility (38 points), but the result of our site is not very high either (60 points). Our to-do-app scores also higher in best practices (93 versus 71), and only 3 points lower in SEO (75 vs the competitor site’s 78).

## 1. Performance 

Comparing the performance metrics shows that our site is getting good (green) scores in all 6 of the metrics, while the competitor’s site gets green in 5 of the categories, and one average (yellow) score in Max Potential First Input Delay. Todo-app is faster in all the categories (having the loading times under 1sec). The main reason of this is the difference in complexity between the two apps and the displayed advertisements on the competitor’s site. 
The competitor’s site is also more dependent on 3rd party libraries, which negatively affects the performance:

![](https://i.imgur.com/6lnajBE.png?1)

Loading summary of todolistme.net:

![](https://i.imgur.com/0vpI2X3.png?1)

Loading summary of our todo-app:

![](https://i.imgur.com/Bi0eqan.png?1)

In the detailed summary it’s visible that all actions take significantly longer on todolistme.net. Scripting takes significantly longer because of the Timer Fired and Animation Frame Fired Function calls, which take a lot of time.
Optimizing the javascript code and to have an effective catche policy are recommendations that can help avoiding similar problems.

## 2. Accessibility

Accessibility is becoming more and more important when designing modern web interfaces.
todolistme.net is scoring low in the accessibility scale because of the following:

Contrast:

* 	Background and foreground colors do not have a sufficient contrast ratio.

Best practices:
 
* 	[id] attributes on the page are not unique

Names and labels:

* 	<frame> or <iframe> elements do not have a title
* 	Image elements do not have [alt] attributes
* 	Form elements do not have associated labels

Internationalization and localization:

* 	<html> element does not have a [lang] attribute

## 3. Best Practices

An other big weakness of todolistme.net site that it doesn’t use https, therefore is not secure. Moreover, it’s using the outdated HTTP 1.1 protocol instead of HTTP2.
It’s also using an unsupported version of jQuery.

Other weaknesses:
*  Uses document.write() 
*  Includes front-end JavaScript libraries with known security vulnerabilities 

## 4. SEO

### todolistme
Mobile Friendly:
*  Does not have a <meta name="viewport"> tag with width or initial-scale No viewport meta tag found 

Content Best Practices:
*  Image elements do not have [alt] attributes 

### todo-app
Mobile Friendly:
*  Does not have a <meta name="viewport"> tag with width or initial-scale No viewport meta tag found 

Content Best Practices:
*  Document does not have a meta description 

## 5. PWA

Non of the two sites qualify as a progressive web app at the moment.
Making the necessary adjustments to make our app a progressive web app is currently outside of the scope of this audit, so listing and comparing the aspects of the two apps is currently not needed.




