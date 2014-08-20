Here's a list of the most noteworthy things in the AngularJS Eclipse 0.4.0 release which is available for download since August 2014. You can see [issues for 0.4.0](https://github.com/angelozerr/angularjs-eclipse/issues?milestone=2&page=1&state=closed)

Please read [New and Noteworthy 0.4.0 of tern.java]( https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-0.4.0)

# HTML Features

## Controller 'as'

See [issue 70](https://github.com/angelozerr/angularjs-eclipse/issues/70) : 

![Controller as](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/HTMLAngularControllerAs.png)

## Completion/Hover Popup

Hover and completion uses a popup to display useful informations. This popup was improved by using BrowserInformationControl like JDT does : 

 * image icons are used inside the popup
 * hyperlink are available : click on hyperlink opens a Web Browser.

Before this improvment, popup had not image and available hyperlink : 

![Old Hover](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/OldHTMLAngularHover.png)

Since 4.0.0, the popup is improved. Here a screenshot with text hover :

![Old Hover](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/NewHTMLAngularHover.png)

Here a screenshot with completion : 

![New Completion](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/NewHTMLAngularCompletion.png)

## Expression Hover

If you hover with your mouse an angular expression, you will see some information about the 
JavaScript model :

![Expression Hover](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/HTMLAngularELHover.png)

## Expression Hyperlink

You can too open the JavaScript model used in an angular expression with Ctrl+Click or F3 : 

![Expression Hyperlink](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/HTMLAngularELHyperlink1.png)

This action opens the well JavaScript file and select the JavaScript model : 

![Expression Hyperlink](https://github.com/angelozerr/angularjs-eclipse/wiki/images/0.4.0/HTMLAngularELHyperlink2.png)
