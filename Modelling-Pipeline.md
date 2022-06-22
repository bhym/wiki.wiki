### Get sequence
### Get templates
Start by scanning the PDB using [HHpred](https://toolkit.tuebingen.mpg.de/tools/hhpred)
### Make model by homology
Submit HHpred-produced  PID to [Modeller](https://toolkit.tuebingen.mpg.de/tools/modeller)
### Validate
Use [PDBsum](http://www.ebi.ac.uk/thornton-srv/databases/cgi-bin/pdbsum/GetPage.pl?pdbcode=index.html) to validate structure
use [SAVES](https://saves.mbi.ucla.edu/) to evaluate stereochemical quality
The Zscore expresses how well the backbone conformations of all residues correspond to the known allowed areas in the Ramachandran plot.
Calculate SASA with POPS
Calculate electrostatic potential with APBS through [PDB2PQR](https://server.poissonboltzmann.org/pdb2pqr)