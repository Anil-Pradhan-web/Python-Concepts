# Decorators in Python — Fresher Interview Notes

Decorators Python ka ek signature feature hai (Flask/FastAPI routes `@app.get()`, `@login_required`, `@staticmethod`, `@property`, `@lru_cache` sab decorators hain!). Interviewer dekhta hai ki tum **concept + syntactic sugar + real example** cleanly samjha sakte ho ya nahi.

---

## 1. `@decorator` Kya Hota Hai?

**Decorator** ek function hai jo **dusre function ko argument ke taur pe leta hai, uska behavior extend/wrap karta hai (bina original code modify kiye), aur ek naya enhanced function return karta hai.**

Ye 2 core Python concepts par based hai:
1. **First-class functions:** Functions ko variables mein store kar sakte ho, arguments ke taur pe pass kar sakte ho, aur return kar sakte ho.
2. **Closures:** Inner `wrapper` function outer decorator ke local variable (`func`) ko remember karta hai even after outer decorator returns.

---

## 2. Kaise Kaam Karta Hai? (Syntactic Sugar)

Ye dono **100% equivalent** hain:

```python
@my_decorator
def say_hello():
    print("Hello!")
```

```python
def say_hello():
    print("Hello!")

say_hello = my_decorator(say_hello)   # exact yahi hota hai behind the scenes!
```

```text
say_hello("Anil")
      |
      v
  wrapper("Anil")      <-- runs BEFORE logic (log / timer start / auth check)
      |
      v
  original say_hello("Anil")
      |
      v
  wrapper return       <-- runs AFTER logic (log result / timer stop)
```

---

## 3. Real-World Examples (Logging & Timing)

### Example 1: Timing Decorator (with `*args, **kwargs` + `functools.wraps`)
```python
import time
from functools import wraps

def timer(func):
    @wraps(func)   # original function ka __name__ aur __doc__ preserve karta hai!
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)   # forward all args & capture return value!
        elapsed = time.perf_counter() - start
        print(f"[TIMER] {func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_sum(n):
    return sum(range(n))

print(slow_sum(1_000_000))
# [TIMER] slow_sum took 0.0185s
# 499999500000
```

### Example 2: Logging Decorator
```python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"[LOG] Calling {func.__name__} with args={args}, kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"[LOG] {func.__name__} returned {result}")
        return result
    return wrapper

@log_call
def add(a, b):
    return a + b

add(3, 5)
# [LOG] Calling add with args=(3, 5), kwargs={}
# [LOG] add returned 8
```

---

## 4. Classic Interview Follow-Ups

1. **`*args, **kwargs` kyun lagate hain wrapper mein?**
   - Taaki decorator **kisi bhi function signature** (0 args, multiple args, keyword args) pe reuse ho sake.
2. **`result = func(...)` aur `return result` bhool jaao toh?**
   - Decorated function hamesha `None` return karega!
3. **`@wraps(func)` kyun important hai?**
   - Uske bina `slow_sum.__name__` `"wrapper"` ban jaata hai aur docstring kho jaati hai (debugging & docs break ho jaate hain). `@wraps` original metadata copy kar deta hai.
4. **Multiple (stacked) decorators ka order:**
   ```python
   @dec1
   @dec2
   def foo():
       pass
   # Equivalent to: foo = dec1(dec2(foo))
   # Apply: bottom-up (dec2 pehle, phir dec1)
   # Call time execute: top-down (dec1's wrapper pehle dec2's wrapper ko call karta hai!)
   ```
5. **Common built-in decorators:** `@staticmethod`, `@classmethod`, `@property`, `@functools.lru_cache`, `@abstractmethod`.
