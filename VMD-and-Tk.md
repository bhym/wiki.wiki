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
### Create a selection  `set selname [atomselect molid selector]` (the name persist, you can refer to $selname)
### Delete selection `$sel delete` (Once you are done with a selection, it is always a good idea to delete it to save memory)
### count `$sel num`
### source a script `source filename`
###  measures the transformation matrix that best aligns the coordinates of selection1 with the coordinates of selection2 `measure fit selection1 selection2` 
### write selection to file  `$sel writeprb name.pdb`

### Interesting selections
`water and within 3 of protein `
`backbone` select the protein backbone (i.e. all peptide bonds C-N-CA-C-N, where C is the carboxyl carbon)
`name CA`  selects alpha-carbon of all residues. useful if you want to count residues, for example.

### Interesting scripts
```
set sel0 [atomselect 0 all]
set sel1 [atomselect 1 all]
set M [measure fit $sel0 $sel1]
$sel0 move $M
```


### Surviving notes
* mol modcolor 0 0 "ColorID" returns an error!
When changing color with ColorID, you must specify the id in the string!
* `=` reset the view
* CA only select atoms, for visualization you usually wants backbone
* H is the peptide bond (carboxil carbon )hydrogen (just H)
* H. are non-residue hydrogens (like H1 H2 and so frth)
* H.* are all hydrogens (peptide, non-residue, residue; H, H[0-9],H[A-Z][0-9]


## Abount MultiSeq
The QH value is a metric for structural homology. It is an adaptation of the Q value that measures structural conservation (Eastwood et al., 2001). Q=1 implies that structures are identical. When Q has a low score (0.1–0.3), structures are not aligned well, i.e., only a small fraction of Cα atoms superimpose. Along with RMSD and Percent Identity, these numbers tell you that the 1fqy and 1rc2 structures are pretty well aligned. You can repeat the previous step to compare the alignment of other molecules. To unselect a highlighted molecule, Ctrl-click on it again (or command-click on a Mac).

## Secondary structure
VMD uses the program [STRIDE](https://onlinelibrary.wiley.com/doi/abs/10.1002/prot.340230412) (Frishman and Argos, 1995) to compute the secondary structure according to a heuristic algorithm.

###  Load all pdbs  within a directory as new molecules
(Only working in the tk console)
```
set pdblist [glob $files]

foreach pdb $pdblist {
       mol new $pdb
     }
```

### My default visualization for trajectories
```
for {set a 0} {$a <= 6} {incr a} {
  mol modselect 0 $a "protein"
  mol modstyle  0 $a "NewCartoon"
  mol modcolor  0 $a "ColorID 0"
}
```

### Molecule length
```
for {set a 0} {$a <= 5} {incr a} {
  set cas [atomselect $a "name CA"]
  put [$cas num]
}
```

### Calculate RMSF
```
set outfile [open savefile.dat w]
set ref [atomselect 0 "protein"]
set sel [atomselect top "protein"]
for { set f 0 } { $f < [molinfo top get numframes] } { incr f } {
$sel frame $f
$sel move [measure fit $sel $ref]
}
$sel delete
$ref delete
set sel [atomselect top "name CA"]
set val [measure rmsf $sel]
for {set i 0} {$i < [llength $val]} { incr i} {
    puts $outfile [lindex $val $i]
}
$sel delete
close $outfile
```