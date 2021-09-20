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
### count `$sel num`
### source a script `source filename`

### Interesting selections
`water and within 3 of protein `
`name CA`  selects alpha-carbon of all residues. useful if you want to count residues, for example.

### Surviving notes
When changing color with ColorID, you must specify the id in the string!
mol modcolor 0 0 "ColorID" returns an error!
