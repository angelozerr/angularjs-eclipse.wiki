# Protractor

AngularJS Eclipse provides a support for [Protractor](https://angular.github.io/protractor/#/):

 * **completion, hyperlink, validation, hover for protractor** inside the JavaScript Editor (see [Tern Protractor support](https://github.com/angelozerr/tern.java/wiki/Tern-&-Protractor-support)):
 
![Protractor Completion](images/ProtractorCompletion.png)

 * **run/debug** a JavaScript protractor config file: 

![Run As Protractor](images/ProtractorRunAs.png)

## Preferences

To run/debug protractor configuration file, you need to install it with with npm like explained [here](https://angular.github.io/protractor/#/).

AngularJS Eclipse searches the `lib/cli.js` from `protractor` npm module to execute protractor 

 * from your project inside `node_modules/protractor/lib/cli.js`
 * from the preferences (global configuration).

Before starting to run/debug your protractor configuration file, you must configure `Window / Preferences / AngularJS / Protractor`:

![Protractor Preferences](images/ProtractorPreferences.png)

## Launch

You can run/debug your protractor configuration file. At first you must convert your project to AngularJS Project in order to Run/Debug Protractor appears in the contextual menu. 

### Run

You can do `Run / Protractor`:

![Run As Protractor](images/ProtractorRunAs.png)

The result of protractor is displayed in the `Eclipse Console`.

### Debug

To debug a protractor configuration file, you must [install a JavaScript debugger](https://github.com/angelozerr/tern.java/wiki/Debugging-Tern.js-on-Node.js) and select in the Protractor Preferences the installed debugger. 

![Protractor debugger](images/ProtractorDebuggerPreferences.png)

After that you can do `Debug / Protractor`:

![Debug As Protractor](images/ProtractorDebugAs.png)

and you can debug your protractor configuration file in your JavaScript editor:

![Debug editor](images/ProtractorDebugEditor.png)





