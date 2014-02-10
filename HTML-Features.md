# Syntax Coloring

Highlight AngularJS directive and EL:

![HTML Syntax Coloring](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularEditorSyntaxColoring.png)

# Directives management

Please read [HTML directives](https://github.com/angelozerr/angularjs-eclipse/wiki/HTML-Directives) for more features.

## Native Directive

### Completions

Completion for directive name : 

![Completion for directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionDirectiveAttrName.png)

### Hover 

![Hover for directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHoverDirectiveAttrName.png)

## Custom Directive

### Completions

Completion for custom directive name : 

![Completion for custom directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionCustomDirectiveAttrName.png)

### Hyperlink

Hyperlink for custom directive name : 

![Hyperlink for custom directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHyperlinkCustomDirectiveAttrName.png)

# Module management

For module management, you need to [configure tern server](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE-Node.js).

## Completions

Completion for modules (declared in an external JS) : 

![Completion for module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionModule.png)

## Hover 

![Hover for module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHoverModule.png)

## Hyperlink 

![Hyperlink for module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHyperlinkModule.png)

# Controller management

For controller management, you need to [configure tern server](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE-Node.js).

## Completions

Completion for controllers (declared in an external JS) : 

![Completion for module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionController.png)

## Hover 

![Hover for module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHoverController.png)

## Hyperlink 

![Hyperlink for module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHyperlinkController.png)

# Angular Expression management

For angular expression management, you need to [configure tern server](https://github.com/angelozerr/tern.java/wiki/Tern-Eclipse-IDE-Node.js).

## Completions

Completion for angular expression : 

![Completion for expression](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionExpressionFn.png)

# Typing

## Auto close EL

![Auto Close EL](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularAutoCloseEL1.png)

![Auto Close EL](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularAutoCloseEL2.png)

# Validation

Imagine you have this valid HTML Angular file (module and controller exists) : 

![Validation OK](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidationOK.png)

If you fill ng-app with bad module, you will see this validation error : 

![Validation error with module](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidationModuleNOK.png)

If you fill ng-app with existing module, but a controller which doesn't exists, you will see this validation error : 

![Validation error with controller](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularValidationControllerNOK.png)
