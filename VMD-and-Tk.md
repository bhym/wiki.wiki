## Tk

### Define variable  `set *var value`
### Recall variable `$var`
### Use output of operation as input   `command2 [command1]`
### For loop `for{initialization} {test} {increment} {commands}`
#### example (with file creation) 
```
set file [open “myoutput.dat” w]
for {set x 0} {$x <= 10} {incr x} {
  puts $file [expr -3 * $x]
}
close $file
```

## VMD console

### Load molecule `mol new path`
### Only show protein `mol modselect 0 molid protein` (the first zero is the first visualization)
### Delete molecule `mol delete molid`
### Create a selection  set selname [atomselect molid selector] (the name persist, you can refer to $selname)
### Delete selection `$sel delete` (Once you are done with a selection, it is always a good idea to delete it to save memory)

