1. Linker error when accessing static constexpr from a class with objects in gtests. Gtest library functions take references as functions. All references are stored within a memory. Whereas static variables. Provide a definition of the static variable in .cpp file for accessing it as reference from a memory. Otherwise compiler never allocates it in memory. This is C++14 standard. With C++17 standard, one can use inline to give memory to a static memory. 


2.