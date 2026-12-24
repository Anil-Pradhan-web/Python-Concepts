# Exception Handling in Python — Fresher Interview Notes

Java ke `try-catch-finally` se Python mein do main cheezein alag aur super useful hain: **`else` block** aur **`with` statement (Context Managers)**. Interviewers mostly exact execution flow aur cleanup guarantee check karte hain.

---

## 1. `try - except - else - finally` Ka Exact Flow

```text
           +---------+
           |   try   |  (risky code)
           +----+----+
                |
       +--------+--------+
       | Exception?      |
      YES                NO
       |                 |
       v                 v
 +-----------+     +-----------+
 |  except   |     |   else    |  (ONLY runs if NO exception in try!)
 +-----+-----+     +-----+-----+
       |                 |
       +--------+--------+
                |
                v
           +---------+
           | finally |  (ALWAYS runs — cleanup!)
           +---------+
```

```python
try:
    num = int("10")
    result = 100 / num
except ValueError:
    print("Invalid number format")
except ZeroDivisionError as e:
    print(f"Cannot divide by zero: {e}")
else:
    # Sirf tab chalega jab try block bina kisi exception ke complete ho!
    print(f"Success! Result = {result}")
finally:
    # Exception aaye ya na aaye — hamesha chalega
    print("Cleanup done")
```

### Interview Question: "`else` kyun use karein jab wo code `try` ke andar hi likh sakte hain?"
- Kyunki `try` block ko **jitna ho sake chhota** rakhna best practice hai!
- `else` mein wo code jaata hai jo sirf `try` succeed hone par chalna chahiye — isse `except` block **unintentionally** us follow-up code ke exceptions ko swallow nahi karta (cleaner debugging!).

### Key Rules & Traps
1. **Specific exception pehle, general baad mein:** `except Exception:` hamesha last mein likho; multiple unrelated exceptions tuple mein catch kar sakte ho: `except (ValueError, TypeError) as e:`.
2. **Avoid bare `except:`** — kyunki wo `KeyboardInterrupt` aur `SystemExit` jaise `BaseException`s ko bhi swallow kar leta hai! Use `except Exception:` instead.
3. **`finally` with `return` trap:**
   ```python
   def demo():
       try:
           return 1
       finally:
           return 2   # overrides try's return!
   print(demo())      # 2  (bad practice in real code)
   ```
4. **Raising & Custom Exceptions:**
   ```python
   class InsufficientFundsError(Exception):
       pass

   def withdraw(balance, amount):
       if amount > balance:
           raise InsufficientFundsError("Not enough balance")
       return balance - amount
   ```
5. **Re-raising cleanly:** `except` ke andar sirf `raise` (bina args) likhne se original exception aur poora traceback preserve hota hai.
6. *(Quick Java contrast: Python mein **saare exceptions unchecked** hote hain — compiler `try/except` force nahi karta.)*

---

## 2. `with` Statement & Context Managers

File handling, DB connections, network sockets, ya thread locks jaise resources ko **safely open + automatically close** karne ke liye `with` statement use hota hai — chahe beech mein exception hi kyun na aa jaaye!

```python
# Without `with` (error-prone — exception pe close() miss ho sakta hai unless try-finally)
f = open("notes.txt", "r")
try:
    data = f.read()
finally:
    f.close()

# With `with` (Pythonic, clean, guaranteed close!)
with open("notes.txt", "r", encoding="utf-8") as f:
    data = f.read()
# Block exit hote hi f.close() AUTOMATICALLY call ho jaata hai!
```

*(Java equivalent: `try-with-resources` with `AutoCloseable`.)*

### Context Manager Behind the Scenes (`__enter__` & `__exit__`)
Koi bhi class context manager ban sakti hai agar wo ye **2 dunder methods** implement kare:
1. **`__enter__(self)`:** `with` block enter karte waqt chalta hai — jo return karega wahi `as` variable mein assign hota hai.
2. **`__exit__(self, exc_type, exc_val, exc_tb)`:** `with` block exit karte waqt **hamesha** chalta hai (normal exit ya exception dono pe) aur cleanup karta hai. *(Agar `__exit__` `True` return kare toh exception suppress ho jaata hai; normally `False`/`None` return karta hai.)*

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = time.perf_counter() - self.start
        print(f"Elapsed: {elapsed:.4f}s")
        return False  # don't suppress exceptions

with Timer():
    sum(range(1_000_000))
```

*(Short alternative: `@contextlib.contextmanager` decorator + `yield` se ek chhota function bhi context manager ban sakta hai!)*
