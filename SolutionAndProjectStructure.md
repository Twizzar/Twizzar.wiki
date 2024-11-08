# Solution and Project Structure

## Root Folder Structure

In the root folder, you'll find the following subfolders:

### Documentation

Contains UML Diagrams for understanding the architecture.

### Requirements

AcceptanceCriteria Solution, which is a test environment for testing Twizzar. It includes unit tests for the Acceptance Criteria and a UI Playground Project to test the VsAddin.

### Source

Contains the source code for Twizzar.

### Tools

Contains a script that removes all bin, obj, and lock files. This can be useful when Visual Studio or MSBuild produces strange errors, such as ILRepack being unable to find certain types.

## Source Folder Structure

The Source folder contains the following important files and subfolders:

```txt
Source/
├── BuildScripts/
│   └── CI/                  # Contains scripts for CI/CD
├── Design/                  # Code for the VsAddin and the Analyzer
│   └── Analyzer/            # Code for the Analyzer
├── Runtime/                 # Code for the API
├── SharedKernel/            # Code shared between Design and Runtime
├── .editorconfig            # EditorConfig file with C# settings for all projects
├── Directory.Build.props    # Project settings for all projects or some projects conditioned by their names
├── EULA_Twizzar-Library.md  # EULA used by the NuGet packages
├── GeneralRules.ruleset     # Rulesets used for the project (inherited from the old project, use .editorconfig instead)
├── Twizzar.sln              # The solution file
├── Twizzar.sln.DotSettings  # Settings for ReSharper
└── TwizzarLogo128.png       # Twizzar logo used by the NuGet packages and the marketplace add-in
```