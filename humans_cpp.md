# A practical guide to modern C++

Start with ordinary values, small functions, and containers that manage their own storage. Add a more complicated feature when you can name the behavior you need from it. This guide uses C++20 unless a feature is marked otherwise. In the examples, `T` stands for an element type, such as `int`, and `N` stands for a fixed number of elements. In a result type, `E` stands for the error type.

For a first pass, learn how to choose a type, store a value, and decide who owns it. Then use the worked example to practice specifying and testing an operation. Return to generic code, threading, and specialized tools when a design calls for them. Language features describe what C++ can express. Names beginning with `std::` generally identify reusable tools in its standard library.

## Choose features that express the promise

| Decision | Reach for | Avoid by default |
|---|---|---|
| Which states are possible? | Use a `struct` for fields callers may change independently. Use a `class` with private fields when changes must preserve a relationship. Use `enum class` when exactly one named choice applies, or `std::variant` when the choices carry different types of data. | Several true-or-false flags that allow impossible combinations, such as a result marked both pending and complete. |
| What stays fixed? | Initialize values before use. Use `const` for a value you will leave unchanged, `constexpr` for a constant needed during compilation, and `static_assert` for a condition the compiler must check. | Text-replacement macros for ordinary constants or functions. Check range and units before converting a number. Writing a cast does not check whether the value fits. |
| How can the operation fail? | Use `std::optional<T>` when absence explains the outcome. Use `std::expected<T, E>` (C++23) when the caller should receive either a value or a reason for failure. An exception lets a failure travel to an enclosing handler when the current operation cannot finish. Follow the project's error policy. Use `[[nodiscard]]` to request a warning when a caller discards an important result. | Returning a special value that could also be a valid result, or silently ignoring a failure. |
| How should behavior be reused? | Start with an ordinary function or an object containing other objects. Use a template when the same operation applies to several types or capacities. Use a virtual function when the actual object must determine which implementation runs. | Building a family of derived classes to share a few lines, or writing a template before you know what needs to vary. |

## Choose a container by the work it must do

| What you need | What to use | Where it can go wrong |
|---|---|---|
| Store items in order | Start with `std::vector<T>` if the length can change. Use `std::array<T, N>` if the length is fixed when you build the program. For ordinary element types, both store elements consecutively. One exception is the space-saving specialization of `std::vector<bool>`, which can pack several values into a single byte. | A vector may move its elements when it grows. An address saved before the move is then unusable. Calling `reserve(10)` on an empty vector leaves it empty. It sets aside room for at least ten items. |
| Keep or inspect text | Use `std::string` to keep your own text. Use `std::string_view` to read existing text. For other sequences stored next to each other, `std::span<const T>` gives read-only access to the elements and their count. | A view borrows storage. Its owner must keep that storage alive and in place for every use. Returning a view into a local string leaves the caller with a view into destroyed storage. |
| Find something by a key | A `std::map` associates each key with a value. A `std::set` stores unique keys. Both keep the keys in order. Consider `std::unordered_map` or `std::unordered_set` when exact lookup matters and order does not. | The unordered versions can take longer for some keys than others. For a handful of items, try a vector and a straightforward search first. |
| Control which item comes out next | Use `std::queue` for oldest first, `std::stack` for newest first, or `std::deque` to add and remove items at either end. | If you promise a maximum size, enforce it and decide what happens when the container is full. |
| Transfer individual items between lists | Consider `std::list` when you already know the positions and need to transfer items between compatible lists while preserving their addresses. | Frequent insertions alone are a poor reason to choose a list. Finding the insertion point can require walking past every preceding item. |

## Decide who owns each resource

An **owner** is responsible for keeping a resource alive and releasing it. A **borrower** may use the resource for an agreed time. First try storing an object directly in a local variable or inside the object that owns it.

- **One independent owner:** Use `std::make_unique<T>(...)` to create an object managed by `std::unique_ptr<T>`. Ownership can move to another part of the program. Use `std::shared_ptr<T>` when several owners each need the object to stay alive until they release their share. Several readers can borrow from one owner.
- **Function inputs:** Pass a small value such as an integer directly. Use `const T&` to read an existing object without copying it and `T&` when the function may change it. Use `T*` for a borrowed object that may be absent, represented by `nullptr`. Return a value when the caller should keep the result.
- **Cleanup:** Give a resource to an object whose destructor releases it. A destructor is the function C++ runs when an object's lifetime ends. An ordinary local object's lifetime ends when execution leaves its block, including through an early return. A class containing a vector can usually rely on the vector to handle copying, moving, and cleanup.
- **Avoid manual ownership in everyday code:** Scattered pairs of `new` and `delete` make cleanup depend on remembering every exit. When wrapping a resource identified by a plain integer, remember that moving the integer leaves its old value intact. Make the transfer leave exactly one owner responsible for closing the resource. If the caller must know whether a final write succeeded, provide an explicit operation that can report the result.

## Everyday language choices

| When writing… | Use and reason | Watch for |
|---|---|---|
| A declaration | Give the variable its first meaningful value where you declare it. For a numeric variable, `{}` initializes it to zero. For a class, check what empty braces construct. Braces catch many conversions that discard information. | Braces can select a different constructor. `std::vector<int> a(3, 7)` makes three sevens. `std::vector<int> b{3, 7}` makes two elements. |
| A name for a type | Use `using` for a shorter spelling. Use a small wrapper type when two quantities must stay distinct. | Two aliases for `double` still accept each other's values. For time, `std::chrono::duration` can carry the unit in the type. |
| A local with an obvious type | Use `auto` when the initializer makes the meaning clear. Use `const auto&` to inspect an existing large object. Structured bindings give names to parts, as in `for (const auto& [key, value] : entries)`. | Plain `auto` usually makes a copy of an existing object. Spell out the type when a conversion or unit is important. |
| Arithmetic | Use integers for exact counts and floating point for approximate quantities. Check denominators, conversion ranges, and rounding. Choose a tolerance from the accuracy the application needs. | Integer division discards the fractional part. Signed integer overflow has no guaranteed result. Unsigned subtraction wraps, so check the ordering before subtracting sizes. |
| Decisions and loops | Use a range-based `for` when visiting elements and an index when the position matters. Use `switch` for a choice among named states. Return early when an input cannot be handled. | Missing a case when a new state is added. Enable warnings for missed cases. Use `[[fallthrough]]` when continuing into the next case is intentional. |
| A function | Give it one observable purpose. Use overloads for the same operation on different types. Use a named parameter object when arguments of the same type are easy to reverse. | Default arguments can hide a consequential choice. A long sequence of boolean arguments is a reason to revisit the interface. |
| Access by position | For a vector, `at(i)` checks the position and throws on failure. Use `operator[]` when the caller or surrounding loop establishes the position is valid. | In C++20 an out-of-range vector subscript has no guaranteed behavior. Empty containers have no first or last element. |

## Understand construction, copying, and moving

A constructor establishes the starting state. Initialize members in the constructor's initializer list. Members are constructed in their declaration order and destroyed in reverse order. Declare an owner before a member that depends on it. Use `explicit` on a converting constructor unless passing the source value wherever the new type is expected should be allowed.

A copy creates another value according to the type's rules. A move allows resources to transfer. `std::move(x)` merely makes a move operation eligible. The selected constructor or assignment does the work. For a moved-from standard container, assign a new value, destroy it, or use an operation whose requirements you can still meet. Do not assume it is empty. Return an ordinary local result by name so the compiler can construct it directly for the caller.

Use `= default` when the generated operation has the intended meaning and `= delete` to forbid an operation, such as copying a unique handle. When writing a destructor or a copy or move operation yourself, review all five together: destruction, copy construction, copy assignment, move construction, and move assignment. `noexcept` promises that an exception cannot escape normally. Breaking that promise terminates the program. It says nothing about speed or blocking.

## Apply operations to collections

An iterator identifies a position in a collection. The usual range runs from the first position up to, but excluding, the end position. A search such as `std::ranges::find` returns the end position when it finds no match. Check it before reading the element. Insertion, removal, or reallocation can invalidate saved positions. Check the rules of the container and operation.

Choose an algorithm whose name states your intent. Use `std::ranges::find` to locate a value, `std::ranges::sort` to order a sequence, and `std::erase_if` to remove matching elements from a supported container. A sorting comparison must consistently answer “does the first value belong before the second?” Values tied under your ordering must compare false in both directions. For example, sorting integers with `<=` breaks this rule because it places an integer before itself.

A lambda is a short function defined where it is used. Name its captures explicitly when it depends on surrounding variables. Capturing by reference borrows the original. A callback stored for later may outlive it. Use a named function when the operation needs explanation or reuse. Use `std::function` when one stored callback must accept several kinds of callable objects. Storing the callback may allocate memory. A function pointer suffices for a plain function with a matching signature.

Filtered and transformed views can express a series of operations without building intermediate collections. Many do their work as you visit elements. Check what they borrow and whether repeated visits repeat an expensive calculation. A direct loop is often easier to inspect when the operation changes several pieces of state.

## Use richer types when they remove ambiguity

- Prefer a named record when its fields have distinct meanings. A `std::pair` works well for familiar pairs such as a key and value. A long `std::tuple` asks readers to remember what each position means.
- For a fixed set of different value types, `std::variant` records which one is present. `std::visit` applies an operation to the active value. Reserve `std::any` for interfaces whose possible types genuinely cannot be listed in advance. The caller then needs a way to identify the stored type.
- For an open-ended family of implementations, use a small base class with virtual functions. Mark replacements `override` so the compiler checks their signatures. If callers delete derived objects through a base pointer, give the base a public virtual destructor so the derived object is also cleaned up. Passing a derived object by base value copies only the base part.
- Overload an operator when readers can predict its meaning. Equality should represent the equality your type promises. Defaulted comparisons compare the relevant base classes and members in declaration order. Use a named operation for effects such as saving data or changing external state.

## Worked example: test both sides of a boundary

For each public operation, write down when it succeeds, when it refuses, and what remains true afterward. Test the last accepted case, the first rejected case, and the next valid operation. Use ordinary checks for bad input. Use `assert` to check a fact you believe the code already guarantees. Assertions can be disabled, so required work belongs outside them.

**Example.** A slot holds one integer. Zero is a valid entry. A write to an occupied slot must fail and preserve the unread value. Taking the entry makes room for another.

```cpp
#include <cassert>
#include <optional>
#include <utility>

class ReadingSlot {
public:
    [[nodiscard]] bool try_store(int reading) noexcept {
        if (pending_.has_value()) {
            return false;
        }
        pending_ = reading;
        return true;
    }

    [[nodiscard]] std::optional<int> take() noexcept {
        return std::exchange(pending_, std::nullopt);
    }

private:
    std::optional<int> pending_;
};

int main() {
    ReadingSlot slot;
    const auto initially_empty = slot.take();
    const bool accepted_zero = slot.try_store(0);
    const bool accepted_second = slot.try_store(17);
    const auto retained = slot.take();
    const auto after_take = slot.take();
    const bool accepted_again = slot.try_store(23);
    const auto next = slot.take();

    assert(!initially_empty);
    assert(accepted_zero && !accepted_second);
    assert(retained == 0 && !after_take);
    assert(accepted_again && next == 23);
}
```

In `take()`, `std::exchange` replaces the stored entry with `std::nullopt` (empty) and returns the previous entry. The test checks two outcomes. The second write must report failure, and the next read must still return zero. A function that returned false but overwrote the entry would pass the first check and fail the second. Run this test with assertions enabled.

## Write generic and compile-time code deliberately

A template describes code for several types or fixed values. Start with a concrete function and identify what is actually allowed to vary. A C++20 concept states the operations a type must support. Use `requires` when naming that requirement makes a public template easier to call correctly. Expressing that a type can be compared does not establish that its comparison is logically consistent.

Use `constexpr` for a calculation that can run during compilation and can also run with ordinary inputs. Use `consteval` when calls must be evaluated during compilation. Use `if constexpr` to select an implementation based on a compile-time condition. Reserve type traits and `decltype` (asking the compiler for the type of an expression) for code that genuinely depends on the answer.

In a generic wrapper that must preserve whether a caller supplied a reusable value or a value available for moving, learn forwarding references and `std::forward` together. For ordinary application functions, value and reference parameters usually make ownership clearer.

## Organize a program that spans files

Put related public names in a namespace. A header tells callers what they can use. Put ordinary function implementations in a source file unless callers need the definition, as with many templates. Include the headers you use directly. Use an include guard to prevent a header from being processed twice in one compilation. Avoid `using namespace` in a public header because it changes how other people's names are resolved.

For definitions shared through headers, understand `inline`: it permits matching definitions in several separately compiled files under the language's rules. It does not promise a faster function call. C++20 modules provide explicit imports and exports. Adopt them when the project's build tools and distribution requirements support them.

Keep changing state out of global variables where practical. Passing it to the operation makes dependencies and tests easier to see. A function-local `static` lives across calls. Safe first-time initialization does not synchronize subsequent changes. `thread_local` gives each thread its own instance and requires a plan for collecting or clearing per-thread state.

## Use threads when work must overlap

A thread is a sequence of instructions that can run alongside another. Start with one thread. Add a worker when it serves a specific goal, such as keeping an interface responsive during a slow operation. If the goal is speed, measure the whole operation before and after. Waiting for a lock or copying work between threads can consume the time you hoped to save.

| Decision | Use | Common mistake |
|---|---|---|
| Who owns the worker? | Prefer `std::jthread` (C++20) for a worker whose lifetime belongs to an object or block. If the object still owns a joinable thread, its destructor requests a stop and waits for that thread to finish. | Assuming a stop request interrupts the worker. To respond to that request, the worker can check its `std::stop_token`. If it is blocked in a wait, it also needs a way to wake. Avoid `detach()` as a default because it separates the running work from the object that tracked it. |
| Who owns the inputs? | Pass small inputs by value. Move a container into the worker when it should take ownership. Borrow only when you can show the data stays alive until the last use. | Capturing local variables by reference in work that can outlive the function. A `shared_ptr` can keep an object alive, but concurrent changes to its contents still need coordination. |
| Which values must agree? | Protect related values with the same `std::mutex`. Every thread that reads or changes them must follow the same locking rule. Use a named `std::lock_guard` for a simple block or `std::scoped_lock` to acquire several distinct mutexes together. | Checking whether a queue is empty, unlocking it, then locking again to remove an item. Another worker can take the last item between those steps. Check and remove under one lock, then process the item after releasing it. |
| How should a worker wait? | Use `std::condition_variable` with a `std::unique_lock` and a condition such as “work is available or the queue is closed.” Waiting releases the mutex and reacquires it before checking again. Change the shared state under the same mutex and notify waiting workers. | Treating a notification as a stored event. Keep the fact that matters in the shared state. A worker may start waiting after the notification or wake while the queue is still empty. |
| Does one value stand alone? | Use `std::atomic` for a simple independent value, such as a count of completed jobs. Use `++count` for an indivisible increment. | Reading the count and writing back one more as two separate operations can lose an update. For a count that must agree with a separate collection, protect both together. Reserve custom lock-free algorithms for a measured need. |

**Choose a shutdown promise.** For a queue that must finish accepted work, closing it means you must refuse new work, wake all waiting workers, and let them finish the queued items before exiting. Release the queue mutex before waiting for workers to finish. Keep the queue and its mutex alive until every worker has stopped. Test closing an empty queue, closing with work pending, and submitting after closure. During normal shutdown, verify that every accepted item is removed once and that rejected items stay out. If processing can fail after removal, define separately how to report the failure or retry the work.

## Know the specialized tools before reaching for them

| Feature | A reason to use it | Cost or boundary |
|---|---|---|
| Exception handling | Catch by reference at a point that can recover or translate the error. Use `throw;` to pass on the current exception. | Catching and continuing requires knowing what state survived the failure. Keep destructors safe during cleanup. |
| Futures and coroutines | A future carries an eventual result or exception. A coroutine can suspend a function and resume it later. | A coroutine does not start a thread by itself. Identify who resumes it and what must stay alive across suspension. |
| Thread coordination | A semaphore counts available permits, a latch waits for a count to reach zero once, and a barrier allows repeated rounds of waiting. | Pick the one whose counting or waiting rule matches your operation. A mutex is still appropriate for protecting related changing values. |
| Custom memory management | A memory resource from `std::pmr` can supply storage to a group of compatible containers. | The resource must outlive its users. Measure before adding a custom allocator. Reserve placement construction and manual lifetime management for code that needs to own raw storage. |
| Casts and byte access | Use an explicit checked conversion for a change of range or unit. `dynamic_cast` checks a conversion within a polymorphic class family. `std::bit_cast` copies the bit representation between same-size types that can be copied byte for byte. | `static_cast` does not check numeric range. `reinterpret_cast` does not create a valid object at an arbitrary address. Reserve raw unions, pointer arithmetic, and representation tricks for reviewed boundaries. |
| Interoperation and platform code | `extern "C"` gives declarations C language linkage. Keep translation to external types in a small boundary layer. | Agree on layout, sizes, ownership, and how failures cross the boundary. Linkage alone cannot make an arbitrary C++ type usable from C. |
| Macros and conditional compilation | Use preprocessor conditions for supported platforms or optional build features. | Prefer typed constants, functions, and templates for everyday values and operations. Macros substitute text and can evaluate an argument more than once. |
| Advanced atomics and `volatile` | Atomics can coordinate individual operations across threads. Specialized memory-order choices require a specific ordering argument. | `volatile` does not synchronize threads. Start with a mutex for multi-step changes and the default ordering for ordinary atomics. |

## Recognize the rest of the standard library

Use `std::chrono::steady_clock` for elapsed time and a wall clock for calendar timestamps. Use `std::filesystem::path` to compose paths. Check the result of each operation that opens or modifies a file. An existence check cannot ensure that a file will still be present on the next call. Use streams when formatted input or output fits the task. Use `std::from_chars` for numeric parsing when you want explicit error and stopping positions. Check both if the entire input must be a number.

For additional containers, `std::priority_queue` serves the highest-priority element first, `std::bitset<N>` stores a fixed group of bits, and the multi-key map and set variants allow equivalent keys. For specialized work, learn the relevant library as a unit: numeric algorithms and mathematical functions, random engines and distributions, regular expressions, text formatting, or calendar calculations. For UTF-8 text, `std::string::size()` counts bytes. A single visible character can occupy several bytes.

## Before you finish

Ask who owns the data, what happens at the limit, and whether retrying after failure could repeat an action. Document the answers a caller needs. Check warnings, exercise both success and failure, and measure a representative workload before claiming a speed improvement. A fixed array of strings fixes the number of strings. Assigning longer text to one string can still require more memory.

**Practice.** Change the slot to overwrite an unread entry. Rewrite the promise and the test first. Decide whether the caller should be told that a replacement occurred.
