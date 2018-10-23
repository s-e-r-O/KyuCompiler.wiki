# KyuSyntaxException

### Condition
**> When a statement doesn't match any valid instruction**

### Code
```
kyu#
{
    function sumaDiez 1 is
         b is 10
         change a
                + a,b
         changed
         return a
    done
    a is 5
    sumaDiez a
}
```
### Console Output
```
Kyu ValueSyntaxException: "1" in (2,20)
```

# KyuInvalidTokenException

### Condition
**> When a symbol is not recognized as a valid token**

### Code
```
kyu#
{
    function restaDiez is
         b is -10
         change a
                + a,b
         changed
         return a
    done
    a is 5
    sumaDiez a
}
```
### Console Output
```
Kyu SeparatorSyntaxException: "-" in (3,8)
```