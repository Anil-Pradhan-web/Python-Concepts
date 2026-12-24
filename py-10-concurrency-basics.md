# Concurrency Basics in Python — Fresher Interview Notes

Python backend/fresher interviews ka classic conceptual question: **"GIL kya hai?"** aur **"Multithreading vs Multiprocessing kab use karein?"** — crisp aur exact explanation dena bahut strong impression chhodta hai.

---

## 1. GIL (Global Interpreter Lock) Kya Hai?

**GIL** ek **mutex (global lock)** hai **standard CPython** interpreter mein jo guarantee karta hai ki **ek waqt mein sirf ek hi thread Python bytecode execute kare** — chahe tumhare system mein 8 ya 16 CPU cores hi kyun na hon!

```text
  CPU Core 1:  [ Thread 1 runs Python ]   (holds GIL)
  CPU Core 2:  [ Thread 2 WAITING...  ]   (cannot run Python bytecode)
  CPU Core 3:  [ Thread 3 WAITING...  ]   (cannot run Python bytecode)
```

### GIL Kyun Exist Karta Hai?
- CPython ki memory management **reference counting** par based hai (har object ka ek counter).
- Agar 2 threads ek saath same object ka reference count increment/decrement karte toh **race condition** se memory leak ya crash ho sakta tha.
- Ek single global lock (GIL) rakhna simple tha, single-threaded performance fast rakhta tha, aur C extensions ko integrate karna easy banata tha.

### Critical Nuances Interviewers Love
1. **GIL sirf standard CPython ki property hai** (Python language rule nahi — Jython/IronPython mein nahi tha).
2. **Modern Python update (PEP 703 — Bonus points!):**
   - **Python 3.13** ne optional **free-threaded (no-GIL)** build experimentally introduce kiya (`--disable-gil` / `python3.13t`).
   - **Python 3.14** mein free-threaded build **officially supported** optional build ban gaya (standard default build mein GIL abhi bhi enabled rehta hai).
3. **I/O ke time GIL release ho jaata hai!**
   - Jab thread file read, network/API call, DB query, ya `time.sleep()` ka wait kar raha hota hai, wo GIL release kar deta hai — isliye dusra thread aaram se chal sakta hai!
   - *(Isi tarah kuch C libraries jaise NumPy heavy C math ke dauran GIL release kar deti hain.)*

---

## 2. Multithreading vs Multiprocessing

| Feature | Multithreading (`threading`) | Multiprocessing (`multiprocessing`) |
|---|---|---|
| **Runs on** | Single process, multiple threads (shares **1 GIL** in standard CPython). | Multiple independent processes (**har process ka apna Python interpreter & apna GIL!**). |
| **Memory** | **Shared memory** (same Heap — fast sharing, par race condition risk → use `Lock`). | **Separate memory** per process (safe isolation; data share karne ke liye Queue/Pipe/IPC chahiye). |
| **Overhead** | Lightweight (fast creation, low memory). | Heavy (higher RAM & startup cost). |
| **True CPU Parallelism?** | **No** (standard CPython mein CPU-bound tasks sequential/context-switching chalte hain). | **Yes** (multi-core CPU par truly parallel!). |
| **Best For** | **I/O-bound tasks** | **CPU-bound tasks** |

---

## 3. I/O-bound vs CPU-bound (Decision Cheat Sheet)

### I/O-bound Tasks → **Multithreading** *(or `asyncio`)*
- Program mostly **external wait** mein time bitata hai (CPU idle rehta hai).
- Examples: Web scraping, calling 50 REST APIs, downloading files, database queries, reading/writing disk.
- Kyun chalta hai fast? Wait time mein thread GIL release kar deta hai → dusra thread apni request bhej deta hai!

### CPU-bound Tasks → **Multiprocessing**
- Program mostly **heavy computation** karta hai (CPU 100% busy).
- Examples: Image/video processing, crunching huge datasets, encryption, prime number calculation, ML preprocessing.
- Kyun threading slow hoti hai? Standard CPython mein GIL ki wajah se ek hi thread bytecode chalata hai — upar se context-switching overhead ke karan kabhi-kabhi single thread se bhi slow ho jaata hai!
- Multiprocessing alag processes banake alag CPU cores use karta hai → true speedup!

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# I/O-bound example (network/API calls)
with ThreadPoolExecutor(max_workers=5) as ex:
    results = list(ex.map(fetch_url, urls))

# CPU-bound example (heavy math)
if __name__ == "__main__":  # Windows pe multiprocessing ke liye MANDATORY guard!
    with ProcessPoolExecutor() as ex:
        results = list(ex.map(heavy_compute, numbers))
```

*(Quick extra note: **`asyncio`** single-threaded cooperative concurrency hai — thousands of concurrent I/O operations (like FastAPI / async HTTP clients) ke liye threads se bhi lighter aur cleaner hota hai.)*

---

## Quick Fresher Interview Check
- **"What is the GIL?"** → Mutex in standard CPython allowing only one thread to execute Python bytecode at a time.
- **"Does GIL affect I/O-bound threads?"** → Much less, because threads release the GIL while waiting on I/O.
- **"How do you bypass GIL for CPU-bound work?"** → Use `multiprocessing` (or C-extension libraries like NumPy, or the optional free-threaded build in Python 3.13/3.14).
- **"Why `if __name__ == '__main__':` with `multiprocessing`?"** → Especially on Windows/macOS (`spawn` start method), naya child process script ko dobara import karta hai — guard ke bina infinite process spawning loop ho jaayega!
