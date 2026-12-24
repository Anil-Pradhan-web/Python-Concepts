# Functions in Python — Fresher Interview Notes

Python functions interview mein sirf `def` syntax tak limited nahi hote — **mutable default argument trap**, **`*args` / `**kwargs`**, **lambda**, aur **comprehensions** almost har fresher round mein aate hain.

---

## 1. `*args` vs `**kwargs`

Variable number of arguments accept karne ke liye use hote hain (naam `args`/`kwargs` convention hai — magic actually `*` aur `**` symbols mein hai!).

| Feature | `*args` | `**kwargs` |
|---|---|---|
| **Accepts** | Extra **positional** arguments | Extra **keyword** (`key=value`) arguments |
| **Type inside function** | **`tuple`** | **`dict`** |
| **Use case** | Jab pata na ho kitne values aayenge (e.g., `sum_all(1, 2, 3, 4)`). | Optional config/settings pass karni hon ya decorators/wrappers mein forwarding. |

```python
def show_order(customer, *items, **details):
    print("Customer:", customer)  # "Anil"
    print("Items:", items)        # ('Pizza', 'Coke') -> tuple
    print("Details:", details)    # {'city': 'Delhi', 'cod': True} -> dict

show_order("Anil", "Pizza", "Coke", city="Delhi", cod=True)
```

**Parameter order rule (MUST remember):**
```python
def func(normal, default_val=10, *args, **kwargs):
    ...
```
*(Order: normal/positional → default → `*args` → `**kwargs`)*

**Bonus — Unpacking at call site:**
```python
nums = [1, 2, 3]
info = {"name": "Anil", "age": 22}
print(*nums)        # 1 2 3  (unpacks list as positional args)
greet(**info)       # greet(name="Anil", age=22)
```

---

## 2. Default Arguments Trap (Mutable Default Argument — #1 Python Gotcha!)

Ye Python interviews ka **sabse famous trap** hai!

```python
# BAD!
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item("a"))  # ['a']
print(add_item("b"))  # ['a', 'b']  <-- EXPECTED ['b'], GOT ['a', 'b']!
print(add_item("c"))  # ['a', 'b', 'c']
```

**Aisa kyun hua?**
- Python mein default argument value function **call** pe nahi, balki function **definition time** (`def`) par **sirf ek baar** evaluate hoti hai!
- Toh wo `[]` list ek hi shared object ban jaati hai aur har call mein wahi mutate hoti rehti hai.

**Correct Fix — `None` sentinel pattern:**
```python
# GOOD!
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []   # har call pe fresh list!
    bucket.append(item)
    return bucket

print(add_item("a"))  # ['a']
print(add_item("b"))  # ['b']
```

*(Note: Immutable defaults like `x=0`, `name=""`, `flag=False` completely safe hain.)*

---

## 3. Lambda Functions

Chhota, anonymous (bina `def` name ke), **single-expression** function:

```python
# Syntax: lambda arguments: expression
square = lambda x: x * x
print(square(5))  # 25

# Most real-world use: sorting / map / filter
students = [("Anil", 82), ("Riya", 95), ("Dev", 78)]
students.sort(key=lambda s: s[1], reverse=True)
# [('Riya', 95), ('Anil', 82), ('Dev', 78)]
```

**Limitations (Interview point):**
- Sirf **ek expression** allowed hai (implicitly return hota hai — `return` keyword invalid hai).
- Multi-line statements, loops, assignments (`x = 5`) inside lambda nahi chalte.
- Agar logic complex ho, readability ke liye normal `def` function likho.

---

## 4. List / Dict / Set Comprehensions

Loops ke comparison mein cleaner, concise, aur aksar thoda faster tareeka new collections banane ka.

### List Comprehension
```python
# Syntax: [expression for item in iterable if condition]
squares = [x * x for x in range(1, 6) if x % 2 == 0]
# [4, 16]

# With if-else (syntax flip note: if-else `for` se PEHLE aata hai!)
labels = ["even" if x % 2 == 0 else "odd" for x in range(4)]
# ['even', 'odd', 'even', 'odd']
```

### Dict Comprehension
```python
# Syntax: {key_expr: val_expr for item in iterable if condition}
square_map = {x: x * x for x in range(1, 5)}
# {1: 1, 2: 4, 3: 9, 4: 16}

# Swap keys and values
inverted = {v: k for k, v in square_map.items()}
```

### Set Comprehension (Bonus)
```python
unique_lengths = {len(word) for word in ["hi", "hello", "hey", "world"]}
# {2, 3, 5}
```

**Quick interview trap:**
- `(x * x for x in range(5))` **tuple comprehension NAHI hai** — wo **generator expression** hai (lazy iterator, memory efficient)! Actual tuple banane ke liye `tuple(x * x for x in range(5))` likho.
- Nested comprehensions readable tabhi tak rakho jab max 2 levels hon — zyada deep ho toh normal `for` loop better hai.
