# Smart pointer over reference
Storing a reference to another class in order to implement a composition relation is a potential vulnerability.
```c++
class BadExample {
private:
  OtherClass &reference;
}
```
If the source, the reference refers to is no longer in scope, it gets deallocated and can lead to undefined behaviour when you use it in your composite class.
Either have managed(smart) pointer to a class or a have a copy of it, if that is applicable. Smart pointer is preferred, because of the low amount of memory of the MCU.