# A practical subset of C++

Start with ordinary values, small functions, and containers that manage their own storage. Add a more complicated feature when you can name the behavior you need from it. This guide uses C++20 unless a feature is marked otherwise. In the examples, `T` stands for an element type, such as `int`, and `N` stands for a fixed number of elements.

## Choose a container by the work it must do

| What you need | What to use | Where it can go wrong |
|---|---|---|
| Store items in order | Start with `std::vector<T>` if the length can change. Use `std::array<T, N>` if the length is fixed when you build the program. Both keep neighboring elements next to each other in memory. | A vector may move its elements when it grows. An address saved before the move is then unusable. Calling `reserve(10)` on an empty vector leaves it empty. It sets aside room for at least ten items. |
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

## Choose features that express the promise

| Decision | Reach for | Avoid by default |
|---|---|---|
| Which states are possible? | Use a `struct` for fields callers may change independently. Use a `class` with private fields when changes must preserve a relationship. Use `enum class` when exactly one named choice applies, or `std::variant` when the choices carry different types of data. | Several true-or-false flags that allow impossible combinations, such as a result marked both pending and complete. |
| What stays fixed? | Initialize values before use. Use `const` for a value you will leave unchanged, `constexpr` for a constant needed during compilation, and `static_assert` for a condition the compiler must check. | Text-replacement macros for ordinary constants or functions. Check range and units before converting a number. Writing a cast does not check whether the value fits. |
| How can the operation fail? | Use `std::optional<T>` when absence explains the outcome. Use `std::expected<T, E>` (C++23) when the caller should receive either a value or a reason for failure. An exception lets a failure travel to an enclosing handler when the current operation cannot finish. Follow the project's choice consistently. | Returning a special value that could also be a valid result. Use `[[nodiscard]]` to ask the compiler to warn when someone discards an important result. |
| How should behavior be reused? | Start with an ordinary function or an object containing other objects. Use a template when the same operation applies to several types or capacities. Use a virtual function when the actual object must determine which implementation runs. | Building a family of derived classes to share a few lines, or writing a template before you know what needs to vary. |
| Who may change shared data? | Prefer one writer. When threads must share changing data, a mutex lets them take turns. A named `std::lock_guard` holds the mutex until the guard leaves its block. | Calling unfamiliar code while holding the lock, since it might try to acquire the same lock. Making a counter atomic protects operations on that counter alone. |

## Check what must happen and what must never happen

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

In `take()`, `std::exchange` replaces the stored entry with `std::nullopt` (empty) and returns the previous entry. The test checks both that the second write reports failure and that the next read still returns zero. A function that returned false but overwrote the entry would pass the first check and fail the second. Run this test with assertions enabled.

## Before you finish

Ask who owns the data, what happens at the limit, and whether retrying after failure could repeat an action. Document the answers a caller needs. Check warnings, exercise both success and failure, and measure a representative workload before claiming a speed improvement. A fixed array of strings fixes the number of strings. Assigning longer text to one string can still require more memory.

**Practice.** Change the slot to overwrite an unread entry. Rewrite the promise and the test first. Decide whether the caller should be told that a replacement occurred.
