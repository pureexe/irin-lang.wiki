IRIN language will replace where is `{}` with variable value.

## Normal variable
```
---
name <- IRIN
---
What is your name
  My name is {name}
{name}
  What happend
```

## Event Variable
use integer to describe location of `*` and `[]`
```
I love *
  Why you love {1}
```