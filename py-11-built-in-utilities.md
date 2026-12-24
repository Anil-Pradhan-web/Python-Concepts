# Built-in Utilities & Pickling — Python Fresher Interview Notes

Coding rounds aur practical Python questions mein ye 4 built-ins (**`map`**, **`filter`**, **`zip`**, **`enumerate`**) aur **`pickle`** bahut baar aate hain. Important nuance: **Python 3 mein `map`, `filter`, `zip` lazy iterators return karte hain (lists nahi)!**

---

## 1. Quick Overview Table

| Utility | Kya karta hai? | Returns |
|---|---|---|
| **`map(func, iter)`** | Har element par `func` apply karke transform karta hai. | Lazy `map` iterator |
| **`filter(func, iter)`** | Sirf un elements ko rakhta hai jinke liye `func(x)` truthy (`True`) ho. | Lazy `filter` iterator |
| **`zip(a, b, ...)`** | Multiple iterables ke elements ko index-wise pair (tuple) banata hai. | Lazy `zip` iterator |
| **`enumerate(iter, start=0)`** | Loop mein element ke saath **index** bhi deta hai. | Lazy `enumerate` iterator |

---

## 2. Examples & Key Gotchas

### `map()` — Transform every element
```python
nums = [1, 2, 3, 4]
squares = list(map(lambda x: x * x, nums))
# [1, 4, 9, 16]

# Built-in function ke saath clean example:
str_nums = list(map(int, ["10", "20", "30"]))  # [10, 20, 30]
```

### `filter()` — Keep matching elements
```python
nums = [1, 2, 3, 4, 5, 6]
evens = list(filter(lambda x: x % 2 == 0, nums))
# [2, 4, 6]

# Note: func=None dene se saari falsy values (0, "", None, False, []) hat jaati hain!
clean = list(filter(None, [0, 1, "", "hi", None, True]))
# [1, 'hi', True]
```

*(Interview opinion point: Modern Python mein simple cases ke liye **list comprehension** — `[x * x for x in nums if x % 2 == 0]` — zyada readable maana jaata hai. `map()`/`filter()` tab clean lagte hain jab already named function pass kar rahe ho, jaise `map(int, tokens)`.)*

### `zip()` — Pair iterables together
```python
names = ["Anil", "Riya", "Dev"]
scores = [85, 92]

print(list(zip(names, scores)))
# [('Anil', 85), ('Riya', 92)]  <-- SHORTEST iterable pe ruk jaata hai! ("Dev" dropped!)

# Python 3.10+ (PEP 618): length mismatch pe error raise karne ke liye!
# list(zip(names, scores, strict=True))  -> ValueError!

# Unzipping trick:
pairs = [('a', 1), ('b', 2)]
letters, digits = zip(*pairs)
# letters = ('a', 'b'), digits = (1, 2)
```

### `enumerate()` — Index + Value cleanly (Never use `range(len(...))`!)
```python
fruits = ["apple", "banana", "mango"]

for idx, fruit in enumerate(fruits, start=1):
    print(f"{idx}. {fruit}")
# 1. apple
# 2. banana
# 3. mango
```

**Trap:** `map`, `filter`, `zip`, `enumerate` sab **one-time lazy iterators** hain — ek baar `list()` ya loop se consume hone ke baad empty ho jaate hain!

---

## 3. Pickling & Unpickling (`pickle` module)

**Serialization / Deserialization** ka Python-specific tareeka:

- **Pickling (Serialize):** Python object (dict, list, custom class instance, ML model) ko **binary byte stream** mein convert karna taaki file mein save ya network pe bhej sako.
- **Unpickling (Deserialize):** Us binary byte stream ko wapas original **Python object** mein recreate karna.

```python
import pickle

data = {"name": "Anil", "scores": [90, 95]}

# 1. File based (binary mode 'wb' / 'rb' MANDATORY!)
with open("data.pkl", "wb") as f:
    pickle.dump(data, f)

with open("data.pkl", "rb") as f:
    loaded = pickle.load(f)

# 2. In-memory bytes
raw = pickle.dumps(data)      # 's' = string/bytes
restored = pickle.loads(raw)
```

*(Yaad rakhne ki trick: **`dump`/`load`** = file; **`dumps`/`loads`** = bytes in memory — same convention as `json` module!)*

### `pickle` vs `json` (Classic Interview Follow-Up!)

| Feature | `pickle` | `json` |
|---|---|---|
| **Format** | Binary (Python-only) | Text (human-readable, cross-language!) |
| **Supported types** | Almost any Python object (sets, tuples, custom classes, functions by ref). | Basic types only (`dict`, `list`, `str`, `int`, `float`, `bool`, `None`). |
| **Security** | **UNSAFE for untrusted data!** | Safe to parse. |
| **Use case** | Internal Python caching / saving trained objects you fully trust. | APIs, config files, web/mobile communication. |

> **CRITICAL Security Warning (Interview gold line!):**
> **Never unpickle untrusted data!** `pickle.load()` / `pickle.loads()` deserialization ke dauran **arbitrary Python code execute** kar sakta hai (Remote Code Execution vulnerability). External APIs/users ke liye hamesha `json` ya safe format use karo.
