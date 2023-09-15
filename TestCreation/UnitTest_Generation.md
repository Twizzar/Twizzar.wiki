[Documentation](./_Documentation.md) \ [Unit Test generation](./UnitTest_Generation.md)

# Unit Test generation

Twizzar automatically creates a unit test for the current member, by either using the Shortcut (<kbd>CTRL</kbd>+<kbd>ALT</kbd>+<kbd>N</kbd>, <kbd>CTRL</kbd>+<kbd>ALT</kbd>+<kbd>N</kbd>) or context menu:

![Twizzar_CodeEditor_UnitTest_Generation.png](./images/Twizzar_CodeEditor_UnitTest_Generation.png)

Based on the [mapping](./Mapping.md#mapping) and [template](./Templating.md#templating) a new project, a test class and a new test method for the member you want to test are created. Existing projects and test classes are going to be reused, if they match the [mapping](./Mapping.md#mapping). Nuget packages or usings may be updated during the creation process.
