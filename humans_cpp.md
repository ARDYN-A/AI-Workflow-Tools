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

## Runnable examples

Start with the first four. The shorter reference programs that follow cover specialized topics. Each program is independent. Copy each labeled file in a group into the same directory. Keep assertions enabled. A successful run exits silently.

For a single source file, build and run it as follows, substituting its filename. Use C++23 for the port parser. Multi-file commands appear with their examples.

```sh
clang++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -pthread labels.cpp -o example
./example
```

### Count labels and borrow the sorted names

The map counts labels and already visits them in key order. Borrow the nonempty keys directly. The test gives the map unsorted input and checks the exact output order, duplicate count, and empty-input case.

**labels.cpp**

```cpp
#include <array>
#include <cassert>
#include <map>
#include <span>
#include <string>
#include <string_view>
#include <vector>

using Labels = std::span<const std::string>;
std::map<std::string, int> tally(Labels labels) {
    std::map<std::string, int> counts;
    for (const auto& label : labels) ++counts[label];
    return counts;
}

int main() {
    const std::array<std::string, 4> input{"red", "", "blue", "red"};
    const auto counts = tally(input);
    std::vector<std::string_view> names;
    for (const auto& entry : counts) {
        if (!entry.first.empty()) names.push_back(entry.first);
    }
    const std::vector<std::string_view> expected{"blue", "red"};
    assert(names == expected);
    assert(counts.at("red") == 2 && counts.at("blue") == 1);
    assert(tally({}).empty());
}
```

### Read a port number

C++23. Parse the whole string and check the range before converting. Compare 65535, 65536, and a number followed by an unexpected letter. Each failure gives the caller a reason.

**port.cpp**

```cpp
#include <cassert>
#include <charconv>
#include <cstdint>
#include <expected>
#include <string_view>
#include <system_error>

enum class ParseError { bad_text, outside_range };
struct Port {
    std::uint16_t number;
    bool operator==(const Port&) const = default;
};

[[nodiscard]] std::expected<Port, ParseError> parse_port(std::string_view text) {
    if (text.empty()) return std::unexpected(ParseError::bad_text);
    unsigned value{};
    const char* end = text.data() + text.size();
    const auto [next, error] = std::from_chars(text.data(), end, value);
    if (next != end || error == std::errc::invalid_argument)
        return std::unexpected(ParseError::bad_text);
    if (error == std::errc::result_out_of_range || value == 0 || value > 65535)
        return std::unexpected(ParseError::outside_range);
    return Port{static_cast<std::uint16_t>(value)};
}

int main() {
    assert(parse_port("1") == Port{1});
    assert(parse_port("65535") == Port{65535});
    assert(parse_port("65536").error() == ParseError::outside_range);
    assert(parse_port("0").error() == ParseError::outside_range);
    assert(parse_port("12x").error() == ParseError::bad_text);
    assert(parse_port("").error() == ParseError::bad_text);
}
```

### Apply edits after transferring ownership

An editor can move its document to a new owner. Appending, clearing, and inspecting it have distinct meanings. The old editor rejects edits after the transfer. This example uses a separate allocation to teach transfer; a plain string member suffices when the document always stays inside its editor.

**edits.cpp**

```cpp
#include <cassert>
#include <memory>
#include <string>
#include <utility>
#include <variant>

struct Append { std::string text; };
struct Clear {};
using Edit = std::variant<Append, Clear>;

struct Apply {
    std::string& document;
    void operator()(const Append& edit) const { document += edit.text; }
    void operator()(Clear) const { document.clear(); }
};

class Editor {
public:
    explicit Editor(std::string text)
        : text_(std::make_unique<std::string>(std::move(text))) {}
    Editor(Editor&&) noexcept = default;
    Editor& operator=(Editor&&) noexcept = default;
    Editor(const Editor&) = delete;
    Editor& operator=(const Editor&) = delete;
    bool apply(const Edit& edit) {
        if (!text_) return false; // This editor transferred ownership.
        std::visit(Apply{*text_}, edit);
        return true;
    }
    const std::string* inspect() const noexcept { return text_.get(); }
private:
    std::unique_ptr<std::string> text_;
};

int main() {
    Editor first{"draft"};
    Editor second{std::move(first)};
    const bool transferred = first.inspect() == nullptr;
    const bool old_accepted = first.apply(Clear{});
    const bool appended = second.apply(Append{"!"});
    assert(transferred && !old_accepted && appended);
    assert(*second.inspect() == "draft!");
    const bool cleared = second.apply(Clear{});
    assert(cleared && second.inspect()->empty());
}
```

### Close and drain a bounded work queue

This queue holds at most three pending jobs in the test. Fill it before starting the worker so the overflow check is repeatable. Close it with jobs pending, drain it, and compare every returned ID with the accepted sequence. Closing an empty queue must also let the worker finish. Submitting after closure must fail even when space is available.

**drain.cpp**

```cpp
#include <cstddef>
#include <vector>
#include <cassert>
#include <condition_variable>
#include <mutex>
#include <optional>
#include <queue>
#include <thread>

class Jobs {
    const std::size_t capacity_;
    std::mutex mutex_;
    std::condition_variable changed_;
    std::queue<int> items_;
    bool closed_{};
public:
    explicit Jobs(std::size_t capacity) : capacity_(capacity) {}

    bool submit(int item) {
        {
            std::lock_guard lock(mutex_);
            if (closed_ || items_.size() >= capacity_) return false;
            items_.push(item);
        }
        changed_.notify_one();
        return true;
    }
    std::optional<int> take() {
        std::unique_lock lock(mutex_);
        changed_.wait(lock, [&] { return closed_ || !items_.empty(); });
        if (items_.empty()) return std::nullopt;
        const int item = items_.front();
        items_.pop();
        return item;
    }
    void close() {
        {
            std::lock_guard lock(mutex_);
            closed_ = true;
        }
        changed_.notify_all();
    }
};

int main() {
    const std::vector<int> batch{17, 0, 9};
    for (const bool fill : {false, true}) {
        Jobs jobs(batch.size());
        std::vector<int> expected;
        if (fill) {
            for (const int id : batch) {
                const bool accepted = jobs.submit(id);
                assert(accepted);
                expected.push_back(id);
            }
            const bool accepted_overflow = jobs.submit(41);
            assert(!accepted_overflow);
        }

        jobs.close();
        std::vector<int> received;
        std::jthread worker([&] {
            while (const auto id = jobs.take()) received.push_back(*id);
        });
        worker.join();
        const bool accepted_after_close = jobs.submit(42);
        assert(!accepted_after_close);
        assert(received == expected);
    }
}
```

### Choose a container by the operation

Read each blank-line group as a separate comparison: deduplicate and count, sort keys, undo a removal, take the largest first, transfer a list node, or store flags. The last two vectors show how braces change the meaning of construction.

**collections.cpp**

```cpp
#include <bitset>
#include <cassert>
#include <deque>
#include <list>
#include <map>
#include <queue>
#include <set>
#include <stack>
#include <unordered_map>
#include <unordered_set>
#include <vector>

int main() {
    std::unordered_set<int> seen;
    std::unordered_map<int, int> attempts;
    for (int id : {7, 7, 3}) {
        seen.insert(id);
        ++attempts[id];
    }
    std::set<int> sorted(seen.begin(), seen.end());
    assert(*sorted.begin() == 3 && attempts.at(7) == 2);
    std::multimap<int, int> by_priority{{1, 7}, {1, 3}};
    std::multiset<int> priorities{1, 1};
    assert(by_priority.count(1) == priorities.count(1));

    std::deque<int> pending{3};
    pending.push_front(7);
    std::stack<int> undo;
    undo.push(pending.front());
    pending.pop_front();
    assert(undo.top() == 7 && pending.front() == 3);
    std::priority_queue<int> largest_first;
    largest_first.push(3);
    largest_first.push(7);
    assert(largest_first.top() == 7);

    std::list<int> ready{7}, finished;
    const int* address = &ready.front();
    finished.splice(finished.end(), ready, ready.begin());
    assert(ready.empty() && &finished.front() == address);
    std::bitset<8> fixed_flags;
    fixed_flags.set(3);
    std::vector<bool> growing_flags(8);
    growing_flags[3] = true;
    assert(fixed_flags.test(3) && growing_flags[3]);
    const std::vector<int> repeated(3, 7), literal{3, 7};
    assert(repeated.size() == 3 && literal.size() == 2);
}
```

### Check a capacity at build time

Compute a fixed budget, constrain the allowed number types, and forward an argument while preserving a reference to the original value. The static checks cover the limit, one beyond it, and the return type.

**capacity.cpp**

```cpp
#include <array>
#include <cassert>
#include <concepts>
#include <limits>
#include <type_traits>
#include <utility>

consteval unsigned kibibytes(unsigned n) {
    if (n > 64) throw "capacity exceeds this example's budget";
    return n * 1024u;
}
template<class T> requires std::unsigned_integral<T>
constexpr bool fits(T size) {
    if constexpr (std::numeric_limits<T>::max() <= kibibytes(1)) return true;
    else return size <= kibibytes(1);
}

template<class Function, class Argument>
decltype(auto) invoke_once(Function&& action, Argument&& arg) {
    return std::forward<Function>(action)(std::forward<Argument>(arg));
}

int main() {
    constexpr std::array<unsigned char, kibibytes(1)> page{};
    static_assert(fits(page.size()) && !fits(1025u));
    static_assert(fits(static_cast<unsigned char>(255)));
    int used{};
    auto access = [](int& value) -> int& { return value; };
    static_assert(std::is_same_v<decltype(invoke_once(access, used)), int&>);
    invoke_once(access, used) = 7;
    assert(used == 7);
}
```

### Store a reporting callback

A callback keeps its destination alive. A virtual operation chooses where to write, an optional extra field retains its type, and an invalid amount is recorded and rethrown. The test checks that the failed write preserves the total.

**report.cpp**

```cpp
#include <any>
#include <cassert>
#include <functional>
#include <memory>
#include <stdexcept>
#include <string>
#include <tuple>
#include <utility>

struct Output {
    virtual ~Output() = default;
    virtual void write(int value) = 0;
};
struct Total final : Output {
    int sum{};
    void write(int value) override { sum += value; }
};
int double_value(int x) { return 2 * x; }
void checked_write(Output& out, int amount) {
    if (amount < 0) throw std::invalid_argument("negative amount");
    out.write(amount);
}
int main() {
    auto total = std::make_shared<Total>();
    std::function<void(int)> later = [total](int n) { checked_write(*total, n); };
    std::shared_ptr<Output> output = total;
    total.reset();
    int (*convert)(int) = &double_value;
    const std::pair<int, int> entry{1, 4};
    later(convert(entry.second));
    const auto* result = dynamic_cast<const Total*>(output.get());
    assert(result && result->sum == 8);

    std::any extra = std::string{"paid"};
    assert(std::any_cast<int>(&extra) == nullptr);
    auto row = std::tuple{entry.first, result->sum, std::any_cast<std::string>(extra)};
    assert(std::get<2>(row) == "paid");
    bool recorded = false;
    try {
        try { later(-1); }
        catch (const std::invalid_argument&) { recorded = true; throw; }
    } catch (const std::invalid_argument&) {
        assert(recorded && result->sum == 8);
    }
}
```

### Coordinate a two-phase batch

Follow the order: announce readiness, grant permission, transfer one unit under two locks, request a stop between phases, and collect the reply. Each waiting tool illustrates a different promise. A real two-variable transfer usually needs only the locks.

**batch.cpp**

```cpp
#include <atomic>
#include <barrier>
#include <cassert>
#include <future>
#include <latch>
#include <mutex>
#include <semaphore>
#include <thread>

int main() {
    std::mutex first, second;
    int left = 1, right = 0;
    std::latch ready(1);
    std::binary_semaphore permit(0);
    std::barrier phase(2);
    std::promise<int> reply;
    auto result = reply.get_future();
    std::jthread worker([&](std::stop_token stop) {
        ready.count_down();
        permit.acquire();
        {
            std::scoped_lock lock(first, second);
            --left;
            ++right;
        }
        phase.arrive_and_wait();
        phase.arrive_and_wait();
        reply.set_value(stop.stop_requested() ? 0 : 1);
    });
    ready.wait();
    permit.release();
    phase.arrive_and_wait();
    worker.request_stop();
    phase.arrive_and_wait();
    assert(result.get() == 0);
    worker.join();
    assert(left == 0 && right == 1);
}
```

### Pause and resume one calculation

One caller owns the suspended calculation and the integer it changes. The first advance pauses, the second completes, and a third declines to resume. No additional thread is needed.

**pause.cpp**

```cpp
#include <cassert>
#include <coroutine>
#include <exception>

struct Step {
    struct promise_type;
    using Handle = std::coroutine_handle<promise_type>;
    struct promise_type {
        Step get_return_object() { return Step{Handle::from_promise(*this)}; }
        std::suspend_always initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() noexcept {}
        void unhandled_exception() noexcept { std::terminate(); }
    };
    explicit Step(Handle handle) : handle_(handle) {}
    Step(const Step&) = delete;
    ~Step() { handle_.destroy(); }
    bool advance() {
        if (handle_.done()) return false;
        handle_.resume();
        return true;
    }
private:
    Handle handle_;
};

Step count_twice(int& count) {
    ++count;
    co_await std::suspend_always{};
    ++count;
}
int main() {
    int count{};
    auto step = count_twice(count);
    assert(count == 0);
    const bool first = step.advance();
    assert(first && count == 1);
    const bool second = step.advance();
    assert(second && count == 2);
    assert(!step.advance());
}
```

### Summarize a small sample

Generate eight values in a fixed memory budget, inspect a filtered view, compute a mean, and format a report in memory. The assertions use the promised range rather than assuming different libraries generate identical digits.

**summary.cpp**

```cpp
#include <array>
#include <cassert>
#include <chrono>
#include <cmath>
#include <filesystem>
#include <format>
#include <memory_resource>
#include <numeric>
#include <random>
#include <ranges>
#include <regex>
#include <sstream>
#include <string>
#include <vector>

int main() {
    std::array<std::byte, 1024> storage{};
    std::pmr::monotonic_buffer_resource pool(storage.data(), storage.size(),
                                            std::pmr::null_memory_resource());
    std::pmr::vector<int> samples(&pool);
    samples.reserve(8);
    std::mt19937 engine(7);
    std::uniform_int_distribution<int> digit(0, 9);
    const auto start = std::chrono::steady_clock::now();
    for (int i = 0; i < 8; ++i) samples.push_back(digit(engine));
    const std::chrono::duration<double> elapsed = std::chrono::steady_clock::now() - start;
    assert(elapsed.count() >= 0);

    auto even = samples | std::views::filter([](int n) { return n % 2 == 0; })
                        | std::views::transform([](int n) { return n * n; });
    for (int squared : even) assert(squared >= 0 && squared <= 64);
    const int total = std::accumulate(samples.begin(), samples.end(), 0);
    const double mean = static_cast<double>(total) / samples.size();
    assert(std::isfinite(mean) && mean >= 0 && mean <= 9);
    const std::chrono::year_month_day day{std::chrono::year{2024},
                                          std::chrono::February, std::chrono::day{29}};
    assert(day.ok());
    auto path = std::filesystem::path{"reports"} / "summary.txt";
    std::ostringstream text;
    text << std::format("count={} total={}", samples.size(), total);
    assert(path.filename() == "summary.txt");
    assert(std::regex_match(text.str(), std::regex{"count=8 total=[0-9]+"}));
    const std::u8string symbol = u8"é";
    assert(symbol.size() == 2);
}
```

### Control the lifetime of one scratch value

At this level the programmer must provide aligned storage and arrange destruction. Compare a process-wide count with per-thread numbering. The last check exercises a checked access to an empty vector.

**scratch.cpp**

```cpp
#include <atomic>
#include <cassert>
#include <cstddef>
#include <memory>
#include <new>
#include <stdexcept>
#include <vector>

unsigned next_local_id() {
    thread_local unsigned next{};
    return ++next;
}

int main() {
    static std::atomic<unsigned> processed{};
    processed.fetch_add(1, std::memory_order_relaxed);
    assert(processed.load() == 1);
    const auto first = next_local_id();
    const auto second = next_local_id();
    assert(first == 1 && second == 2);

    alignas(int) std::byte slot[sizeof(int)];
    int* value = ::new (slot) int{42};
    assert(*value == 42);
    std::destroy_at(value);

    std::vector<int> empty;
    bool rejected{};
    try { (void)empty.at(0); }
    catch (const std::out_of_range&) { rejected = true; }
    assert(rejected);
}
```

### Separate a C interface from C++ implementation

The header can be read by either language. The C++ interface supplies a default overload and a named choice about report detail. The byte round trip verifies a local representation. A portable file format would also need a specified byte order.

**wire.h**

```cpp
#ifndef WIRE_H
#define WIRE_H
#ifdef __cplusplus
extern "C" {
#endif
unsigned wire_version(void);
#ifdef __cplusplus
}
#endif
#endif
```

**wire.c**

```c
#include "wire.h"
unsigned wire_version(void) { return 1u; }
```

**format.hpp**

```cpp
#ifndef PACKET_FORMAT_HPP
#define PACKET_FORMAT_HPP
#include <cstdint>
namespace packet {
inline constexpr unsigned version = 1;
enum class Detail { brief, full };
unsigned fields(Detail detail);
unsigned fields(); // The default report contains only its summary.
}
#endif
```

**format.cpp**

```cpp
#include "format.hpp"
namespace packet {
unsigned fields(Detail detail) {
    unsigned count{};
    switch (detail) {
    case Detail::full:
        ++count; // The full report also includes the summary.
        [[fallthrough]];
    case Detail::brief:
        ++count;
    }
    return count;
}
unsigned fields() { return fields(Detail::brief); }
}
```

**wire_main.cpp**

```cpp
#include "format.hpp"
#include "wire.h"
#include <array>
#include <bit>
#include <cassert>
#include <cstddef>
#include <cstdint>

int main() {
    assert(wire_version() == packet::version);
    assert(packet::fields() == 1 && packet::fields(packet::Detail::full) == 2);
    using Bytes = std::array<std::byte, sizeof(std::uint32_t)>;
    const auto bytes = std::bit_cast<Bytes>(std::uint32_t{42});
    // Reading the representation through unsigned char is permitted.
    // Its first byte is machine-dependent, so compare two local views.
    const std::uint32_t local = 42;
    const auto* first = reinterpret_cast<const unsigned char*>(&local);
    assert(*first == std::to_integer<unsigned char>(bytes[0]));
    assert(std::bit_cast<std::uint32_t>(bytes) == 42);
}
```

```sh
clang -std=c17 -c wire.c -o wire.o
clang++ -std=c++20 format.cpp wire_main.cpp wire.o -o example
./example
```

### Export one calculation from a module

Export exactly one function, import it in a separate file, and check the result at build time. Compile the module interface before its caller.

**units.cppm**

```cpp
export module units;
export constexpr int minutes_per_hour() { return 60; }
```

**units_main.cpp**

```cpp
import units;
int main() { static_assert(minutes_per_hour() == 60); }
```

With a compiler supporting C++20 named modules, use its module build procedure. These commands worked with an installation of Clang that supports them. Use the same compiler for both steps.

```sh
clang++ -std=c++20 --precompile units.cppm -o units.pcm
clang++ -std=c++20 -fprebuilt-module-path=. units_main.cpp units.pcm -o example
./example
```

**Features to recognize and usually avoid.** The examples use a joined worker for predictable lifetime in place of detaching it, a variant to keep track of which value is present in place of a raw union, and an atomic counter for shared increments. A volatile variable does not provide that coordination. The byte and storage examples isolate the rare cases for deliberate conversion of an address or manual object construction.
