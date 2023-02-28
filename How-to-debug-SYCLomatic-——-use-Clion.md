### Step 1: make sure the C and C++ Compiler are GCC and G++.

![image](https://user-images.githubusercontent.com/25078986/196679384-16c31f9e-0f29-45e5-940d-29746fa7dbd8.png)

### Step 2: use Ninja as the Generator and input the CMake options just the same as command line.

![image](https://user-images.githubusercontent.com/25078986/196680113-0c080ad0-9536-4f78-8fd5-1a26118e5f51.png)

CMake options: `-G Ninja -DCMAKE_INSTALL_PREFIX=/home/tangjiajun/sdb/syclomatic_home/clion-build -DLLVM_ENABLE_PROJECTS="clang" -DLLVM_TARGETS_TO_BUILD="X86;NVPTX" /home/tangjiajun/sdb/syclomatic_home/SYCLomatic/llvm`.

### Step 3: Edit Debug Configuration, choose the Target of install-c2s and Excutable of c2s.

![image](https://user-images.githubusercontent.com/25078986/196681181-9ff5e61d-c816-474e-a97d-4c5d5c709729.png)

Program arguments: `--no-incremental-migration --out-root=/home/tangjiajun/sdb/syclomatic_home/test /home/tangjiajun/sdb/syclomatic_home/test/test.cu`.

### More: you can debug clang with this Debug Configuration.

![image](https://user-images.githubusercontent.com/25078986/196682019-97398d82-550e-46c6-b7e4-2e6622681987.png)

