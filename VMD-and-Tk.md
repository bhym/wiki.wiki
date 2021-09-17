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
