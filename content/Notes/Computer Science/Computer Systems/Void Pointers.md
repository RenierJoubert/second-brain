#cs #ComputerSystems #C

# Void Pointers

> [!tip] The one question to ask
> Whenever you see a `void *p`, ask: **what did the caller really put in here?** Convert it back to exactly that type, then use it as normal.

## What it is

A `void *` is an address with no type attached. A type tells the compiler how many bytes to read and how far `+ 1` moves, so without one it can do neither.

- **You can** store any pointer in it, copy it, pass it, return it, and compare it with `NULL`.
- **You can't** write `*p`, `p[i]` or `p->x` until you convert it.

A cast doesn't change anything in memory, and nothing checks it. If you pick the wrong type, the code still compiles and reads the wrong thing.

## Converting it back

```c
struct student *s = p;                  // best: a typed variable, no cast needed
int x = *(int *) p;                     // or cast, then dereference
int g = ((struct student *) p)->grade;  // -> needs the extra parentheses
```

Prefer the first one. If each helper starts by putting its `void *` parameters into typed variables, the rest is ordinary C.

Read `*(int *) p` from right to left: take `p`, treat it as an `int *`, then follow it.

### Which type is it?

Look at the call, not the helper:

| What was passed in | `p` is really | Read it with |
|---|---|---|
| `a[i]`, where the array holds `int *` | `int *` | `*(int *) p` |
| `a[i]`, where the array holds strings | `char *` | `char *s = p;` |
| `a[i]`, where the array holds `struct student *` | `struct student *` | `struct student *s = p;` |
| `&total`, where `total` is an `int` | `int *` | `*(int *) p` |
| `qsort` on `int a[]` | `int *` | `*(int *) p` |
| `qsort` on `char *a[]` | `char **` | `*(char **) p` |

> [!warning] `qsort` adds a star
> Lecture's quicksort gives `cmp` the element itself, `a[i]`. The C library's `qsort` gives it the **address** of the element, `&a[i]`. So an array of strings gives you a `char **`, and you dereference once to get the string.

## `void *` and `void **`

`void *` is **one element**. `void **` is the address of a `void *`, and it has two uses:

1. **An array of elements:** `void **a`. Here `a[i]` is allowed, and it gives you a `void *`.
2. **An output:** `void **out`. The function writes `*out = a[i];` and the caller passes `&best`, where `best` is a `void *`. `uthread_join(t, &ret)` works this way.

Only `void *` converts by itself. To pass an `int **` as a `void **`, write the cast: `(void **) a`.

That cast only makes sense if the array holds **pointers**. An `int a[3]` holds ints, so make an array of pointers first:

```c
int v[3] = { 4, 9, 2 };
int *p[3] = { &v[0], &v[1], &v[2] };   // now (void **) p is fine
```

## Writing a helper for a generic function

1. **Copy the header** from the function-pointer parameter: same return type, same parameters, still `void *`.
2. **Convert** each `void *` into a typed variable.
3. **Do the work** in ordinary C.
4. **Call the generic:** cast the array with `(void **)`, pass the helper by name with no `()`, and pass `&` of any plain variable.

For example, summing an array with `foldl`:

```c
void *foldl(void *(*fn)(void *, void *), void *acc, void **a, int n) {
    for (int i = 0; i < n; i++)
        acc = fn(acc, a[i]);
    return acc;
}

void *add(void *acc, void *e) {   // 1. header copied from fn
    int *total = acc;             // 2. convert
    int *x = e;
    *total += *x;                 // 3. ordinary C
    return acc;
}

int sum(int **a, int n) {
    int total = 0;
    foldl(add, &total, (void **) a, n);   // 4. call it
    return total;
}
```

## Making a function generic

Go through it one piece at a time and ask, "is this an element?"

| Before | After |
|---|---|
| An array of elements, `int *a` | `void **a` |
| One element, `int key` | `void *key` |
| Returns an element, `int` | Returns `void *` |
| Outputs an element, `int *min` | `void **min` |
| A count, size or index, `int n` | No change |
| `a[i] > a[j]` in the body | `cmp(a[i], a[j]) > 0`, with `cmp` as a new parameter |

```c
int max(int *a, int n) {
    int best = a[0];
    for (int i = 1; i < n; i++)
        if (a[i] > best) best = a[i];
    return best;
}

void *max_generic(void **a, int n, int (*cmp)(void *, void *)) {
    void *best = a[0];
    for (int i = 1; i < n; i++)
        if (cmp(a[i], best) > 0) best = a[i];
    return best;
}
```

The generic version never looks inside an element. It only moves pointers around and leaves the rest to `cmp`.

## Pointer arithmetic

Cast first, so you know what the number counts:

- `(char *) p + 8` moves 8 bytes.
- `(int *) p + 8` moves 8 ints, which is 32 bytes.
- `(struct rc_metadata *) p - 1` moves back one whole header. That's how `rc_free_ref` gets from the payload to the count.

`p + 8` on a plain `void *` isn't standard C. gcc allows it and moves 8 bytes, which is what Lecture 9's `rc_malloc` relies on.

## Common mistakes

| Mistake | Why it's wrong | Fix |
|---|---|---|
| `(int) p` | Turns the address into a number and never reads the int | `*(int *) p` |
| `(int) *p` | Dereferences the `void *` before the cast | `*(int *) p` |
| `(struct student *) p->grade` | `->` happens before the cast | `((struct student *) p)->grade` |
| `x == y` to compare two elements | Compares addresses, not values | Call `cmp` or `equals`, or convert and compare |
| `sort(a, n, cmp())` | Calls `cmp` instead of passing it | `sort(a, n, cmp)` |
| `void *x, y;` | Only `x` gets the star | `void *x, *y;` |
| `int *cmp(void *, void *)` as a parameter | That's a function returning `int *` | `int (*cmp)(void *, void *)` |
| Returning `&local` as a `void *` | The variable is gone after the return | `malloc` it, or use the caller's variable |
| Passing `&i` to each thread in a loop | Every thread shares the same `i` | Give each thread its own variable |

## Try it

Work out each answer before you open it.

> [!question]- `names` is a `void **` holding strings. Write `int is_long(void *p)`, which is true when a name has more than 8 letters.
> ```c
> int is_long(void *p) {
>     char *s = p;
>     return strlen(s) > 8;
> }
> ```
> The array holds `char *`, so `p` is already the string. `*(char **) p` would be one dereference too many.

> [!question]- Now `qsort` sorts `struct student *class[]` by grade, lowest first. Write the comparator.
> ```c
> int by_grade(const void *x, const void *y) {
>     struct student *a = *(struct student **) x;
>     struct student *b = *(struct student **) y;
>     return a->grade - b->grade;
> }
> ```
> `qsort` passes the address of each slot, so `x` is a `struct student **`.

> [!question]- Write the generic header for `int index_of(int *a, int n, int key)`.
> ```c
> int index_of(void **a, int n, void *key, int (*equals)(void *, void *));
> ```
> The return value stays an `int` because it's an index, not an element. The body compared elements with `==`, so it needs an `equals` function.

> [!question]- What is wrong with `int is_neg(void *p) { return (int) p < 0; }`?
> It checks whether the **address** is negative and never reads the int. It should be `return *(int *) p < 0;`.

> [!question]- After `int x = 5; void *p = &x; void **q = &p;`, read the 5 using only `q`.
> `*(int *) *q`
>
> `*q` gives back `p`, which is a `void *`. Cast that to `int *`, then dereference it.

> [!question]- Why can `free(p)` take a `void *`, but reference counting needs a finalizer?
> The allocator remembers how big each block is, so `free` doesn't need to know the type. It also doesn't know that a struct's fields point to other blocks. The finalizer does: it converts the `void *` back to the struct and frees what the fields own.

---

See also [[Learning Goals]], [[content/Notes/Computer Science/Computer Systems/Lecture 14|Lecture 14]] and [[content/Notes/Computer Science/Computer Systems/Lecture 15|Lecture 15]].
