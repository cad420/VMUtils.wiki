Welcome to the VMUtils wiki!

Module installation:

```cmake
# install build scripts
find_package(Git)
execute_process(COMMAND ${GIT_EXECUTABLE} submodule update --init --recursive)
# install external modules
include(scripts/external.cmake)
vm_external_module(
  GIT_REPOSITORY https://github.com/cad420/VMUtils
  GIT_TAG        master
)
```

Add target dependency

```cmake
add_executable(my_executable)
vm_target_dependency(my_executable VMUtils PRIVATE)

add_library(my_library)
vm_target_dependency(my_library VMUtils PUBLIC)
```

See [Facilities](https://github.com/cad420/VMUtils/wiki/Facilities) for usage.