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

## Forward declarations
Avoid using forward declarations where possible. Just #include the headers you need. For further information on this rationale please check the [Google Style Guide on C++](https://google.github.io/styleguide/cppguide.html#Forward_Declarations).



## git
* Make one commit per change.  
* The first line of the commit message describes the main feature of the commit.

## Continuous integration
If the CI tests fail due to errors these errors need to be addressed.  

## Documentation

