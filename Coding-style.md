# Pointers and references

* Never use raw pointers for owned data. Use a data member, unique_ptr or shared_ptr for owned stuff (in that order of preference).
  * All shared pointers should have a documented reason why a unique_ptr isn't good enough.
* Use references when it can't be null or raw pointers when it can be zero.
* Document any lifetime assumptions beyond the default.
  * Function Arguments: Pointee will stay valid until end of function.
  * Constructor Arguments: Pointee will stay valid until destruction of class.
  * Arguments of type std::function<> have no default and should always have documentation about their lifetime. There is just too much chance of mixing [=] with [&] that we should not do it.

# Const and multithreading

* Use const whenever it makes sense. In particular mark functions and arguments as const.
* Const references avoid copies. Use them.
* Const does not imply safe to multi-tread.
* Whenever a function/class is designed to be used multi-threaded. Add in a comment.
  * Explain what guarantees are made.
  * Explain why they are being made. E.g. a producer and consumer thread.
  * Explain how these guarantees are made. E.g. lock-free operations on a given variable or using an std mutex.
* All globals should have atomic operations or be thread-local. Atomic operations does not mean it has to be an std::atomic but rather that it is data-race free.
* No global may depend on the state of another global.

# unittests

* All techniques should have a unittest.
  * Include some values that aren't changed.
  * You don't have to include puzzle contradictions.
* Unittests should test reasonable cases.
* Codepaths beyond reasonable preconditions and/or invariants do not have to be tested.
  * Preconditions should be documented and checked with an assert.

# Cross-compiler compatibility

* The code should compile under visual studio 2017.
* The code should use no windows, microsoft or visual studio specific features.
* The code should follow the c++ standard as closely as possible.
  * Any warning/error of any (c++ standard compatible) compiler should be fixed. If you don't want to do it yourself, please make a ticket.
  * The exception are warnings/errors caused by lack of support of a standarized feature.

# Features

Don't use a c++ feature just because you can.

* Lamba's should be short. If this is impossible, use a function.
* Auto's are not ok when initializing variables. E.g. "auto i = 3;" should instead be "int i = 3;"
