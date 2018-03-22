## Example

The idea with speculative analysis is to allow static analysis to be optimistic, where otherwise precision would be lost.

Let's consider an example:

```
f <- function(contextInterference) {
  x <- 1
  contextInterference()
  x
}

wellBehaved <- function() 1
illBehaved <- function() assign("x", 666, sys.frame())

f(wellBehaved)
```

Can we optimize?

```
f <- function(contextInterference) {
  contextInterference()
  1
}
```

Only for `contextInterference` being `wellBehaved`, but not if it is `illBehaved`.


Let's try again:

```
f <- function(contextInterference) {
  assume(contextInterefence == wellBehaved)
  contextInterference()
  1
}
```

That works, but is overly restrictive.
For example it will fail for `f(function()32)` even though this argument is in a sense well behaved too.
Finally:

```
f <- function(contextInterference) {
  assume(contextInterefence == wellBehaved || doesNotAccess("x", contextInterference))
  contextInterference()
  1
}
```

In this version, we have (1) a fast check for the assumed case `contextInterefence == wellBehaved` and (2) a precise specification of what our optimization requires from `contextInterference`, embodied by `doesNotAccess("x")`.


## Specs

How to derive a spec?

If we think in terms of static analysis, then the above case represents itself roughly like this:

```
x <- 1   ---[x==1]--->   contextInterference()   ---[???]--->   x
```

Adding our hunch about the contextInterference (while staying conservative) we get:

```
                      .-->   wellBehaved()   ---[x==1]--.
                     /                                   \
x <- 1   ---[x==1]--|                                     |---[???]--->   x
                     \                                   /
                      `-->   contextInte()   ---[???]---’
```

Now the trick would be to find the minimal spec, that allows us to retain the neccessary facts about `x`.


```
                      .-->   wellBehaved()    --------------[x==1]--------.
                     /                                                     \
x <- 1   ---[x==1]--|                                                       |---[x==1, ???]--->   x
                     \                                                     /
                      `-->   specWrapper(contextInte())  ---[x==⊥, ???]---’
```

For example we could use the following specWrapper:

```
specWrapper <- function(contextInterference) {
    tmp <- x
    contextInterference()
    if (x != tmp)
        abort()
}
```

And we could say that a function statically statisfies the `doesNotAccess("x")` spec, if we can prove that the above `specWrapper` does not abort.
