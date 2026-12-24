# Mutability in Python — Fresher Interview Notes

Python mein sab kuch **object** hai, aur variables boxes nahi balki **labels / references (name tags)** hote hain jo objects ko point karte hain. Mutability ka seedha matlab hai: **kya object banne ke baad usi memory address pe uski value change ho sakti hai?**

---

## 1. Mutable vs Immutable Objects

| Category | Types | Behaviour |
|---|---|---|
| **Mutable** (Changeable in-place) | `list`, `dict`, `set`, `bytearray`, custom objects (by default) | Same memory address (`id()`) pe contents modify ho sakte hain. |
| **Immutable** (Cannot be changed in-place) | `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`, `complex`, `None` | "Modify" karne par hamesha **naya object** naye memory address par banta hai. |

---

## 2. Memory par Effect (`id()` se Proof)

### Immutable Example (`int` / `str`)
```python
x = 10
print(id(x))   # e.g., 1407...100

x = x + 5      # 10 change nahi hua! Naya object 15 bana aur 'x' ab usse point kar raha hai
print(id(x))   # e.g., 1407...260  (DIFFERENT id!)
```

```text
Before:   x ------> [ 10 ]  (id: 100)
After:              [ 10 ]  (id: 100, refcount drops)
          x ------> [ 15 ]  (id: 260, NEW object)
```

### Mutable Example (`list`)
```python
a = [1, 2]
b = a          # dono SAME list object ko point kar rahe hain (aliasing!)
print(id(a))   # e.g., 2100

b.append(3)    # in-place modification — koi naya object nahi bana!
print(id(b))   # 2100  (SAME id!)
print(a)       # [1, 2, 3]  <-- 'a' bhi change ho gaya!
```

```text
  a ---+
       +---> [ 1, 2, 3 ]  (id: 2100, modified in-place!)
  b ---+
```

**Note:** Agar `b = [9, 9]` likh diya (reassignment, not mutation), toh `b` naye object ko point karega aur `a` `[1, 2, 3]` hi rahega.

---

## 3. Kyun Matter Karta Hai? (4 Real Impacts)

1. **Function arguments ("Pass by Object Reference / Assignment"):**
   - Python na pure pass-by-value hai na pure pass-by-reference — ye **pass-by-object-reference** (call by sharing) hai.
   - Agar function ko **mutable** `list`/`dict` pass karo aur andar `.append()` karo → caller ka original object **modify hoga**.
   - Agar **immutable** `int`/`str` pass karo aur andar `x += 1` karo → local label reassign hota hai, caller ka variable **unchanged** rehta hai.
   ```python
   def add_item(lst):
       lst.append(99)  # caller ki list mutate hogi!

   def add_one(n):
       n += 1          # naya int bana; caller ka n safe hai!
   ```
2. **Dictionary Keys & Set Elements (Hashability):**
   - Hash table ke liye key ka `hash()` lifetime mein change nahi hona chahiye. Isliye **immutable/hashable** types (`int`, `str`, `tuple` of immutables) keys ban sakte hain; `list`, `dict`, `set` **nahi** (`TypeError: unhashable type`).
3. **Aliasing Bugs:** `b = a` copy nahi banata — dono same mutable object share karte hain!
4. **String loop performance:** Repeated `s = s + "x"` har iteration mein naya `str` object banata hai → use `"".join(parts)` instead!

---

## 4. Subtle Interview Traps

- **Small-integer caching & string interning:** CPython chhote integers (`-5` to `256`) aur kuch identifier-like strings ko reuse (cache) karta hai. Isliye kabhi-kabhi `x = 100; y = 100; x is y` `True` dikhta hai — par ispe rely mat karna!
- **`+=` on `list` vs `tuple`:**
  ```python
  lst = [1, 2]; old_id = id(lst)
  lst += [3]            # list.__iadd__ -> in-place mutate! id SAME rahega!
  print(id(lst) == old_id)  # True

  tup = (1, 2); old_id = id(tup)
  tup += (3,)           # tuple immutable hai -> NAYA tuple banega!
  print(id(tup) == old_id)  # False
  ```
- **Classic trick:**
  ```python
  t = (1, [2, 3])
  t[1] += [4]
  # Raises TypeError: 'tuple' object does not support item assignment
  # PAR t[1] phir bhi [2, 3, 4] ho chuka hota hai! (pehle list extend hui, phir tuple reassign fail hua)
  ```
