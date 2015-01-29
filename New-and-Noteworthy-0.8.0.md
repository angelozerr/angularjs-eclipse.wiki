Here's a list of the most noteworthy things in the AngularJS Eclipse 0.8.0 release which is available for download since 01/28/2015. You can see [issues for 0.8.0](https://github.com/angelozerr/angularjs-eclipse/milestones/0.8.0)

Please read [New and Noteworthy 0.8.0 of tern.java]( https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-0.8.0)

# Angular completion

## Object Literal

[ternjs](http://ternjs.net/) supports now completion for `Object Literal`. The angular tern plugin uses this feature for example for [Directive Definition Object](https://docs.angularjs.org/api/ng/service/$compile#directive-definition-object).

## Directive Definition Object

If you open completion inside [Directive Definition Object](https://docs.angularjs.org/api/ng/service/$compile#directive-definition-object), you will see properties of this object literal like `restrict`, `controller`, `templateUrl` : 

![JSAngularCompletionObjectLiteralForDirective](images/0.8.0/JSAngularCompletionObjectLiteralForDirective.png)

## Route Object

If you open completion inside [Route Object](https://docs.angularjs.org/api/ngRoute/provider/$routeProvider#when), you will see properties of this object literal like `controller`, `templateUrl` :

![JSAngularCompletionObjectLiteralForRouteObject](images/0.8.0/JSAngularCompletionObjectLiteralForRouteObject.png) 

## Jasmine & Protractor support

# Jasmine support

Add [Jasmine](http://jasmine.github.io/) support: 

![Jasmine describe Completion Apply](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_JasmineExpectCompletion.png)

For more information, please read [Jasmine support](https://github.com/angelozerr/tern.java/wiki/Tern-&-Jasmine-support)

## Protractor support

Add [Protractor](http://angular.github.io/protractor/#/) support: 
 
![Protractor By Completion](https://github.com/angelozerr/tern.java/wiki/images/EclipseIDE_ProtractorByCompletion.png)

For more information, please read [Protractor support](https://github.com/angelozerr/tern.java/wiki/Tern-&-Protractor-support)