# Top 15 Python Interview Questions (Fresher Edition)

Crisp, spoken-style answers ready for 4th-year placement interviews. Say the quoted answer out loud — it stays concise, accurate, and covers the key points interviewers listen for.

---

## Overview

| # | Category | Question |
|---:|---|---|
| 1 | Data Types | Difference between `list`, `tuple`, `set`, and `dict` |
| 2 | Data Types | Mutable vs immutable data types with examples |
| 3 | Data Types | Difference between `==` and `is` |
| 4 | Data Types | Shallow copy vs deep copy |
| 5 | Basics | Compiled or interpreted & how Python executes code internally |
| 6 | Functions | `*args` and `**kwargs` and when to use them |
| 7 | Functions | Decorators with a real-world use case |
| 8 | Functions | Generators & difference between `yield` and `return` |
| 9 | Functions | List comprehensions and lambda functions |
| 10 | Concurrency | Global Interpreter Lock (GIL) and how it affects multithreading |
| 11 | Concurrency | Multithreading vs multiprocessing |
| 12 | OOPs | Purpose of `self` and `__init__` |
| 13 | OOPs | Difference between `__str__` and `__repr__` |
| 14 | Exceptions | How `try`, `except`, `else`, and `finally` work |
| 15 | Basics | Memory management and garbage collection in Python |

---

## Data Types & Copying

### 1. What is the difference between a `list`, `tuple`, `set`, and `dictionary` in Python?

> "Python has four main built-in collection types, each suited for a different use case:
>
> - **`list`** is an **ordered**, **mutable** sequence that **allows duplicates** and supports indexing (`[1, 2, 2]`).
> - **`tuple`** is an **ordered**, **immutable** sequence that **allows duplicates** and is ideal for fixed data or dictionary keys (`(1, 2)`).
> - **`set`** is an **unordered**, **mutable** collection of **unique** hashable elements (`{1, 2}`) with fast **`O(1)`** average membership checks; an empty set is created with `set()`, not `{}`.
> - **`dict`** stores **key-value pairs** (`{"a": 1}`), keeps **insertion order** since Python 3.7, forbids duplicate keys while allowing duplicate values, and gives fast **`O(1)`** average lookup by key.
>
> In simple terms, **use `list` for ordered modifiable data, `tuple` for fixed records, `set` for uniqueness, and `dict` for key-based mapping.**"

---

### 2. What is the difference between mutable and immutable data types in Python? Give examples.

> "In Python, **mutable** objects can be modified **in place** without changing their memory identity (`id()`), while **immutable** objects cannot be changed once created — any modification creates a **new object** in memory. Common **mutable** types are **`list`**, **`dict`**, and **`set`**. Common **immutable** types are **`int`**, **`float`**, **`bool`**, **`str`**, and **`tuple`**. This matters for aliasing bugs, function arguments, and dictionary keys, because only **hashable (immutable)** objects can safely be used as dictionary keys or set elements. In simple terms, **mutable objects change at the same address, while immutable objects create a new copy when updated.**"

---

### 3. What is the difference between `==` and `is` in Python?

> "In Python, **`==`** checks **value equality**, while **`is`** checks **object identity**. `==` calls `__eq__()` to check whether two objects have the same content or value. `is` compares their memory addresses (`id()`) to check whether both variables point to the exact **same object** in memory. For example, two separate lists `[1, 2]` and `[1, 2]` give `True` with `==` because their values match, but `False` with `is` because they are different objects. In practice, **use `==` for comparing values and `is` for singleton checks like `if x is None:`.**"

---

### 4. Explain the difference between shallow copy and deep copy in Python.

> "First, simple assignment like `b = a` does not copy an object — it only creates another reference to the same object. A **shallow copy** (using `copy.copy()`, slicing `[:]`, or `.copy()`) creates a **new outer container**, but copies only the **references** to any nested objects inside it, so modifying a nested mutable object affects both copies. A **deep copy** (using `copy.deepcopy()`) recursively duplicates the outer container **and all nested objects**, making the original and copy completely independent. In simple terms, **shallow copy is fine for flat structures, while deep copy is needed when nested mutable objects must be isolated.**"

---

## Basics & Memory Management

### 5. Is Python a compiled or an interpreted language? How does Python execute code internally?

> "Python is commonly called an interpreted language, but in **CPython** it is actually **both compiled and interpreted** under the hood. When you run or import a `.py` file, Python first compiles the source code into platform-independent **bytecode** (`.pyc` files, cached inside `__pycache__/` for imported modules). Then the **Python Virtual Machine (PVM)** interprets and executes that bytecode step by step. In simple terms, **source code is automatically compiled to bytecode first, and the PVM executes that bytecode at runtime.**"

---

### 15. How does memory management and garbage collection work in Python?

> "CPython manages memory automatically using **two mechanisms**: **reference counting** and a **generational cyclic garbage collector**. Every Python object tracks how many references point to it; when that count drops to **zero**, its memory is freed immediately. However, reference counting alone cannot free **circular references** (where two objects point to each other and stay at count 1). To solve that, Python runs a secondary **cyclic garbage collector** (the `gc` module) organized into three generations (**Gen 0, Gen 1, Gen 2**) that detects and cleans up unreachable reference cycles."

---

## Functions & Functional Features

### 6. What are `*args` and `**kwargs` in Python, and when would you use them?

> "`*args` and `**kwargs` allow a Python function to accept a **variable number of arguments**. **`*args`** collects extra **positional arguments** into a **`tuple`**, while **`**kwargs`** collects extra **keyword (`key=value`) arguments** into a **`dict`**. The names `args` and `kwargs` are just conventions — the `*` and `**` operators do the actual packing. We use them when the number of inputs is not known in advance, for flexible utility functions, or inside **decorators** and wrapper functions to forward arguments cleanly to another function. Note the parameter order: normal parameters, defaults, `*args`, then `**kwargs`."

---

### 7. What are decorators in Python? Explain with a real-world use case.

> "A **decorator** is a function that takes another function as input, wraps or extends its behavior **without modifying its original code**, and returns the enhanced function. Using `@my_decorator` above a function is simply syntactic sugar for `func = my_decorator(func)`. Decorators work because Python supports first-class functions and closures, and we usually apply `@functools.wraps(func)` inside the wrapper to preserve the original function's name and docstring. A common real-world use case is **logging or timing** function execution — as well as authentication checks like `@login_required` or API routes like `@app.get()` in web frameworks."

---

### 8. What are generators in Python, and what is the difference between `yield` and `return`?

> "A **generator** is a simple way to create a **lazy iterator** in Python that produces values **one at a time on demand** instead of storing the entire sequence in memory. A normal function uses **`return`**, which sends back a single final value and **terminates** the function, destroying its local state. A generator function uses **`yield`**, which **pauses** execution, sends back a value, and **saves its local state** so it can resume from the exact same spot on the next `next()` call. Because generators compute values lazily, they use **`O(1)` constant memory**, making them ideal for huge files, streaming data, or infinite sequences."

---

### 9. What are list comprehensions and lambda functions in Python?

> "A **list comprehension** is a concise, readable one-line syntax for creating a new list from an iterable with optional filtering — for example, `[x * x for x in range(10) if x % 2 == 0]` — replacing verbose `for` loops with `.append()`. A **lambda function** is a small, anonymous, **single-expression** function written as `lambda x: x * x` (no `return` keyword or multi-line statements allowed). Lambdas are mostly used for short throwaway callbacks, such as passing a custom sort key to `sorted(items, key=lambda x: x[1])` or working with `map()` and `filter()`."

---

## OOPs

### 12. What is the purpose of `self` and `__init__` in Python classes?

> "In Python classes, **`__init__`** is the **initializer method** (commonly called the constructor) that runs automatically right after an object is created (object creation itself is done by `__new__`) to set up the object's initial attributes. **`self`** is an explicit reference to the **current instance** of the class — similar to `this` in Java — and must be written as the first parameter of every instance method. When you call `student.intro()`, Python internally passes the instance as `Student.intro(student)`. Using `self.name` attaches data to that specific object rather than to the class or a local variable."

---

### 13. What is the difference between `__str__` and `__repr__`?

> "Both `__str__` and `__repr__` are special methods that return string representations of an object, but they target different audiences. **`__str__`** is meant for **end users** — it returns a clean, readable string and is called by `print(obj)` and `str(obj)`. **`__repr__`** is meant for **developers and debugging** — it returns an unambiguous string (ideally showing how to recreate the object, like `Point(x=2, y=3)`) and is used by `repr(obj)`, the interactive shell, and containers like `print([obj])`. If `__str__` is not defined, Python automatically falls back to **`__repr__`**, so implementing `__repr__` first is good practice."

---

## Exception Handling

### 14. Explain how `try`, `except`, `else`, and `finally` work in Python exception handling.

> "Python's four exception-handling blocks control error flow cleanly:
>
> - **`try`** holds the risky code that might raise an exception.
> - **`except`** runs **only if a matching exception** occurs inside `try`, handling the error gracefully (specific exceptions should come before general ones).
> - **`else`** runs **only if no exception** occurred in `try`, keeping follow-up success logic out of `try` so `except` does not accidentally catch unrelated bugs.
> - **`finally`** runs **always** — whether an exception happened or not — making it ideal for cleanup actions like closing resources (though for files and locks, `with` context managers are even cleaner)."

---

## Concurrency

### 10. What is the Global Interpreter Lock (GIL) in Python, and how does it affect multithreading?

> "The **Global Interpreter Lock (GIL)** is a mutex in **standard CPython** that allows only **one thread to execute Python bytecode at a time**, even on multi-core CPUs. It exists primarily to keep CPython's reference-counting memory management simple and thread-safe without adding locks to every object. As a result, multithreading does **not** give true parallel speedup for **CPU-bound** tasks in standard CPython. However, threads **release the GIL while waiting on I/O** (like network requests or disk reads), so multithreading still works well for **I/O-bound** work. *(As a modern note, PEP 703 added an optional free-threaded no-GIL build — experimental in Python 3.13 and officially supported in Python 3.14.)*"

---

### 11. When would you choose multithreading over multiprocessing in Python?

> "Choose **multithreading** for **I/O-bound tasks** — like calling multiple REST APIs, web scraping, database queries, or file I/O — because threads are lightweight, share memory easily, and release the GIL while waiting on external responses. Choose **multiprocessing** for **CPU-bound tasks** — like heavy math, image/video processing, or large data crunching — because each process gets its own Python interpreter, memory space, and separate GIL, allowing true parallel execution across multiple CPU cores. In simple terms, **waiting on I/O means threads (or `asyncio`); crunching on CPU means multiprocessing.**"
