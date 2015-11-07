# JSDT Editor

Tern.java extends the JSDT plugins to use tern completion, hyperlinks with the JSDT JavaScript Editor. 

Note : it should be possible to extend other JavaScript editor with tern by developing an Eclipse plugin.

# Completions

## angular

Completion on angular variable : 

![JS Angular Completion Angular](images/JSAngularCompletionAngular.png)

Completion on angular module : 

![JS Angular Completion Module](images/JSAngularCompletionModule.png)

Completion on angular elements like $http :

![JS Angular Completion Http](images/JSAngularCompletionHttp.png)

Completion on injected service :

![JS Angular Completion Service Injection](images/JSAngularCompletionServiceInjection.png)

## javascript

Completion on javascript elements like array :

![JS Completion Array](images/JSCompletionArray.png)

# Hyperlink

Ctrl+Click on any javascript elements (variable, function) open hyperlink : 

![JS Hyperlink](images/JSTernHyperlink1.png)

If you select "Tern - Go to definition", tern is used to search and select the javascript definition:

![JS Hyperlink](images/JSTernHyperlink2.png)

It works too if your variable, functions is defined on other files (if script path is well configured).


