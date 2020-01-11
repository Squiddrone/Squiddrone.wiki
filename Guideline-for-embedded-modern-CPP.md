* Exceptions are not allowed (Executable compiles with -fno-exceptions).
* Fixed sized array-like containers should be std::array instead if std::vector, because it is stack allocated.
* When using the heap, be mindful of heap fragmentation.
* Keep RTTI to a minimum.
* Prefer compile-time to run-time
