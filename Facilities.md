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
Fmt also works well with stl containers:

```cpp
#include <VMUtils/fmt.hpp>

vector<int>                     // `array<int>` or `int []` also works
  a = { 1, 2, 3 };
println( "{}", a );             // [1, 2, 3]

map<string, int>                // `unordered_map<string, int>` also works
  b = {{"a": 1}, {"b": 2}};
println( "{}", b );             // {a: 1, b: 2}

tuple<int, vector<string>>      // pair<int, vector<string>>
  c = {1, {"a", "b", "c"}};
println( "{}", c );             // (1, [a, b, c])
```

You may also use operator `""_fmt` for the same purpose. Fmt style can be controlled using a markup language, see [std::fmt](https://doc.rust-lang.org/std/fmt/) for details.

```cpp
TEST( test_fmt, test_fmt_spec_and_proxy )                                                                                                                                                     
{                                                                                                                                                                                             
    // align                                                                                                                                                                                  
    EXPECT_EQ( "{x<8}"_fmt( 15 ), "15xxxxxx" );                                                                                                                                               
    EXPECT_EQ( "{x>8}"_fmt( 15 ), "xxxxxx15" );                                                                                                                                               
    EXPECT_EQ( "{x<4}"_fmt( 15000000 ), "15000000" );                                                                                                                                         
    EXPECT_EQ( "{x<8}"_fmt( -1.56 ), "-1.56xxx" );                                                                                                                                            
    EXPECT_EQ( "{x>8}"_fmt( -1.56 ), "xxx-1.56" );                                                                                                                                            
    EXPECT_EQ( "{x<4}"_fmt( -1.56456 ), "-1.56456" );                                                                                                                                         
    // sign                                                                                                                                                                                   
    EXPECT_EQ( "{+} {+} {+} {+}"_fmt( 1.88, -1.88, 1, -1 ), "+1.88 -1.88 +1 -1" );                                                                                                            
    // int                                                                                                                                                                                    
    EXPECT_EQ( "{#X}"_fmt( 15 ), "0xF" );                                                                                                                                                     
    EXPECT_EQ( "{#x}"_fmt( 15 ), "0xf" );                                                                                                                                                     
    EXPECT_EQ( "{#o}"_fmt( 15 ), "0o17" );                                                                                                                                                    
    EXPECT_EQ( "{#b}"_fmt( 15 ), "0b0000000000000000000000000000000000000000000000000000000000001111" );                                                                                      
    // fp                                                                                                                                                                                     
    EXPECT_EQ( "{.2}"_fmt( 2.34567 ), "2.35" );                                                                                                                                               
    EXPECT_EQ( "{.12}"_fmt( 2.34567 ), "2.345670000000" );                                                                                                                                    
    // prec for `ostream<<`able type                                                                                                                                                          
    EXPECT_EQ( "{<.6}"_fmt( "qwertyuiop" ), "qwerty" );                                                                                                                                       
    EXPECT_EQ( "{>.6}"_fmt( "qwertyuiop" ), "tyuiop" );                                                                                                                                       
}                                                                                                                                                                                             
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
  auto _ = vm::make_bomb([&]{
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


// Define your own allocator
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
		delete []ptr;
	}
};

// Define an interface based IEverything
struct A:vm::IEverything
{
	virtual void Foo() = 0;
};

// Actual implementation
class AImpl:public vm::EverythingBase<A>
{
	int a = 0;
public:
	AImpl(vm::IRefCnt * cnt,int a):vm::EverythingBase<A>(cnt),a(a)  // The first parameter of the ctor must be IRefCnt*
	{
		
	}
	void Foo() override
	{
		std::cout << a <<" "<<"Oops\n";
	}
};

int main()
{
        
        // Intrusive smart pointer allow you to pass the raw pointer directly between function calls and construct 
        // multi Ref<T> by only one raw pointer without momery problem. At any time, if you want to keep the resource 
        // referenced by the pointer, just make a Ref<T> to add the reference count.
        auto p = VM_NEW<AImpl>(1);
	vm::Ref<A> a = p;
	vm::Ref<A> b(p);
	vm::Ref<A> c(a);
        vm::Ref<A> d(c.Get());

	MyAllocator myAlloc;
	vm::Ref<A> e = VM_NEW<MyAllocator,AImpl>(&myAlloc,1);
	
	return 0;
}
```

## Json

`vm::json` provides the functionality to bind json schema to C++ struct. You may refer to `test_json_binding.cc` for further usage.

```cpp
#include <VMUtils/json_binding.hpp>

struct A : vm::json::Serializable<A>
{
  VM_JSON_FIELD( int, a ) = 1;
  VM_JSON_FIELD( string, b );
  VM_JSON_FIELD( vector<double>, c ) = {};
};

TEST( test_json_binding, test_json_simple )
{
  {
    std::istringstream is( R"(
      {
        "a": 10,
        "b": "asd",
        "c": [1.0, 2.0, 3.0]
      }
    )" );
    A a;
    is >> a;
    ASSERT_EQ( a.a, 10 );
    ASSERT_EQ( a.b, "asd" );
    ASSERT_EQ( a.c, ( vector<double>{ 1., 2., 3. } ) );

    vm::json::Writer writer;
    ASSERT_EQ( writer.write( a ), R"({"a":10,"b":"asd","c":[1,2,3]})" );
    writer
      .set_pretty( true )
      .set_indent( 2 )
      .set_current_indent( 0 );
    ASSERT_EQ( writer.write( a ),
R"({
  "a": 10,
  "b": "asd",
  "c": [
    1,
    2,
    3
  ]
})"
    );
  }
}
```

