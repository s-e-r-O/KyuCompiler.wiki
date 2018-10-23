# Syntax

## Start:
```
kyu#
{
  instructions
}
```
***

## Declaration:
```
var is value
```
***

## Arithmetic Operations:
```
change var1,var2,....
  prexif operation for var1
  prexif operation for var2
  .
  .
changed
```
***


## Bifurcation:
```
given condition
  instructions
[otherwise
  instructions]
done
```
***

## Loop:
```
forevery item in list
  instructions
  [stop]
done
```
### infinite loop:
```
forever
  instructions
  [stop]
done

```

***


## Function Declaration:
```
function myFunc params is
  instructions
  [return value | var ]
done
```
***

# Factorial - Code Sample
```
kyu#
{
    function factorial is
        f is 1
        forever
            given a <= 1
                stop
            done
            change f,a
                * f,a
                - a,1
            changed
        done
        return f
    done

    a is 7
    factorial a
}
```
