> #### Feel free to copy & paste code below.

`VMUtils` provides following facilities:

## Modules

```cpp
#include <VMUtils/modules.hpp>

VM_BEGIN_MODULE(my_module)
struct MyStructImpl { };
VM_EXPORT {
  struct MyStruct : MyStructImpl
  {};
}
VM_END_MODULE()

int main() {
  using namespace my_module;
  MyStruct a;       // Ok, exported symbol `MyStruct`
  MyStructImpl b;   // Err, internal symbol `MyStructImpl`
}
```

