Topics
======

## Git
* [git](git)

## Basics
* "Hello World" - The structure of a C++ Program
    * [range based for loop](http://en.cppreference.com/w/cpp/language/range-for).
    * [namespaces](https://msdn.microsoft.com/en-us/library/5cb46ksf.aspx).
    * using
      * [Type Alias](http://en.cppreference.com/w/cpp/language/type_alias)
      * [Scoping from a namespace](http://en.cppreference.com/w/cpp/language/namespace)
      * [using-declaration](http://en.cppreference.com/w/cpp/language/using_declaration)
    * [Programming Fundamentals](fundamentals).
    * [Overview of C++11](https://herbsutter.com/elements-of-modern-c-style/)
* types
    * [fundamental types](http://en.cppreference.com/w/cpp/language/types).
    * [\<cstdint\>](http://en.cppreference.com/w/cpp/header/cstdint).
    * [enums](http://en.cppreference.com/w/cpp/language/enum) (scoped v. un-scoped).
    * [unions](http://en.cppreference.com/w/cpp/language/union).
    * [decltype and auto](http://stackoverflow.com/questions/6869888/the-relationship-between-auto-and-decltype)
    * literals
        * [Integer Literals](http://en.cppreference.com/w/cpp/language/integer_literal)
        * [Float Literals](http://en.cppreference.com/w/cpp/language/floating_literal)
        * [Character Literals](http://en.cppreference.com/w/cpp/language/character_literal)
        * [Character Escape Sequences](http://en.cppreference.com/w/cpp/language/escape)
        * [String Literals](http://en.cppreference.com/w/cpp/language/string_literal)
        * [nullptr](http://en.cppreference.com/w/cpp/language/nullptr) (C++11)
            * [Whats so great about nullptr](http://stackoverflow.com/questions/13816385/what-are-the-advantages-of-using-nullptr)
            * [A name for the null pointer: nullptr](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2431.pdf) This is the original proposal 
        * [User Defined Literals](http://en.cppreference.com/w/cpp/language/user_literal) (C++11)
    * Type Casting
        * [C++ style casts and safety](https://msdn.microsoft.com/en-us/library/hh279667.aspx).
        * [Cast the caution](http://www.embedded.com/electronics-blogs/programming-pointers/4025695/Cast-with-caution).
    * [const, reference, pointer types](types-const-reference-pointers).
      * [References](http://yosefk.com/c++fqa/ref.html)
      * [References vs. Pointers](http://www.embedded.com/electronics-blogs/programming-pointers/4023307/References-vs-Pointers)
      * [Introduction to References](http://www.embedded.com/electronics-blogs/programming-pointers/4024641/An-Introduction-to-References)
      * [References and const](http://www.embedded.com/electronics-blogs/programming-pointers/4023290/References-and-const)
    * constexpr
    * run-time sized arrays C++14
    * [always use auto](https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/)
    * [auto1](herbsutter.com/2013/06/07/gotw-92-solution-auto-variables-part-1) and [auto2](https://herbsutter.com/2013/06/13/gotw-93-solution-auto-variables-part-2/)
    * [Smart Pointers (shared_ptr, unique_ptr, weak_ptr)](types-smart-pointers).
    * Papers
      * [A Brief introduction to C++'s model for type-and resource safety](http://www.stroustrup.com/resource-model.pdf)
      * [Five Myths of C++](http://www.stroustrup.com/Myths-final.pdf)
    * Videos
      * [C++ Today](https://www.youtube.com/watch?v=aPvbxuOBQ70)
* STL-Containers
    * [std::array](http://en.cppreference.com/w/cpp/container/array)
    * [std::experimental::dynarray](http://en.cppreference.com/w/cpp/container/dynarray)
    * [std::vector](http://en.cppreference.com/w/cpp/container/vector)
    * [std::list](http://en.cppreference.com/w/cpp/container/list)
    * [std::deque](http://en.cppreference.com/w/cpp/container/deque)
    * [std::map](http://en.cppreference.com/w/cpp/container/map)
    * [std::string](http://en.cppreference.com/w/cpp/header/string) 
    * [Iterating over containers](iterating-over-containers)
* functions and lambdas
    * [calling conventions](types-calling-conventions).
    * [where to define variables](types-how-to-defined) (C does it right away... C++ right before use). 
    * [const, inline, and static](const, inline, static) over #defines.
    * [Function overloading](function overloading).
    * lambdas
    * std::function
        * [The importance of std::funciton](https://probablydance.com/2012/12/16/the-importance-of-stdfunction/)
    * [lambdas and functions](http://shaharmike.com/cpp/lambdas-and-functions/)

## STL Containers
* [Sequence Containers](http://en.cppreference.com/w/cpp/container)
    * [std::vector](http://en.cppreference.com/w/cpp/container/vector)
    * [std::deque](http://en.cppreference.com/w/cpp/container/deque)
    * [std::array](http://en.cppreference.com/w/cpp/container/array) (C++11)
    * [std::list](http://en.cppreference.com/w/cpp/container/list)
    * [std::forward_list](http://en.cppreference.com/w/cpp/container/forward_list) (C++11)
* [push_back v. emplace](http://stackoverflow.com/questions/4303513/push-back-vs-emplace-back/4306581#4306581)

## User defined types
* structs v. classes
* Constructors
  * Copy Constructors
  * Destructor
  * Delegating Constructors
  * Explicit Constructors
* POD
  * Trivial Classes
  * Standard Layout 
* Initialization Lists
* In class initializers
* Initialization Methods ``{}``, ``()``, ``=``, or ``= {}`` 
* [RAII](http://en.cppreference.com/w/cpp/language/raii).
* [include guard v. #pragma once](include guard).
* [objects](objects).
    * [understand what functions get automatically generated](
      * ``default``
      * ``delete``
    * Overloading operators. 
    * public v. private v. protected. 
    * move construction and assignment (Rule of 5).
        * [-values and r-values](http://www.embedded.com/electronics-blogs/programming-pointers/4023341/Lvalues-and-Rvalues)
    * [Rule of 3/5/0](http://en.cppreference.com/w/cpp/language/rule_of_three)
    * [mutable](https://herbsutter.com/2013/05/24/gotw-6a-const-correctness-part-1-3/)

## Inheritance and Abstraction
* **Access Control** public, private, protected
* Types of inheritance public private protected
* virtual
* Interfaces (Abstract Classes). 
    * [pure virtual](http://www.embedded.com/electronics-blogs/programming-pointers/4404695/Implementing-pure-virtual-functions) 
* Construction and Destruction (When to call the Base Class). 
* override
* final
* Multiple inheritance 
  * Diamond pattern

## Exceptions and error handling. 
* What are exceptions
* http://www.embedded.com/electronics-blogs/programming-pointers/4026038/Throw-and-catch
* [Function-Try-Block](http://en.cppreference.com/w/cpp/language/function-try-block)
* [noexcept](http://en.cppreference.com/w/cpp/language/noexcept_spec)
  * [Using noexcept](https://akrzemi1.wordpress.com/2011/06/10/using-noexcept/)
* Defer

## Regular Expressions (C++11)
* What is a regular Expression?
* [\<regex\>](http://en.cppreference.com/w/cpp/regex)

## Threading with the standard library (C++11)
* std::atomic
* Threads   
    * [std::thread](http://en.cppreference.com/w/cpp/thread/thread) C++11
    * [std::thread::yield](http://en.cppreference.com/w/cpp/thread/yield) C++11
    * [std::thread::get_id](http://en.cppreference.com/w/cpp/thread/get_id) C++11
    * [std::thread::sleep_for](http://en.cppreference.com/w/cpp/thread/sleep_for) C++11
    * [std::thread::sleep_until](http://en.cppreference.com/w/cpp/thread/sleep_until) C++11
* Locking
    * [std::mutex](http://en.cppreference.com/w/cpp/thread/mutex) C++11
    * [std::timed_mutex](http://en.cppreference.com/w/cpp/thread/timed_mutex) C++11
    * [std::recursive_mutex](http://en.cppreference.com/w/cpp/thread/recursive_mutex) C++11
    * [std::recursive_timed_mutex](http://en.cppreference.com/w/cpp/thread/recursive_timed_mutex) C++11
    * [std::shared_mutex](http://en.cppreference.com/w/cpp/thread/shared_mutex) C++17
    * [std::shared_timed_mutex](http://en.cppreference.com/w/cpp/thread/shared_timed_mutex) C++14
    * Locking Management
        * [std::lock_guard]() C++11
        * [std::unique_lock]() C++11
        * [std::shared_lock]() C++14
        * [std::try_lock]() C++11
        * [std::lock]() C++11
* Futures and Promises
    * []


## Templates
* type deduction
* SFINAE
* template functions
* template classes
* template specialization


## Dealing with legacy code
* Combining C and C++
    * C headers in the standard library. 
    * extern "C" and C++ name mangling. 

* Exceptions
* Regular Expressions

* inline
* static
* const
* constexpr
* enable-if
*
* std::function
* regular expressions


* SFINAE
* Small object optimization
* type erasure
* virtual friend functions
* virtual constructor
* Inner class
* ScopeGuard



* override
* noexcept
* exceptions
    * Look at "More Effective C++" whole section on exception. 
* std::move
* std::forward
* emplacement v. insertion. 


* template
    * variadic templates
* Inter Process Communication
* Threading
Auxillary Topics
=============

* git workflow
* unicode

Online References
==============

* https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms
* [structure packing](http://www.catb.org/esr/structure-packing/)
* [Why did the Win64 team choose the LLP64 model?](https://blogs.msdn.microsoft.com/oldnewthing/20050131-00/?p=36563)
* http://en.cppreference.com/w/cpp/compiler_support

Teaching References
=================
* https://www.ojdip.net/2013/10/implementing-a-variant-type-in-cpp/
* http://www.bdsoft.com/courses/modern-c++-outline.html
* http://people.ds.cam.ac.uk/nmm1/C++/index.html
* https://github.com/search?p=8&q=C%2B%2B+Course&type=Repositories&utf8=%E2%9C%93
* https://github.com/icpcpp/course
* https://github.com/dvdbisong/CplusTutorial
* https://github.com/antonkov/CppCourse
* https://github.com/antonkov/CppCourse
* https://github.com/StrawHatter/Coursework
* https://github.com/Elygian/Coursework
* https://github.com/porkybrain/accelerated-entry-into-cpp14