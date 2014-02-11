# Native Directive

## Completions

### Completion for directive name

Completion for directive name : 

![Completion for directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionDirectiveAttrName.png)

You can [configure directives syntax](https://github.com/angelozerr/angularjs-eclipse/wiki/Angular-Configuration#wiki-customize-directives-syntax) in order to that completion shows you the well directive names (ng-*, ng_*, etc).

### Completion by tags

Some directive supports only some HTML elements. For instance ngModel can be used only for 'inpu' HTML element. The completion shows ngModel only for 'input' element.

### Completion by restrict

Angular defines 4 restricts : 

 * A : the directive is available for attribute.
 * C : the directive is available for class attribute value.
 * E : the directive is available for element.
 * M : the directive is available for comment.

AngularJS Eclipse supports AE for the moment.

### Completion for directive parameter

Some directive have parameters. A good sample is the ngPluralize directive which has required parameters like count, when and optional offset parameter. 

# Hover 

![Hover for directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHoverDirectiveAttrName.png)

# Custom Directive

## Completions

Completion for custom directive name : 

![Completion for custom directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularCompletionCustomDirectiveAttrName.png)

## Hyperlink

Hyperlink for custom directive name : 

![Hyperlink for custom directive name](https://github.com/angelozerr/angularjs-eclipse/wiki/images/HTMLAngularHyperlinkCustomDirectiveAttrName.png)