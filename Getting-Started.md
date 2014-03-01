# Getting Started

# Installation 

Update site available at http://oss.opensagres.fr/angularjs-eclipse/1.0.0-SNAPSHOT/ 

![Update site](https://github.com/angelozerr/angularjs-eclipse/wiki/images/PluginInstallationWithUpdateSite.png)

# AngularJS Configuration

Before using AngularJS Eclipse features ([HTML features](https://github.com/angelozerr/angularjs-eclipse/wiki/HTML-Features) and [Javascript features](https://github.com/angelozerr/angularjs-eclipse/wiki/Javascript-Features)) you must convert your project to AngularJS Project : 

![Convert To AngularJS Project](https://github.com/angelozerr/angularjs-eclipse/wiki/images/ConfigureToAngularProject.png)

# Preferences Settings

## Global Preferences

### Node.js

AngularJS Eclipse is based on the javascript inference engine tern.js which is written in Javascript. To use it, tern is executed with node.js (Rhino is too slow for that). You must configure 
node.js. To do that you can :
 
 * use your installed node.js. For that, you must select the "Native node" install type and select the well node file : 

![Native Node](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernNodejsConfigurationNativeNode.png)

when the  native node is selected, it searchs node binary in defautt folders installation (ex : "C:\Program Files\nodejs\node.exe" for Windows) and if it doesn't find,
it searchs in the folders which are defines in your "PATH" environmenet.   

 * use an embed node. For that you must install the embed node according your OS : 

![Embed Node](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernNodejsConfigurationEmbedNode.png)

## Project preferences

### Tern Plugins

![Tern Plugin](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernPluginConfiguration.png)

### JSON Tern definitions

![JSON Tern definitions](https://github.com/angelozerr/angularjs-eclipse/wiki/images/TernJSONTypeDefinitionConfiguration.png)

### Scripts path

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

# Angular Explorer

![ShowViewAngularExplorer](https://github.com/angelozerr/angularjs-eclipse/wiki/images/ShowViewAngularExplorer.png)

![Angular Explorer](https://github.com/angelozerr/angularjs-eclipse/wiki/images/AngularExplorer.png)

# HTML Editor

![Angular Editor](https://github.com/angelozerr/angularjs-eclipse/wiki/images/OpenWithAngularJSEditor.png)

![Angular Editor](https://github.com/angelozerr/angularjs-eclipse/wiki/images/AngularJSEditor.png)

# Javascript Editor

![Angular Editor](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSEditor.png)
