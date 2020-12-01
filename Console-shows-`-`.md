Generally when the console shows `+` instead of `>` it means that R is waiting for a command to be fully written out. 

This can happen when we missed or forgot to close a parenthesis:

```
> a <- rep(c(1,2)
+ 
```

Or if we didn't finish writing out some operation (like a mathematical or logical operation):

```
> 3 *
+ 
```

Or 
```
> a ==
+ 
```

### What to do?

#### Complete Our Command 
We can complete our command by entering it in the command line after the `+` - close the relevant parenthesis:

```
> a <- rep(c(1,2)
+ )
> 
```

or finish the operation:

```
> 3 *
+ 4
[1] 12
> 
```

```
> a ==
+ 1
[1]  TRUE FALSE
> 
```

#### Abort the Command

If we don't know how to complete the command, we can
1. Set our curser inside the command line (by clicking on it with our mouse)
2. Pressing `Esc` on out keyboard, until the `>` returns.

```
> a ==
+ 

> 
```