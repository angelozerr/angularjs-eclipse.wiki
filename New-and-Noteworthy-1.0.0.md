Here's a list of the most noteworthy things in the 1.0.0 release which release which is available for download since 09/01/2015. You can see [issues for 1.0.0](https://github.com/angelozerr/angularjs-eclipse/milestones/1.0.0)

Please read [New and Noteworthy 1.0.0 of tern.java]( https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-1.0.0)

# Module Dependencies

`Module` Dependencies was improved : 

## Completion

![](images/JSAngularCompletionModuleDeps.png)

## Hyperlink

![](images/JSAngularHyperlinkModuleDeps.png)

# templateUrl

Support for `templateUrl` is now available for `directive` and `$routeProvider`.

## baseURL

Before using `templateUrl` support, you must configure `baseURL` option for `templateUrl`. `baseURL` is the root of your web application (eg: folder which contains your `index.html` for instance):

![](images/JSAngularTemplateUrlProject.png)

To configure `baseURL` option, go at your project properties and `Tern / Modules`, check AngularJS and go at `Options` tab:

![](images/JSAngularTemplateUrlBaseURL.png)

## Completion

After configuring `baseURL`, you can benefit with completion for `templateUrl`:

![](images/JSAngularTemplateUrlCompletion.png)

## Hyperlink

After configuring `baseURL`, you can benefit with hyperlink for `templateUrl`:

![](images/JSAngularTemplateUrlHyperlink.png)

# Dependency Annotation

[Dependency Annotation](https://docs.angularjs.org/guide/di#dependency-annotation) support was improved. It works with [Inline Array Annotation](https://docs.angularjs.org/guide/di#inline-array-annotation) and [Implicit Annotation](https://docs.angularjs.org/guide/di#implicit-annotation) both.

## Completion

Completion for [Inline Array Annotation](https://docs.angularjs.org/guide/di#inline-array-annotation) is available for ng and custom module:

![](images/JSAngularDependencyArrayCompletion.png)

Please note that completion works only if you are inside a string parameter.

Completion for [Implicit Annotation](https://docs.angularjs.org/guide/di#implicit-annotation) is available for ng and custom module:

![](images/JSAngularDependencyImplicitCompletion.png)

Please note that completion works only if you type one character.

## Hyperlink

Completion for [Inline Array Annotation](https://docs.angularjs.org/guide/di#inline-array-annotation) is available custom module:

![](images/JSAngularDependencyArrayHyperlink.png)