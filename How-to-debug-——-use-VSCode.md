### Step 1: Download some necessary extensions.

![image](https://user-images.githubusercontent.com/25078986/196682524-ba2ffce0-84e6-451c-a194-a37dd2a58a4c.png)

### Step 2: Add “launch.json” and “tasks.json” in “.vscode” folder, create new folders named “vscode-build” (to put the build progress files).
```
syclomatic_home
|-- .vscode
   |-- launch.json
   |-- tasks.json
|-- c2s_install
|-- vscode-build
|-- SYCLomatic

```
launch.json:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "dpct",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/vscode-build/bin/c2s",
            "args": ["--out-root=${workspaceFolder}/test/out", "--no-incremental-migration", "${workspaceFolder}/test/test.cu", "--format-range=none"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "preLaunchTask": "install-dpct",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        },
        {
            "name": "dpct-pkg",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/vscode-build/bin/c2s",
            "args": ["--in-root=${workspaceFolder}/pkg_test", "--out-root=${workspaceFolder}/pkg_test/out", "--no-incremental-migration", "-p=${workspaceFolder}/pkg_test/build", "--format-range=none"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "preLaunchTask": "install-dpct",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        },
        {
            "name": "clang",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/vscode-build/bin/clang",
            "args": ["-Xclang", "-ast-dump", "-fsyntax-only", "${workspaceFolder}/test/test.cu", "-nocudalib"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "preLaunchTask": "install-clang",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```
tasks.json:
```
{
    "tasks": [
        {
            "type": "shell",
            "label": "cmake",
            "command": "cmake",
            "args": [
                "-G",
                "Ninja",
                "-DCMAKE_INSTALL_PREFIX=${workspaceFolder}/c2s_install",
                "-DCMAKE_BUILD_TYPE=Debug",
                "-DLLVM_ENABLE_PROJECTS=\"clang\"",
                "-DLLVM_TARGETS_TO_BUILD=\"X86;NVPTX\"",
                "${workspaceFolder}/SYCLomatic/llvm/"
            ],
            "options": {
                "cwd": "${workspaceFolder}/vscode-build"
            }
        },
        {
            "label": "install-dpct",
            "command": "ninja",
            "args": ["install-dpct"],
            "options": {
                "cwd": "${workspaceFolder}/vscode-build"
            },
            "dependsOn": ["cmake"]
        },
        {
            "label": "install-clang",
            "command": "ninja",
            "args": ["install-clang"],
            "options": {
                "cwd": "${workspaceFolder}/vscode-build"
            },
            "dependsOn": ["cmake"]
        }
    ],
    "version": "2.0.0"
}
```

### Step 3: Chose "CMake: Compile and Debug" and click the green “start” button to start debug.

![image](https://user-images.githubusercontent.com/25078986/196683173-94737351-dbbc-438d-b268-55f705c02e85.png)


