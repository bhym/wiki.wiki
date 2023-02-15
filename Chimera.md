
# Chimera X

```
ribbon ::seq_rmsd<=18 #show only residues(::) whose rmsd is equal to or lower than 18 A
sel zone #1:1403 5; sel up; disp sel #select only atoms whose dicance from res 1403 of model 1 is lower than 5, then select the residues these atoms belong to, and finally display the residues themselves.
color byattribute seq_rmsd  #1 palette blue:red:yellow
sel #1 & ribbon #select all #1 ribbons
contacts /A@C* restrict :LIG@C* distance 3.8 reveal true name vdW   #show all contacts between carbons on chain a (/A@C*) and ligand carbonds (:BTN@C*) at a distance of 3.8 angstroms (i.e. vdW, that ranges between 2 and 4)
```

# Display hydrophobicity range

```
rangecolor kdHydrophobicity min dodger blue 0 white max orange red 
```
see [this](https://www.rbvi.ucsf.edu/chimerax/docs/user/formats/kdHydrophobicity.defattr) for reference


# Build a box around something

First find the center of mass of the something:
```
measure center $thing
```

then create a cube.cmm file
```
<marker_set name="cube">
<marker id="1" x="x-" y="y-" z="z-" radius="0.1"/>
<marker id="2" x="x+" y="y-" z="z-" radius="0.1"/>
<marker id="3" x="x-" y="y+" z="z-" radius="0.1"/>
<marker id="4" x="x+" y="y+" z="z-" radius="0.1"/>
<marker id="5" x="x-" y="y-" z="z+" radius="0.1"/>
<marker id="6" x="x+" y="y-" z="z+" radius="0.1"/>
<marker id="7" x="x-" y="y+" z="z+" radius="0.1"/>
<marker id="8" x="x+" y="y+" z="z+" radius="0.1"/>
<link id1="1" id2="2" radius="0.1"/>
<link id1="2" id2="4" radius="0.1"/>
<link id1="4" id2="3" radius="0.1"/>
<link id1="3" id2="1" radius="0.1"/>
<link id1="5" id2="6" radius="0.1"/>
<link id1="6" id2="8" radius="0.1"/>
<link id1="8" id2="7" radius="0.1"/>
<link id1="7" id2="5" radius="0.1"/>
<link id1="1" id2="5" radius="0.1"/>
<link id1="2" id2="6" radius="0.1"/>
<link id1="3" id2="7" radius="0.1"/>
<link id1="4" id2="8" radius="0.1"/>
</marker_set>
```

with coordinates:
```
x- : (xcenter - x_size/2)
x+ : (xcenter - x_size/2)
y- : (ycenter - y_size/2)
y+ : (ycenter - y_size/2)
z- : (zcenter - z_size/2)
z+ : (zcenter - z_size/2)

```

