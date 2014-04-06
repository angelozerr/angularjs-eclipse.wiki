# Getting Started

This page explains how to install and configure **AngularJS Eclipse**. This Eclipse plugin is based on the powerful javascript inference engine [tern.js](http://ternjs.net/)
which is written in javascript. To use this engine on Java context, [tern.java](https://github.com/angelozerr/tern.java) is used. It executes
tern.js with [node.js](http://nodejs.org/). That's why you will see that, you must install [node.js](http://nodejs.org/) server or use an embed [node.js](http://nodejs.org/). 

If you don't install node.js or don't use an embed node.js, only syntax coloring and completions directives will be available in HTML editor.

# Installation 

AngularJS Eclipse is developped/tested with Eclipse Kepler. It is adwised to use Kepler (even if AngularJS Eclipse could work with older version of Eclipse).

AngularJS Eclipse provides 2 Update Site for install it :

 * use http://oss.opensagres.fr/angularjs-eclipse/0.1.0/ if you wish to nstall the last release of AngularJS Eclipse.
 * use http://oss.opensagres.fr/angularjs-eclipse/0.1.1-SNAPSHOT/ if you wish to install the current version of AngularJS Eclipse which is not released. This update site is the last version (not released)
 build by [angularjs-eclipse cloudbees job](https://opensagres.ci.cloudbees.com/job/angularjs-eclipse/)

IMPORTANT : if you had installed the http://oss.opensagres.fr/angularjs-eclipse/1.0.0-SNAPSHOT/, please uninstall it before installing AngularJS Eclipse, otherwise Eclipse update site will not install AngularjS Eclipse.

See [Installation - Update Site](https://github.com/angelozerr/angularjs-eclipse/wiki/Installation---Update-Site) for more informations about update sites.

When you will use AngularJS Eclipse update site you will see that:

![Update site](https://github.com/angelozerr/angularjs-eclipse/wiki/images/PluginInstallationWithUpdateSite.png)

You must select:

 * **AngularJS Eclipse Tooling** which is AngularJS Eclipse plugins .
 * select the well *Embed Node.js* according your OS, only if you have not [node.js](http://nodejs.org/) installed on your computer.
 * **Tern** to use tern with Eclipse IDE.
 * **Tern - JSDT** to benefit with angular (jquery, etc) completions and hyperlink in Javascript JSDT Editor.
 * **Tern - server - Node.js** to use tern with node.js.
 
# AngularJS Configuration

Before using AngularJS Eclipse features ([HTML features](https://github.com/angelozerr/angularjs-eclipse/wiki/HTML-Features) and [Javascript features](https://github.com/angelozerr/angularjs-eclipse/wiki/Javascript-Features)) you must convert your project to AngularJS Project : 

![Convert To AngularJS Project](https://github.com/angelozerr/angularjs-eclipse/wiki/images/ConfigureToAngularProject.png)

# Preferences Settings

This section explains how to configure tern and angular.

## Global Preferences

This section is about "global preferences" dialog that you open  with **Window/Preferences**.

### Node.js

AngularJS Eclipse is based on the javascript inference engine [tern.js](http://ternjs.net/) is written in Javascript. To use it, tern is executed with [node.js](http://nodejs.org/) (Rhino is too slow for that). You must configure [node.js](http://nodejs.org/). To do that you can :
 
 * use your installed [node.js](http://nodejs.org/). For that, you must select the "Native node" install type and select the well node file : 

![Native Node](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernNodejsConfigurationNativeNode.png)

when the  native node is selected, it searches node binary in default folders installation (ex : "C:\Program Files\nodejs\node.exe" for Windows) and if it doesn't find,
it searches in your node in your "PATH" environment.   

If you wish to [download and install node.js](http://nodejs.org/download/), it's important to restart your computer before using AngularJS Eclipse in order to your OS update correctly your "PATH" environment with your installed node.js.

 * use an embed node. For that you must install the well embed node.js according your OS : 

![Embed Node](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernNodejsConfigurationEmbedNode.png)

## Project preferences

This section is about "project properties" dialog which is available if you select your project and use "Properties" menu item of the contextual menu (or Alt/Enter).

### Tern Plugins

tern.js provides several [Tern Plugin](http://ternjs.net/doc/manual.html#plugins). Check that **angular** plugin is checked :

![Tern Plugin](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernPluginConfiguration.png). 

The angular plugin gives you the capability to retrieve module, controllers,(custom)  directives, etc from your javascript, manages completion hyperlink, hover, validation in HTML and Javascript editor. It's enable to emulate the angular injection on your $scope, $http, etc.

### JSON Tern definitions

tern.js provides several [JSON Type definition](http://ternjs.net/doc/manual.html#typedef). If you wish to benefit with completion about browser model (ex: document.get...), select it. It provides too an ecma5, jquery definition. For angular, the definition is inside the angular plugin.

![JSON Tern definitions](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernJSONTypeDefinitionConfiguration.png)

### Scripts path

When tern is used for completion, validation, hover, hyperlink, it must load before (just the first time) a list of your Javascript. To do that you must configure your script paths by selecting your js folder which contains your javascripts (it's the same thing than for Java build path) :

![Script paths](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernScriptPathsConfiguration.png)

### Customize Directives syntax

In HTML editor, directives completion provides directive names with the ng-* syntax : 

![HTMLAngularConfigureDirective1](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularConfigureDirective1.png)

Angular supports several syntax like starting with 'x-', 'data-' and use ':', '-', '_' delimiters. You can customize the syntax that you wish for completion
with the project properties. By default you will see this configuration :

![HTMLAngularConfigureDirective2](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularConfigureDirective2.png)

You can select other starts with and delimiters. You can see in the textarea the directive names that completion will show :

![HTMLAngularConfigureDirective3](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularConfigureDirective3.png)

After validating your configuration, completion will show you directive names with other syntaxes :

![HTMLAngularConfigureDirective3](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularConfigureDirective4.png)

### Validation

If you validate with "Validate" menu contextual menu :  

![HTMLAngularValidatorValidate](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidatorValidate.png)

you will see that AngularJS directives will have warn messages : 

![HTMLAngularValidatorWarnDirective](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidatorWarnDirective.png)

In this sample you have 2 warnings messages :

 * a warning with ng-app which is an Angular directive
 * a warning with "a" attribute in the head element which doesn't exist.
   
You could disable the warning message for unknown attribute, but AngularJS Eclipse provides the "HTML Angular Syntax Validator" which is an 
extension of the "HTML Syntax Validator" to support Angular directives. To use this Angular validator, you must enable it and disable "HTML Syntax Validator" : 

![HTMLAngularValidatorUseAngular](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidatorUseAngular.png)

If you revalidate you will see that directive are not marked as warning and other unknown attributes are marked as warning : 

![HTMLAngularValidatorWarnUnknownAttr](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidatorWarnUnknownAttr.png)

# Let's go!

At this step we have finished to configure AngularJS Eclipse, now it's time to check that everything works (tern with node.js is well configured).

## HTML Editor

Open an HTML file by using **Open with/AngularJS Editor** :

![Angular Editor](https://github.com/angelozerr/angularjs-eclipse/wiki/images/OpenWithAngularJSEditor.png)

If you open your HTML file without this editor, you will have not angular syntax coloration, but completion, hyperlink should working.

Try completion on ng-app to open your module:

![Angular Editor](https://github.com/angelozerr/angularjs-eclipse/wiki/images/AngularJSEditor.png)

This feature is managed by tern, if it doesn't work, see [Troubleshooting](#wiki-troubleshooting) section.

## Javascript Editor

Open a javascript editor and try to open completion for angular model:

![Angular Editor](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSEditor.png)

This feature is managed by tern, if it doesn't work, see [Troubleshooting](#wiki-troubleshooting) section.

# Troubleshooting

If you have checked your configuration and completion doesn't work for HTML and Javascript editor, it means that there is a problem with tern with node.js. To verify that you can see errors with :

 * **Error log** view.
 * **Tern console**

## Error log view

![TernErrorLog](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernErrorLog.png)

## Tern console

You can trace the start of node.js server and the request/response of the tern server by using the Eclipse console.

To do that, you must active the tern console for your project:

![TernConsoleProjectProperties](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernConsoleProjectProperties.png)

and open the tern console:

![TernConsoleOpen](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernConsoleOpen.png)

If you retry to execute completion for instance to use tern server, you will see the node.js command and the error in the console:

![TernConsoleError](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernConsoleError.png)

When you will have not problem, you can see the JSON request/response of the tern server when it is use it:

![TernConsoleOK](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernConsoleOK.png)

See [Tern Console](https://github.com/angelozerr/tern.java/wiki/Tern-Console) for more information.

If you have again, problem, please create an issue [here](https://github.com/angelozerr/angularjs-eclipse/issues?state=open).

# Angular Explorer

Angular Explorer View gives you the capability to display Angular elements like modules, controllers of your AngularJS application. To open it go to **Window/Show View** and select **Angular Explorer**  :

![ShowViewAngularExplorer](https://github.com/angelozerr/angularjs-eclipse/wiki/images/ShowViewAngularExplorer.png)

After that you can see your modules, controllers, etc :

![Angular Explorer](https://github.com/angelozerr/angularjs-eclipse/wiki/images/AngularExplorer.png)

Please read [Angular Explorer](https://github.com/angelozerr/angularjs-eclipse/wiki/Angular-Explorer-View) for more information.