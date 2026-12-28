# C++20 Memory Pool Allocator

A fixed-size memory pool in one C++ header. It reserves one block of memory up front, then hands out equal-sized slots from it instead of calling `new` every time.

## Why

Games create and destroy huge numbers of small objects, like bullets and particles. Going to the heap for each one is slow and scatters them around memory. A pool makes both steps a couple of pointer changes.

## Results

Time to create and destroy 100,000 60-byte objects, from one run on my PC (Release build):

| Method | Time |
|:--|--:|
| `new` / `delete` | 11.0 ms |
| **Memory pool** | **4.2 ms** |

That's about 2.6 times faster. Results change with the machine and compiler, so run it yourself. The pool's time includes setting it up.

![Benchmark output](preformance.png)

## How it works

Every free slot stores a pointer to the next free slot, so the free list needs no extra memory.

- `allocate()` takes the first free slot: O(1).
- `deallocate()` puts a slot back at the front of the list: O(1).
- `construct()` and `destroy()` do the same and also run the object's constructor and destructor.
- A C++20 concept checks at compile time that the type is big enough to hold a pointer.
- The pool can be moved but not copied, so two pools never free the same memory.

## Example

```cpp
#include "MemoryPool.hpp"

struct Particle {
    float x, y, z;
    float lifetime;
};

int main() {
    MemoryPool<Particle, 10000> pool;

    Particle* p = pool.construct();
    p->x = 10.0f;
    pool.destroy(p);
}
```

## Build and run

```bash
git clone https://github.com/09dylano-ux/cpp20-memory-pool-allocator.git
cd cpp20-memory-pool-allocator
cmake -B build
cmake --build build --config Release
```

Then run `MemoryPoolBenchmark` from the build folder. On Windows with Visual Studio it's in `build/Release`.

## Limits

- The size is fixed. When the pool is full, `allocate()` throws `std::bad_alloc`.
- It isn't thread-safe.
- It isn't a standard library allocator, so it doesn't plug into `std::vector`.
- Call `destroy()` on every object before the pool goes away. The pool frees its memory but doesn't run destructors for you.
