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

using namespace my_module;
MyStruct a;       // Ok, exported symbol `MyStruct`
MyStructImpl b;   // Err, internal symbol `MyStructImpl`
```

## Concepts

* NoCopy: This class can't be copied.
* NoMove: This class can't be moved.
* NoHeap: This class can't be 'new'ed.
* Dynamic: Declare virtual dtor.

```cpp
#include <VMUtils/concepts.hpp>

using namespace vm;

struct A: NoCopy, NoMove, NoHeap, Dynamic
{};
```

## Traits

...

## Fmt

Use Python/Rust's string format method:

```cpp
#include <VMUtils/fmt.hpp>

string file_name = "a.jpg";
auto str = vm::fmt("Error: {} not found.", file_name);   // "Error: a.jpg not found."
```

## Log

...

## Bomb

Trigger a cleanup function in Bomb's dtor, similar with Golang's `defer` keyword.

```cpp
#include <VMUtils/bomb.hpp>

void dont_know_throw_or_not() {
  if (rand() & 1) { throw "fuck, I threw..."; }
}

void f() {
  vm::Bomb _([&]{
    // some MUST-DO cleanups for f()
  });
  dont_know_throw_or_not();
}

int main() {
  try {
    f();
  } catch (...) {
  }
}
```

## Timer

```cpp
#include <VMUtils/timer.hpp>

vm::Timer t;
t.start();
t.stop();
std::cout << t.duration().ms() << std::endl;   // xx.xxx(ms)
```

```cpp
#include <VMUtils/timer.hpp>

vm::Timer t;
t.start();
std::cout << t.elapsed().us() << std::endl;    // xx.xxx(us)
std::cout << t.elapsed().us() << std::endl;    // xx.xxx(us)
```

```cpp
#include <VMUtils/timer.hpp>

{
  vm::Timer::Scoped _([&](auto dt) {
    std::cout << dt.s() << std::endl;     // xx.xxx(s)
  });
  // some heavy work
}
```

## Ref

```cpp
#include <iostream>
#include <VMUtils/ref.hpp>  // Ref
#include <VMUtils/ieverything.hpp> // IEverything
#include <VMUtils/vmnew.hpp> // VM_NEW

struct MyAllocator:vm::IAllocator
{
	void * Alloc(size_t size) override
	{
		std::cout << "MyAlloc\n";
		return new uint8_t[size];
	}
	void Free(void* ptr) override
	{
		std::cout << "My delete\n";
		delete ptr;
	}
};


struct A:vm::IEverything
{
	virtual void Foo() = 0;
};

class AImpl:public vm::EverythingBase<A>
{
	int a = 0;
public:
	AImpl(vm::IRefCnt * cnt,int a):vm::EverythingBase<A>(cnt),a(a)
	{
		
	}
	void Foo() override
	{
		std::cout << a <<" "<<"Oops\n";
	}
};

int main()
{
	auto p = VM_NEW<AImpl>(1);
	vm::Ref<A> a = VM_NEW<AImpl>(1);
	vm::Ref<A> b(a);
	vm::Ref<A> c(a.Get());

	MyAllocator myAlloc;
	vm::Ref<A> d = VM_NEW<MyAllocator,AImpl>(&myAlloc,1);
	
	return 0;
}
```


