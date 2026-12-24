# OOPs in Python — Fresher Interview Notes

Java OOPs se compare karke interviews mein poochte hain ki Python mein **`__init__`**, **`self`**, **class vs instance variables**, **multiple inheritance + MRO**, aur **`__str__` vs `__repr__`** kaise kaam karte hain.

---

## 1. `__init__` aur `self` ka Role

```python
class Student:
    def __init__(self, name, roll):
        self.name = name   # instance variable
        self.roll = roll

    def intro(self):
        return f"Hi, I am {self.name} (Roll {self.roll})"

s1 = Student("Anil", 101)
print(s1.intro())          # internally: Student.intro(s1)
```

### `__init__`
- Initializer method (commonly called constructor) jo object banne ke baad uske attributes initialize karta hai.
- **Nuance (bonus points!):** Actually object **create** karta hai **`__new__()`**, aur us created object ko **initialize** karta hai **`__init__()`**. (`__init__` hamesha `None` return karta hai.)

### `self`
- **Current object instance** ka explicit reference (Java ke `this` jaisa).
- Java mein `this` implicit hota hai; Python mein har instance method ka **pehla parameter explicitly `self`** likhna padta hai.
- Jab tum `s1.intro()` call karte ho, Python behind the scenes `Student.intro(s1)` call karta hai!
- `self` keyword nahi hai (sirf convention hai), par hamesha `self` hi likhna chahiye.

---

## 2. Class Variables vs Instance Variables

| Feature | Class Variable | Instance Variable |
|---|---|---|
| **Defined where?** | Class body mein (methods ke bahar). | Inside `__init__` / methods using `self.var = ...`. |
| **Shared?** | **Yes** — saare objects ke beech ek hi shared copy. | **No** — har object ki apni alag copy. |
| **Access** | `ClassName.var` (ya `self.var` read karne ke liye). | `self.var` (or `obj.var`). |

```python
class Employee:
    company = "TechCorp"   # class variable (shared)

    def __init__(self, name):
        self.name = name   # instance variable (unique per object)

e1 = Employee("Anil")
e2 = Employee("Riya")

e1.company = "StartupX"    # SHADOWING TRAP! Naya instance var bana e1 pe!
print(e1.company)          # "StartupX"
print(e2.company)          # "TechCorp" (unchanged!)
print(Employee.company)    # "TechCorp" (unchanged!)
```

**Mutable Class Variable Trap (VERY common!):**
```python
class Team:
    members = []           # DANGEROUS! Shared across ALL Team objects!

t1 = Team(); t2 = Team()
t1.members.append("Anil")
print(t2.members)          # ['Anil']  <-- BUG!
# Fix: self.members = [] inside __init__!
```

---

## 3. Inheritance, Multiple Inheritance & MRO

Python **Single, Multilevel, Hierarchical, aur Multiple Inheritance** (all!) support karta hai — Java ki tarah multiple class inheritance block nahi karta.

### Multiple Inheritance + The Diamond Problem
```python
class A:
    def show(self):
        print("A")

class B(A):
    def show(self):
        print("B")

class C(A):
    def show(self):
        print("C")

class D(B, C):
    pass

d = D()
d.show()        # "B"
print(D.mro())  # [D, B, C, A, object]
```

### MRO (Method Resolution Order)
- Python **Diamond Problem** ko **MRO** ke through solve karta hai — internally **C3 Linearization** algorithm use hota hai.
- Ye ek deterministic, left-to-right, depth-first (but parent visited only after all children!) order banata hai.
- Tum **`ClassName.mro()`** ya **`ClassName.__mro__`** se exact lookup order dekh sakte ho.
- In `class D(B, C)`:
  - Lookup order: **`D → B → C → A → object`** (dhyan do `A`, `C` se pehle nahi aata!).
- **`super()` in multiple inheritance:** `super()` sirf "parent" ko nahi, balki **MRO mein next class** ko call karta hai (cooperative multiple inheritance)!

*(Note: Agar incompatible inheritance hierarchy banaoge toh Python runtime/class-creation pe `TypeError: Cannot create a consistent method resolution order (MRO)` de deta hai.)*

---

## 4. `__str__` vs `__repr__`

Dono dunder (double-underscore / magic) methods object ko string mein represent karne ke liye use hote hain:

| Feature | `__str__` | `__repr__` |
|---|---|---|
| **Audience** | **End users** (readable, friendly). | **Developers** (unambiguous, debugging). |
| **Triggered by** | `print(obj)`, `str(obj)`, `f"{obj}"` | `repr(obj)`, interactive shell, lists/dicts ke andar `print([obj])`! |
| **Goal** | Clean human-readable text. | Ideally valid Python expression jisse object recreate ho sake (e.g., `Point(2, 3)`). |
| **Fallback** | Agar `__str__` missing ho → Python automatically `__repr__` use karta hai! | Agar sirf ek implement karna ho → **`__repr__` pehle implement karo!** |

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"({self.x}, {self.y})"       # user-friendly

    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"  # developer/debug friendly

p = Point(2, 3)
print(p)        # (2, 3)               -> calls __str__
print(str(p))   # (2, 3)               -> calls __str__
print(repr(p))  # Point(x=2, y=3)      -> calls __repr__
print([p])      # [Point(x=2, y=3)]    -> containers use __repr__!
```

---

## Quick Extra OOPs Points (Fresher Bonus)
- **Method types:**
  - Instance method (`self`): object data access karta hai.
  - `@classmethod` (`cls`): class data / alternate constructors (e.g., `from_string()`).
  - `@staticmethod`: utility function, na `self` na `cls` chahiye.
- **Name mangling ("private" convention):**
  - `_var` = protected convention (internal use hint).
  - `__var` = Python isse `_ClassName__var` mein rename (name-mangle) karta hai (true hard privacy nahi, accidental override se bachata hai).
- **No traditional method overloading:** Same naam ke do methods define karoge toh **last one overwrite** kar dega! Default args ya `*args` use karo.
