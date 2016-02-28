### IntelliSense

One sample; `Package Intellisense`
- https://github.com/madskristensen/JSON-Intellisense/tree/master/src
- download https://visualstudiogallery.msdn.microsoft.com/65748cdb-4087-497e-a394-2e3449c8e61e

Another blog; 
- http://blog.robertgreyling.com/2010/05/sparksense-getting-started-wheres.html

VisualStudio.com tutorial
- https://www.visualstudio.com/en-us/integrate/ide/extensions/overview

Hello World tutorial
- https://www.visualstudio.com/integrate/ide/extensions/hello_world

##### Adding extension
- http://stackoverflow.com/questions/15657525/extending-vs2012-javascript-intellisense-with-custom-icompletionsourceprovider
```
The reason your extension isn't getting composed is you haven't added it as MEF component to in your .vsixmanifest. To add it,

1. open the .vsixmanifest designer by double clicking the file in your solution explorer.
2. click asserts
3. click "new" on the right-hand-side
4. choose "Microsoft.VisualStudio.MefComponent" as the type
5. choose "project in current solution
6. choose your extension project
```

##### Sample, Walkthrough: Displaying QuickInfo Tooltips

- https://msdn.microsoft.com/en-us/library/ee197646.aspx
