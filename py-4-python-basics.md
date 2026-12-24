# Python Basics — Fresher Interview Notes

Java aur Python compare karke freshers se ye core questions aksar pooche jaate hain: **Python interpreted hai ya compiled?**, **Dynamic typing ka matlab kya hai?**, aur **memory management behind the scenes kaise kaam karta hai?**

---

## 1. Interpreted vs Compiled Language (`.pyc` Bytecode Idea)

Simple answer: **Python ko normally "interpreted" bola jaata hai, par internally ye pehle compile hota hai aur phir interpret hota hai (CPython mein).**

```text
app.py (Source code)
   |
   |  [1. Compiled automatically to bytecode]
   v
__pycache__/app.cpython-3xx.pyc  (Bytecode — platform-independent!)
   |
   |  [2. Executed line-by-line / opcode-by-opcode]
   v
PVM (Python Virtual Machine — CPython runtime)
   |
   v
Output / CPU instructions
```

| Aspect | Compiled (C, C++) | Interpreted (Classic view) | Python (CPython) |
|---|---|---|---|
| **Translation** | Poora code pehle native machine code (`.exe`) mein compile. | Source code runtime pe line-by-line execute. | `.py` → `.pyc` **bytecode**, phir **PVM** execute karta hai. |
| **Speed** | Very fast (native CPU code). | Slower (runtime overhead). | Slower than C/Java (no default AOT/JIT in standard CPython). |
| **Error detection** | Compile-time errors pehle pakde jaate hain. | Mostly runtime pe. | Syntax errors compile step pe; Type/Name errors runtime pe. |

- **`.pyc` files kahan banti hain?** `__pycache__/` folder ke andar — mostly **imported modules** ke liye cache ki jaati hain taaki next run pe dobara compile na karna pade (startup fast hota hai).
- **Java comparison:** Java mein tum `javac` khud chalate ho → `.class` → JVM (with JIT). Python mein bytecode compilation automatically behind the scenes hoti hai → `.pyc` → PVM.

---

## 2. Dynamically Typed vs Statically Typed

- **Statically Typed (Java, C++, Go):**
  Variable ka data type **compile time** pe fix/declare karna padta hai (`int x = 10;`). Baad mein `x = "hello"` karoge → compile error.
- **Dynamically Typed (Python, JavaScript):**
  Type declaration ki zaroorat nahi; type **runtime** pe assigned **value (object)** se attach hota hai (variable se nahi!).
  ```python
  x = 10        # int
  x = "hello"   # str (completely valid!)
  ```

### Bonus Interview Distinction: Python is Dynamically AND **Strongly** Typed!
- Bahut freshers "dynamic" ko "weak" se confuse kar dete hain.
- **Weak typing (e.g., JS):** `"5" + 2` silently `"52"` ban jaata hai.
- **Strong typing (Python):** `"5" + 2` raises **`TypeError: can only concatenate str (not "int") to str`**! Python silently incompatible types coerce nahi karta.

*(Note: Python 3.5+ mein **Type Hints** `def add(a: int, b: int) -> int:` available hain readability aur tools like `mypy` ke liye — par runtime pe Python unhe enforce nahi karta.)*

---

## 3. Indentation

Java/C++ mein code blocks `{ ... }` curly braces se define hote hain. Python mein **indentation (leading whitespace)** hi syntax hai!

- **Standard (PEP 8):** **4 spaces** per indent level.
- Tabs aur spaces mix karne par Python 3 **`TabError`** throw karta hai.
- Galat indentation → **`IndentationError`** (program run hi nahi hoga).
- Benefit: Code naturally readable aur consistent rehta hai across teams.

```python
if age >= 18:
    print("Adult")      # inside if block (4 spaces)
    print("Can vote")
print("Done")           # outside if block
```

---

## 4. Memory Management (Reference Counting + Garbage Collection)

CPython automatic memory management ke liye **do mechanisms** ek saath use karta hai:

### A. Reference Counting (Primary Mechanism)
Har Python object ke saath ek internal counter rehta hai ki **abhi kitne references us object ko point kar rahe hain**.

```python
import sys

a = [1, 2, 3]
b = a
print(sys.getrefcount(a))  # count includes a, b, + temporary arg ref in getrefcount!

del b   # refcount decreases by 1
del a   # refcount becomes 0 -> object IMMEDIATELY freed!
```

- **Advantage:** Simple aur deterministic — jaise hi refcount `0` hua, memory turant free!
- **Problem:** **Circular references!**
  ```python
  a = []
  b = []
  a.append(b)
  b.append(a)
  del a, b   # dono ka refcount abhi bhi 1 hai (ek dusre ko point kar rahe hain!)
  ```
  Sirf reference counting inhe kabhi free nahi kar paayegi → **memory leak!**

### B. Generational Cyclic Garbage Collector (`gc` module)
- **Circular references** pakadne aur clean karne ke liye CPython ka secondary **cyclic GC** run hota hai.
- Objects ko 3 generations (**Gen 0, Gen 1, Gen 2**) mein rakhta hai — naye objects Gen 0 mein aur frequently collect hote hain; survive karne wale older generations mein promote hote hain.
- You can manually trigger it with `gc.collect()`, though normally CPython handles it automatically.

**One-line interview answer (Java vs Python GC):**
> *"Java uses reachability-based tracing GC (e.g., G1 GC), whereas CPython primarily uses **reference counting** backed up by a **generational cyclic garbage collector** specifically to clean up reference cycles."*
