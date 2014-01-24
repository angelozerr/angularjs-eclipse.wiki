# JSDT Editor

Tern.java extends the JSDT plugins to use tern completion, hyperlinks with the JSDT Javascript Editor. 

Note : it should be possible too extend other Javascript editor with tern by developping a plugin eclipse.

# Completions

## angular

Completion on angular variable : 

![JS Angular Completion Angular](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSAngularCompletionAngular.png)

Completion on angular module : 

![JS Angular Completion Module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSAngularCompletionModule.png)

Completion on angular elements like $http :

![JS Angular Completion Http](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSAngularCompletionHttp.png)

Completion on injected service :

![JS Angular Completion Service Injection](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSAngularCompletionServiceInjection.png)

## javascript

Completion on javascript elements like array :

![JS Completion Array](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSCompletionArray.png)

# Hyperlink

Ctrl+Click on any javascript elements (variable, function) open hyperlink : 

![JS Hyperlink](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSTernHyperlink1.png)

If you select "Tern - Go to definition", tern is used to search and select the javascript definition:

![JS Hyperlink](https://github.com/angelozerr/angularjs-eclipse/wiki/images/JSTernHyperlink2.png)

It works too if your variable, functions is defined on other files (if script path is well configured).


