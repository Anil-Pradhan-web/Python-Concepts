# Core Data Types & Structures — Python Fresher Interview Notes

Python ke 4 main built-in collections — **`list`**, **`tuple`**, **`set`**, aur **`dict`** — har interview aur coding round ka base hain. Interviewer sirf definition nahi, **kab kaunsa use karein** aur **time complexity trade-offs** dekhta hai.

*(Quick context on primitive/basic types: `int`, `float`, `bool`, `str`, `NoneType`, `complex`, `bytes`. Aur yaad rakhna: `bool` internally `int` ka subclass hai — `True == 1`, `False == 0`!)*

---

## 1. `list` vs `tuple` vs `set` vs `dict`

| Feature | `list` | `tuple` | `set` | `dict` |
|---|---|---|---|---|
| **Syntax** | `[1, 2, 3]` | `(1, 2, 3)` | `{1, 2, 3}` | `{"a": 1, "b": 2}` |
| **Empty creation** | `[]` or `list()` | `()` or `tuple()` | **`set()`** *(NOT `{}` — wo empty dict hai!)* | `{}` or `dict()` |
| **Mutable?** | **Yes** | **No** (Immutable) | **Yes** (elements hashable hone chahiye) | **Yes** (keys hashable, values anything) |
| **Ordered?** | **Yes** (insertion order) | **Yes** (insertion order) | **No** (unordered) | **Yes** (insertion order guaranteed since **Python 3.7+**) |
| **Duplicates?** | **Allowed** | **Allowed** | **Not allowed** (auto-dedup) | Duplicate **keys not allowed** (overwrites); duplicate **values allowed** |
| **Indexing / Slicing?** | **Yes** (`lst[0]`, `lst[::-1]`) | **Yes** (`t[0]`) | **No** (not subscriptable!) | Access by **key** (`d["a"]`) |
| **Lookup (`x in ...`)** | **$O(n)$** | **$O(n)$** | **$O(1)$ avg** (hash table) | **$O(1)$ avg** (keys hash table) |
| **Dict key ban sakta hai?** | **No** (unhashable) | **Yes** *(if saare elements hashable hon)* | **No** *(use `frozenset`)* | **No** |

---

## 2. Quick Mental Model & Code

```python
nums = [10, 20, 20, 30]         # list: duplicates OK, modify OK
coords = (28.6, 77.2)           # tuple: fixed record / coordinate
unique = {10, 20, 20, 30}       # set -> {10, 20, 30}
user = {"name": "Anil", "age": 22}  # dict: key -> value mapping

# Classic empty set trap!
a = {}        # <class 'dict'>  <-- NOT a set!
b = set()     # <class 'set'>
```

---

## 3. Kab Kaunsa Use Karein? (Interview Decision Guide)

- **`list`:** Ordered sequence jisme items add/remove/sort karne hon ya duplicates allowed hon (e.g., cart items, scores).
- **`tuple`:** Fixed data jo change nahi hona chahiye (e.g., `(lat, lon)`, RGB color `(255, 0, 0)`, function se multiple return values, `dict` keys). Memory thodi kam leta hai aur `list` se slightly faster hota hai.
- **`set`:** Duplicates hatane hon, fast membership check (`if x in seen:`) chahiye ho, ya math operations (union `|`, intersection `&`, difference `-`) karne hon.
- **`dict`:** Fast key-based lookup, caching/memoization, frequency counting, JSON-like structured data.

---

## 4. Classic Fresher Interview Traps

1. **Single-element tuple trap:**
   ```python
   x = (5)     # int! (sirf parentheses grouping hai)
   y = (5,)    # tuple! (comma zaroori hai)
   ```
2. **Tuple ke andar list:** Tuple khud immutable hai (uske references replace nahi ho sakte), par agar uske andar ek mutable `list` hai toh us list ko modify kar sakte ho:
   ```python
   t = (1, [2, 3])
   t[1].append(4)  # Works! t becomes (1, [2, 3, 4])
   # Note: aisa tuple unhashable hota hai -> dict key nahi ban sakta!
   ```
3. **Dict safe lookup:** `d["missing"]` gives `KeyError`. Safe way: `d.get("missing", default_val)` → returns `None` ya default value bina crash ke.
4. **Set vs Dict order trap:** `set` ka order kabhi rely mat karo. `dict` Python **3.7+** mein officially insertion order preserve karta hai (3.6 mein CPython detail tha).
5. **List append vs extend:**
   ```python
   a = [1, 2]; a.append([3, 4])   # [1, 2, [3, 4]] (single item added)
   b = [1, 2]; b.extend([3, 4])   # [1, 2, 3, 4]   (elements unpacked & added)
   ```
6. **`True` and `1` in a set/dict:**
   ```python
   {1, True, 0, False}  # {0, 1} kyunki 1 == True aur hash(1) == hash(True)!
   ```
