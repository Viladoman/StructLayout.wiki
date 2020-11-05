# Struct Layout Configurations

This is the help section to setup the Extension options. The options window can be opened from the Extensions tab or at the bottom left of the Struct Layout Tool window: 
![Extensions](https://github.com/Viladoman/StructLayout/wiki/data/OptionsLocationA.png?raw=true)
![Extensions](https://github.com/Viladoman/StructLayout/wiki/data/OptionsLocationB.png?raw=true)

The options will be stored in a file called *StructLayoutSettings.json* next to the solution file.

| Property                      | Description                                                                                                 | Macros |
|-------------------------------|-------------------------------------------------------------------------------------------------------------|--------|
| Automatic Extraction          | If true, it will try to extract from the current solution the architecture, include paths, preprocessor definitions... |No|
| Extra Preprocessor Defintions | Additional preprocessor definitions on top of the auto extracted form the project configuration.|Yes|
| Extra Include Dirs            | Additional include directories on top of the auto extracted form the project configuration. |Yes|
| Extra Force Includes          | Additional files to force include on top of the auto extracted form the project configuration. |Yes|
| Extra Parser Args             | Additional command line arguments passed in to the clang parser. |Yes|
| Enable Warnings               | If true, the clang parser will output the warnings found. |No|

Some fields accept macros in the form *$(MACRO)*. The valid macros will depend on the nature of the solution, check below for allowed macros.

## Projects

### Visual Studio Projects

For Visual Studio Projects the Automatic Extraction extracts: 
- Active Project: 

**Macros available**: All MSBuild macros.

### CMake Projects

CMake auto detection is still [work in progress](https://github.com/Viladoman/StructLayout/projects/3#card-48491709). Feel free to join the discussion. 

At the moment this behaves exactly like the [Manual]() mode;

### Unreal Engine 4 

When dealing with UE4 projects you also have the following extra macros available: 

//insert table here. 

### Manual

//available macros table
