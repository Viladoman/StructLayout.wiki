Struct Layout uses llvm and clang libtooling to parse the C++ files and extract the requested memory layouts. This means that the C# VSIX extension uses an external application that will need to be compiled first. 

## Generate the LayoutParser.dll

### Download llvm-project
First step would be to get the [llvm-project with clang](https://github.com/llvm/llvm-project/releases). 

For simplicity, it is recommended to place the llvm project in the `<github-root>/llvm-project` folder. (this is where the layout parser project will seek the includes and libraries).

There is more detailed information on how to set it up at the [Getting Started with Clang](https://clang.llvm.org/get_started.html) page. The command line that needs to be run inside the `llvm-project` folder is:

```
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Visual Studio 16 2019" -A x64 -Thost=x64 ..\llvm
```

### Build LayoutParser executable
Open the LayoutParser solution found at *LayoutParser/LayoutParser.sln* and build on *Release*. 

## Generate the VSIX 
Open and build the solution found at *StructLayout/StructLayout.sln*.
This will automatically pull the LayoutParser.exe from the previously generated output path. 
There are also sample projects for testing at [TestProjects/](https://github.com/Viladoman/StructLayout/tree/main/TestProjects).
