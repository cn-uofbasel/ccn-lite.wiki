tbd

## Naming

## Indentation and braces


## Absolute values
Absolute values must be specified as macros or enums, not as literals, i.e. instead of
```C
int timeout = 42 * 1000000;
```
write
```C
int timeout = TIMEOUT_INTERVAL * USEC_PER_SEC;
```

## git
* Make one commit per change.  
* The first line of the commit message describes the main feature of the commit.

## Continuous integration
If the CI tests fail due to errors these errors need to be addressed.  

## Documentation

