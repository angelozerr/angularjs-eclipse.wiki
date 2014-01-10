# Angular Explorer View

Angular Explorer View gives you the capability to display lits of modules and controllers of your AngularJS application : 

![Angular Explorer view](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularExplorerViewOverview.png)

This view is usefull for :
 * display modules, controllers, etc in a view and go to the definition if you double click on it (open the JS editor and select the module, controller).
 * AngularJS "HTML templates" where module and controller is not defined inside the HTML. So you can link module and controller to the current HTML editor to benefit with Angular expression completion.

TODO : finish dev.

# How to configure the view?

## Define script path

Script path is configurated in the Tern Project properties

![Configure script path](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLConfigureScriptPath3.png)

## Open "Angular Explorer" View

![Open Angular Explorer view](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLOpenAngularExplorerView.png)

# Use the Angular Explorer view?

## Go To Definition

The "Go To Definition" contextual menu gives the capability to open the JS editor and select the module, controller selected (you can do that too with double click) :

![Go To Definition](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularExplorerGoToDefinition.png)

## HTML Template (Link/Unlink)

No completion :

![Controller Link 1](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularExplorerAndControllerLink1.png)

To resolve this problem, you can link teh HTML file to a controller with "Link to controller" menu action: 

![Controller Link 2](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularExplorerAndControllerLink2.png)

If you reopen completion, you will see completion : 

![Controller Link 3](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularExplorerAndControllerLink3.png)

