xforms is a collection of transducer-related functions.

# Familiar functions
Before getting to know the original stuff in xforms, it's worth introducing xforms' cousins of some Clojure functions.

## `x/into`
`x/into` has arities 2 (`[to from]`)and 3 (`[to xform from]`) which are identical to plain `into` but accepts also 1 argument (`[to]`) in which case it returns a transducer which builds a collection by adding item to the `to` collection and when the transducing context is done it returns the resulting collection.

```clj
=> (transduce (x/into [:x-into-vector]) conj [:conj-vector] (range 10))
[:conj-vector [:x-into-vector 0 1 2 3 4 5 6 7 8 9]]
```

This extra nesting may seem pointless but it is going to make sense soon.

## `x/reduce`
1-arg (`[rf]`) or 2-arg (`[rf init]`) performs the specified reduction and returns its result on completion of the transducing context. __Treats `rf` like `transduce`__ (and not `reduce`) does: when no `init` `(rf)` is called and, upon completion, `(rf acc)` is called.

```clj
=> (transduce (x/reduce +) conj [] (range 10))
[45]
```

Again, it will make more sense soon.

# `x/by-key` a Janus-like function
Like roman deity Janus, `x/by-key` has two faces: it's both a transducing function and a transducing context!

Let's examine a simple example:

```clj
=> (into {} (x/by-key (map inc)) {:a 1 :b 2 :c 3 :d 4})
{:a 2, :b 3, :c 4, :d 5}
```

For each key, `x/by-key` establishes a transducing context and runs `(map inc)` in this context. These nested contexts are terminated when the parent context (the one in which `x/by-key` runs) is completed.

When a subcontext does not emit values, the matching key is never emitted. See:

```clj
=> (into {} (x/by-key (filter odd?)) {:a 1 :b 2 :c 3 :d 4})
{:a 1, :c 3}
```

A subcontext may also emit several values for a single key:

```clj
=> (into {} (x/by-key (mapcat (fn [v] [v (- v)]))) {:a 1 :b 2 :c 3 :d 4})
{:a -1, :b -2, :c -3, :d -4}
```

It may seem like `x/by-key` emits only the last value for each key but it's not the case. The *last-value-wins*  semantics are those of `into {}`. Let's switch to a less discarding `into []`:

```clj
=> (into [] (x/by-key (mapcat (fn [v] [v (- v)]))) {:a 1 :b 2 :c 3 :d 4})
[[:a 1] [:a -1] [:b 2] [:b -2] [:c 3] [:c -3] [:d 4] [:d -4]]
```

We may also receive several vals for a given key:

```clj
=> (into [] (x/by-key (map inc)) (concat {:a 1 :b 2} {:a 3 :b 4}))
[[:a 2] [:b 3] [:a 4] [:b 5]]
```

And that's where `x/into` and `x/reduce` start to make sense:

```clj
=> (into {} (x/by-key (x/into [])) (concat {:a 1 :b 2} {:a 3 :b 4}))
{:a [1 3], :b [2 4]}
=> (into {} (x/by-key (x/reduce +)) (concat {:a 1 :b 2} {:a 3 :b 4}))
{:a 4, :b 6}
```

They allow to perform an `into` or a `reduce` independently on each key!

One thing that is not immediatly obvious is that `x/into` and `x/reduce` do not need a transducer-aware variant (like 3-arg `into` or `transduce`) because they are transducers themselves. So instead of writing `(x/by-key (x/into [] (map inc)))` or `(x/by-key (x/transduce (map inc) +))` (both don't work) you write: `(x/by-key (comp (map inc) (x/into [])))` or `(x/by-key (comp (map inc) (x/reduce +))`.


