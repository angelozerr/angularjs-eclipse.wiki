Here's a list of the most noteworthy things in the AngularJS Eclipse 0.6.0 release which will be available for download on ?. You can see [issues for 0.6.0](https://github.com/angelozerr/angularjs-eclipse/issues?q=milestone%3A0.6.0)

Please read [New and Noteworthy 0.6.0 of tern.java]( https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-0.6.0)

# PHP Features

0.6.0 provides **AngularJS support for PHP (PDT)**. To use this support, you must : 

 * [install PDT.](https://wiki.eclipse.org/PDT/Installation).
 * [install AngularJS Eclipse](Installation-Update-Site) and the **AngularJS support for PHP (PDT)** :

![AngularJS support for PHP](images/0.6.0/AngularJSSupportForPHPInstallation.png)  
 
## Angular Highlighting

AngularJS Eclipse supports highlighting inside [PDT](https://www.eclipse.org/pdt/) PHP Editor for Angular expression and directive like HTML editor : 
 
![PHP Angular Highlighting](images/0.6.0/PHPAngularHighlighting.png)

To manage that it uses **org.eclipse.wst.sse.ui.semanticHighlighting** extension point. Here the extension point which manages directive highlight : 

	 <extension
	       point="org.eclipse.wst.sse.ui.semanticHighlighting">
	    <highlighting
	          class="org.eclipse.angularjs.ui.style.DirectiveSemanticHighlighting"
	          target="org.eclipse.php.core.phpsource"
	          styleStringKey="directiveName">
	    </highlighting>
	 </extension>

## Angular Completion

Like HTML, JSP editor, you benefit with Angular completion : 

![Angular Completion for PHP](images/0.6.0/AngularCompletionForPHP.png)  

## Angular Hover

Like HTML, JSP editor, you benefit with Angular text hover : 

![AngularJS Hover for PHP](images/0.6.0/AngularHoverForPHP.png)  

## Angular Hyperlink

Like HTML, JSP editor, you benefit with Angular hyperlink : 

![AngularJS Hyperlink for PHP](images/0.6.0/AngularHyperlinkForPHP.png) 

## Angular Validation

TODO implement that.

# WTP WebResources

WTP HTML editor doesn't provides completion, hyperlink, hover, validation for CSS class names (*/@class), Ids (*/@id), images (img/@src), script (script/@src), styles link (link/@href). That's why [WTP WebResources](https://github.com/angelozerr/eclipse-wtp-webresources) was created and I hope one day WTP Team will accept it.

AngularJS Eclipse update site gives you the capability to install [WTP WebResources](https://github.com/angelozerr/eclipse-wtp-webresources)  : 

![AngularJS Hyperlink for PHP](images/0.6.0/WTP-HTML-CSS.png)

## Completion for CSS Class name

Provides completion for WTP HTML editor for CSS className : 

![Class completion](https://github.com/angelozerr/eclipse-wtp-htmlcss/wiki/images/ClassCompletion.png)

## Hyperlink for CSS Class name

Provides hyperlink for WTP HTML editor for CSS className : 

![Class hyperlink](https://github.com/angelozerr/eclipse-wtp-htmlcss/wiki/images/ClassHyperlink.png)

## Hover for CSS Class name

Provides text hover for WTP HTML editor for CSS className : 

![Class hover](https://github.com/angelozerr/eclipse-wtp-htmlcss/wiki/images/ClassHover.png)