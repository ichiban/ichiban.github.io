---
date: '2026-12-16T23:13:02+09:00'
title: 'Two Closures in Prolog'
tags:
  - Prolog
---

Let me share what I've learned recently on closures in Prolog.

**In Prolog, the term *closure* points to a couple of different things.**
Though, I found there're two notable usages.
They're simply called "closure." So, I will refer to them as *ISO closure* and *Haemmerlé-Fages closure* here.

## ISO Closure a.k.a. Partial Goal

The first kind of closure is the one I refer to as *ISO closure* since you can find it in ISO/IEC 13211-1 Cor.2[^1].

> 8.15.4.1 Description
> 
> `call(Closure, Arg1, ...)` is true iff `call(Goal)` is true where `Goal` is constructed by appending `Arg1`, ... additional arguments to the arguments (if any) of `Closure`.

It is **a callable term (either atom or compound term) that has one or more missing arguments to be a goal**. So, assuming we have `p(a, b, c)` as a clause, `p(a, b)`, `p(a)`, and `p` are closures.

```prolog
p(a, b, c).

?- call(p(a, b), c).
   true.
?- call(p(a), b, c).
   true.
?- call(p, a, b, c).
   true.
```

Even though the ISO standard uses it for only one variable name to describe `call/N`, the usage is widespread and seems well accepted within the community.

As an exception, [**Markus Triska calls it a *partial goal* in The Power of Prolog**](https://www.metalevel.at/prolog/metapredicates), which I think a more suitable name for it, especially after learning the other closure I'll show you later.

> The `call/N` family of built-in predicates allow us to call Prolog *partial goals* dynamically. A *partial goal* is a term that denotes a Prolog goal to which zero or more arguments are added before it is called.

## Haemmerlé-Fages Closure

The other kind of closure is what I refer to as *Haemmerlé-Fages closure* since you can find it in a paper "Modules for Prolog Revisited" written by Rémy Haemmerlé and François Fages.

It's **an opaque value that encapsulates a parameterized goal with its context**.
You can create one with `closure/3` and activate it with `apply/2`.

When a module `bar` wants a module `foo` to call an unexported predicate `p/3` in a module `bar`, SICStus-style module systems have to loosen the visibility rules and let anyone else see the unexported predicate `bar:p/3`. But with a closure, the computation that `bar` activates its `p/3` is packaged as a value and passed to `foo`. `foo` simply activates it without knowing what's inside.

That way, we can harden the visibility rules and disallow access to the unexported predicate `bar:p/3` altogether.

```prolog
:- module(foo, [mycall/4]).

mycall(C, X, Y, Z) :-
  apply(C, [X, Y, Z]).                 % Activates a closure.
```

```prolog
:- module(bar, [test/3]).
:- use_module(foo).

p(a, b, c).                            % Unexported.

test(X, Y, Z) :-
  closure([P, Q, R], p(P, Q, R), C),   % C is a closure.
  mycall(C, X, Y, Z).
```

```prolog
:- use_module(bar).

?- test(A, B, C).
   A = a, B = b, C = c.
?- bar:p(A, B, C).
   permission_error(...).              % Protected.
```

## My Take

**Haemmerlé-Fages closure is so underrated.** It should be available everywhere and become the basis of the module systems for new implementations. It *is* the closure. ISO closure is useful, approachable, and widely accepted. It needs some renaming, though.

What's great is that **they work together fantastically**. The original paper uses `apply(Closure, [Arg1, Arg2, ...])` for simplicity. In a real implementation, it should be `apply(Closure, Arg1, Arg2, ...)`.

Then, we can do something like `maplist(apply(C), In, Out)`- a normal metapredicate that takes a partial goal can take a closure as well.

```prolog
:- module(prologue, [maplist/3, ...]).

% ...

:- meta_predicate(maplist(2, ?, ?)).
maplist(_R_2, [], []).
maplist(R_2, [E1|E1s], [E2|E2s]) :-
   call(R_2, E1, E2),
   maplist(R_2, E1s, E2s).

% ...
```

```prolog
:- module(foo, [convert_list/2]).
:- use_module(prologue).

secret(a, b).
secret(b, c).
secret(c, d).

convert_list(In, Out) :-
  closure([X, Y], secret(X, Y), C),
  maplist(apply(C), In, Out).
```

```prolog
:- use_module(foo).

?- convert_list([a, b, c], L).
   L = [b, c, d].
```

[^1]: Technically speaking, you can also find a section header "7.10.2.12 Options on stream closure" in ISO/IEC 13211-1 but it's about closing streams.