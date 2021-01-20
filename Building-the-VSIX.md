Struct Layout uses llvm and clang libtooling to parse the C++ files and extract the requested memory layouts. This means that the C# VSIX extension uses an unmanaged DLL that we will need to compile first. If there is only interest in modifying the VSIX itself, an already built Dll can be found in the [releases](https://github.com/Viladoman/StructLayout/releases).

## Generate the LayoutParser.dll

### Download llvm-project
First step would be to get the llvm-project with clang. 

For simplicity, it is recommended to place the llvm project in the `<github-root>/llvm-project` folder. (this is where the layout parser project will seek the includes and libraries).

There is more detailed information on how to set it up at the [Getting Started with Clang](https://clang.llvm.org/get_started.html) page. The command line that needs to be run inside the `llvm-project` folder is:

```
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Visual Studio 16 2019" -A Win32 -Thost=x64 ..\llvm
```

**Important:** Because Visual Studio operates on 32 bits, it is important to generate the llvm projects for 32 bits or the dll won't be compatible.

### Modify 
In order to be able to retrieve the stdout/stderr from llvm, one little modification has been made to **llvm::raw_fd_ostream**. 
The modifications are the following:

**raw_ostream.h:**
```
line 431:
  typedef void (*TCustomConsole)(StringRef);
  TCustomConsole customConsole = nullptr;
line 496: 
  void SetCustomConsole(TCustomConsole console){ customConsole = console; }
```

**raw_ostream.cpp:**
```
line 742:
  if (customConsole)
  {
      customConsole(StringRef(Ptr, Size));
      return;
  }
```

Local copies for reference can be found at the *ClangMods* folder.

### Build LayoutParser.dll
Open the LayoutParser solution found at *LayoutParser/LayoutParser.sln* and build on *x86|Release*. This will already copy the generated dll to the StructLayout VSIX folder. 

## Generate the VSIX 
Open and build the solution found at *StructLayout/StructLayout.sln*.
There are also sample projects for testing at [TestProjects/](https://github.com/Viladoman/StructLayout/tree/main/TestProjects).
