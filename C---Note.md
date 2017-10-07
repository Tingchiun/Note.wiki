# Heap / Stack
Heap: stored in RAM
    : C++ variable on the heap must be allocate in new or alloc and deallocte with delete or free manually 
    : Responsible for memory leaks.
Stack: stored in RAM
     : Variables created on the stack will go out of scope and automatically deallocate
     : Store local data
     : can have stack overflow when too much of the stack is used
reference:https://stackoverflow.com/questions/79923/what-and-where-are-the-stack-and-heap
# Smart Pointer
automatic garbage collection
1. unique_ptr: 
Stores a pointer to an owned object or array. The object/array is owned by no other unique_ptr. The object/array is destroyed when the unique_ptr is destroyed. (the resource can not be shared)
2. shared_ptr: 
Wraps a reference-counted smart pointer around a dynamically allocated object. (can share the resource)
3. weak_ptr:
Wraps a weakly linked pointer. (no affect to reference count)
reference: https://kheresy.wordpress.com/2012/03/03/c11_smartpointer_p1/
