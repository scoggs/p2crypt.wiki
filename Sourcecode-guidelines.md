## All developers should follow the same guidelines to make code easier to read.

Please take a look at the [.Net Framework Guidelines](https://msdn.microsoft.com/en-us/library/ms229042(v=vs.110).aspx).

One exception is we prefix private member variables with _ ("underscore").
E.g. "private int _foo;"

We also use NArrange to format the sourcecode.

Currently you have to manually execute NArrange to organize the code (but it will be added as some sort of pre-commit hook/pre-build hook soon).

Currently:

1. In Visual Studio select "Tools->External tools"
2. Add a new tool and name it "NArrange" or similar
3. Select the "**%repo%**\ThirdParty\Tools\NArrange\arrange sourcecode.cmd" as the command
4. Set "$(SolutionDir)" as the initial directory
5. Check "Use output window"

You can now execute NArrange by pressing "Tools->NArrange"

To add keyboard command:

1. Go to Tools->Options->Environment->Keyboard
2. Find the Tools.ExternalCommand1 entry (note that Visual studio by default adds some external commands, so NArrange may be first, second, third, etc,.. To see which number your command is, open the Tools->External commands window and see the list of tools)
3. Set a shortcut (e.g. Ctrl + N, Ctrl + A)