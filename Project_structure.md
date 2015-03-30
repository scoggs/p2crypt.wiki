# Project structure

This document gives an overview for adding projects.

When adding a new feature, please create a new branch (create a new one).
Once done, create a pull request to have it merged into master, please note that unit testing is mandatory for new features. **TODO: coverage requirements?**

## Sourcecode

All source code is to reside in the "src" folder. All solution files will also be placed directly into "src".

When adding a new module, nest it two folders deep.

Example:

If you add a module "Crypto", then place it into "src\Cryto\Crypto\Crypto.csproj" (you can achive this by selecting "src\Crypto" as the destination path in Visual Studio and then naming the project "Crypto").

Additionally, add your unit test project as "src\Crypto\Crypto.Tests\Crypto.Tests.csproj" (again, select "src\Crypto" as the destination path and name your project "Cryto.Tests" to achieve this).

## Build output

All projects should build to the central location "bin" next to the "src" folder.

To achieve this, you must edit your newly created project:
* Double click on its "Properties" node
* In the dialog select "Build" tab
* Note the "Configuration" at the very top of the page
* Change output path to relative location "..\\..\\..\\bin\\Debug" for configuration "Debug" (and "..\\..\\..\\bin\\Release" for configuration "Release")
