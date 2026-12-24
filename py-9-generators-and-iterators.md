# Generators & Iterators in Python — Fresher Interview Notes

Large datasets aur memory optimization wale questions mein interviewer seedha **Generators, Iterators aur `yield` vs `return`** par aata hai.

---

## 1. Iterable vs Iterator

| Term | Kya hai? | Example |
|---|---|---|
| **Iterable** | Koi bhi object jisko loop (`for x in obj:`) mein chala sakte ho. Implements **`__iter__()`** (returns an iterator). | `list`, `tuple`, `str`, `dict`, `set`, `range` |
| **Iterator** | Wo object jo **ek time pe ek element** produce karta hai aur apni current position yaad rakhta hai. Implements **`__iter__()`** AND **`__next__()`**. | `iter([1, 2, 3])`, generator objects, open file objects |

```python
nums = [10, 20]        # Iterable
it = iter(nums)        # Iterator

print(next(it))        # 10
print(next(it))        # 20
print(next(it))        # Raises StopIteration!
```

*(Internally `for x in nums:` pehle `iter(nums)` call karta hai, phir repeatedly `next()` chalata hai jab tak `StopIteration` na aa jaaye!)*

**Har iterator iterable hota hai, par har iterable iterator nahi hota** (e.g., `list` iterable hai, par `next([1, 2])` gives `TypeError`).

---

## 2. Generators aur `yield` vs `return`

**Generator** ek special (and super clean) tareeka hai **iterator** banane ka — class aur `__iter__`/`__next__` boilerplate likhne ki zaroorat nahi!

```python
def count_up(n):
    i = 1
    while i <= n:
        yield i        # pauses function & saves ALL local state (i, n)!
        i += 1

gen = count_up(3)      # abhi body execute NAHI hui — sirf generator object mila!
print(next(gen))       # 1
print(next(gen))       # 2
print(next(gen))       # 3
# next(gen) -> StopIteration
```

| Feature | `return` | `yield` |
|---|---|---|
| **Execution** | Function ko **permanently terminate** karta hai aur value bhejta hai. | Function ko **pause** karta hai, value bhejta hai, aur next `next()` call pe **wahin se resume** karta hai. |
| **Local state** | Call stack destroy ho jaata hai. | Local variables aur instruction pointer **preserved** rehte hain. |
| **Returns** | Ek final value (e.g., poori `list` ek saath). | Ek **generator object** (lazy iterator). |
| **Count in function** | Normally 1 result return. | Multiple `yield` ho sakte hain (ya loop ke andar). |
| **Exhaustion** | Dobara call karo toh fresh start. | Ek baar loop/consume hone ke baad **exhaust** ho jaata hai (empty!). |

---

## 3. Generator Memory-Efficient Kyun Hota Hai?

Key concept: **Lazy Evaluation** (on-demand generation).

- **Normal `list` function:** Pehle **saare 1,000,000 items** compute karke ek saath RAM mein store karta hai → huge memory usage (ya `MemoryError`!).
- **Generator (`yield` ya `(x for x in ...)`):** Ek time pe **sirf ek item** compute karta hai, use caller ko deta hai, aur next item tabhi banata hai jab maanga jaaye → **$O(1)$ constant memory**!

```python
import sys

# List comprehension -> stores all 100,000 ints in RAM!
nums_list = [x * x for x in range(100_000)]

# Generator expression -> stores only tiny state!
nums_gen = (x * x for x in range(100_000))

print(sys.getsizeof(nums_list))  # ~800 KB+
print(sys.getsizeof(nums_gen))   # ~200 bytes!
```

### Real-World Use Case (Jo interview mein bolna chahiye!)
```python
# Reading a 10 GB log file safely without loading the whole file into RAM:
def read_errors(filepath):
    with open(filepath, "r", encoding="utf-8") as f:
        for line in f:              # file object itself is an iterator!
            if "ERROR" in line:
                yield line.strip()
```
*(Dusra classic use case: **infinite sequences** like Fibonacci stream ya pagination/API streaming.)*

---

## 4. Quick Interview Traps
- **Generator sirf ek baar iterate hota hai!**
  ```python
  g = (x for x in [1, 2, 3])
  print(list(g))   # [1, 2, 3]
  print(list(g))   # []  (exhausted!)
  ```
- **No indexing/len:** `g[0]` ya `len(g)` nahi chalta — kyunki items pehle se memory mein exist hi nahi karte.
- **`yield` vs `return` inside same generator:** Python 3 mein `return val` generator ke andar `StopIteration(val)` raise karta hai (generator terminate ho jaata hai).
