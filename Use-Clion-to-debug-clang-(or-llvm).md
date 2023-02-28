### Step 1: Create a folder named `llvm_home`, then clone `llvm` and create new folders named `clion-build` (to put the build progress files) in it. The file tree maybe like this:.
```
llvm_home
|-- clion-build
|-- llvm
```

### Step 2: Make sure the `C` and `C++` Compiler are `GCC` and `G++`, and use `lldb` as the debugger to be faster.

<img width="628" alt="image" src="https://user-images.githubusercontent.com/25078986/221829588-8325f734-da93-4fda-bb31-6767ed44742f.png">

### Step 3: Use `Ninja` as the `Generator` and input the `CMake` options as following.

<img width="624" alt="image" src="https://user-images.githubusercontent.com/25078986/221829850-a1bbad8a-e676-49ea-9deb-0d12e864fcab.png">

`CMake` options: `-G Ninja -DLLVM_ENABLE_PROJECTS="clang" -DLLVM_TARGETS_TO_BUILD="X86;NVPTX" /mnt/hdd/tangjiajun/syclomatic_home/SYCLomatic/llvm`.

### Step 4: Edit Debug Configuration to debug `clang` frontend.

<img width="531" alt="image" src="https://user-images.githubusercontent.com/25078986/221831249-a0ad9400-6f42-46bf-830f-60377aa4f4a7.png">

### Step 5: Edit Debug Configuration to debug `llvm` pass.

<img width="531" alt="image" src="https://user-images.githubusercontent.com/25078986/221831403-2f11eee0-6a0e-47de-bf5f-b5d75745c943.png">

