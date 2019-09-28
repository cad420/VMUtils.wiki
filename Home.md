Welcome to the VMUtils wiki!

```bash
git submodule add https://github.com/cad420/VMUtils.git external/VMUtils
```

```cmake
find_package(Git QUIET)                                                                                                                                                                       
execute_process(                                                                                                                                                                              
  COMMAND ${GIT_EXECUTABLE} submodule update --init --recursive                                                                                                                               
  WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}                                                                                                                                               
  RESULT_VARIABLE GIT_SUBMOD_RESULT                                                                                                                                                           
) 
```

然后别的自己弄一弄就好了。

See [Facilities](https://github.com/cad420/VMUtils/wiki/Facilities) for usage.