What I learned in my struggles to get the client-side library up:

 * [Browserify vs Webpack](https://medium.freecodecamp.org/browserify-vs-webpack-b3d7ca08a0a9)
 * [Authoring a library with Webpack](https://webpack.js.org/guides/author-libraries/)
 * This was the biggest for me:  In order to make modules available/callable in the library, _you need to export them_.  For example, this is how you make the widgets available (this is in the `examples/example-library/src/index.ts` file):
    ```typescript
    export {
      BoxPanel, CommandPalette, ContextMenu, DockPanel, Menu, MenuBar, Widget
    } from '@phosphor/widgets';
    ```
   Within the console, you can then access the widget via `phosphorjs.DockPanel`, for example.
 * Phosphor uses Node.js, Typescript and Webpack
 * Webpack creates a dependency tree of modules.  The resulting script uses an [anonymous self-invoking function](https://www.w3schools.com/js/js_function_definition.asp), where the argument is an array of the modules.  The code is then loaded by a recursive series of module inclusions as it walks through the dependency tree.
 * Useful issue on creating examples [here](https://github.com/phosphorjs/phosphor/issues/128)
 * The examples are, at this point in time, not on the [phosphorjs](http://phosphorjs.github.io/) website.  You can access the dockpanel example [here](http://phosphorjs.github.io/examples/dockpanel/index.html).  Note however that if you followed the instructions in the README with no issues, then you will have three built examples:  `example-dockpanel`, `example-datagrid`, and `example-library`.  The built `example-dockpanel` *is not the same as* the linked example above on the website.  The built one illustrates more functionality, for example menus and panels.

# Different widgets and JupyterLab

The following image is a nice example of how JupyterLab uses the existing widgets in PhosphorJS.
![JupyterLab Widget Layout](https://files.gitter.im/phosphorjs/phosphor/H65q/Capture.PNG)