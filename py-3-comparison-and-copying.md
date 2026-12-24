# Comparison & Copying in Python — Fresher Interview Notes

Do super common interview questions yahan cover hote hain: **`==` vs `is`** aur **Shallow Copy vs Deep Copy**. Dono memory references se directly linked hain.

---

## 1. `==` vs `is`

| Operator | Kya compare karta hai? | Internally | Kab use karein? |
|---|---|---|---|
| **`==`** | **Value / Content equality** ("kya dono dikhne/value mein equal hain?") | Calls `__eq__()` | Numbers, strings, lists, dicts compare karne ke liye. |
| **`is`** | **Identity equality** ("kya dono exact **same object** in memory hain?") | Compares `id(a) == id(b)` | **`None` check** (`if x is None:` / `is not None`) ya singleton checks ke liye. |

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)  # True  (same values)
print(a is b)  # False (do alag list objects in memory)
print(a is c)  # True  (same object)
```

### Classic Interview Traps
1. **Why `if x is None:` instead of `if x == None:`?**
   - `None` Python mein ek **singleton** object hai. `is None` faster hai aur koi custom class `__eq__()` override karke galat result nahi de sakti.
2. **Integer caching trap (CPython):**
   ```python
   x = 256; y = 256
   print(x is y)   # True  (CPython caches -5 to 256)

   p = 1000; q = 1000
   print(p == q)   # True
   # p is q can be False (implementation-dependent — don't rely on `is` for ints/strings!)
   ```
   *(Golden rule: values ke liye `==`, `None`/identity ke liye `is`.)*

---

## 2. Shallow Copy vs Deep Copy (`copy` module)

Pehle yaad rakho: **`b = a` copy NAHI hai** — ye sirf ek naya reference (alias) hai same object ke liye.

### Shallow Copy (`copy.copy(obj)`, `lst[:]`, `lst.copy()`, `list(lst)`)
- **Outer container** ka naya object banata hai.
- Lekin uske andar ke **nested objects** ke **references hi copy** karta hai (shared rehte hain!).

```text
Original:  outer_1 [ ref_A,  ref_B ]
                       |       |
                       v       v
Shallow:   outer_2 [ ref_A,  ref_B ]   (nested objects SHARED!)
```

### Deep Copy (`copy.deepcopy(obj)`)
- Outer container **aur** uske andar ke **saare nested objects** recursively duplicate karta hai.
- Original aur copy **100% independent** hote hain (ek mein change karo toh dusre pe koi effect nahi).

```text
Original:  outer_1 [ ref_A ] ---> [ 1, 2 ]
Deep:      outer_2 [ ref_A2 ] --> [ 1, 2 ]  (totally separate copy!)
```

### Side-by-Side Code Proof (Most Asked!)

```python
import copy

original = [[1, 2], [3, 4]]

shallow = copy.copy(original)       # same as original.copy() or original[:]
deep = copy.deepcopy(original)

# 1. Outer list mein change (append)
shallow.append([5, 6])
print(original)   # [[1, 2], [3, 4]]   (unaffected!)

# 2. Nested list mein change!
shallow[0][0] = 99
print(original)   # [[99, 2], [3, 4]]  <-- ORIGINAL BHI CHANGE HO GAYA! (shared inner list)

deep[1][0] = 777
print(original)   # [[99, 2], [3, 4]]  <-- UNAFFECTED! (deep copy fully independent)
```

| Feature | Assignment (`b = a`) | Shallow Copy (`copy.copy`) | Deep Copy (`copy.deepcopy`) |
|---|---|---|---|
| **New outer object?** | No | Yes | Yes |
| **Nested objects copied?** | No (shared) | **No (shared)** | **Yes (recursively copied)** |
| **Speed & Memory** | Instant, zero copy | Fast, low memory | Slower, higher memory |
| **Kab use karein?** | Intentional alias | Flat lists/dicts (no nested mutables) | Nested structures (lists of dicts/lists, trees) jab full isolation chahiye |

**Bonus fresher trap — `[[0] * 3] * 3`:**
```python
grid = [[0] * 3] * 3   # TEENO rows SAME inner list ko reference karti hain!
grid[0][0] = 1
print(grid)            # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]  <-- BUG!

# Safe way (list comprehension):
grid = [[0] * 3 for _ in range(3)]
```
