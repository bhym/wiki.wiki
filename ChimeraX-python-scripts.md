Save a multifasta where each sequence is selection and each header is UID/model name (for af, change accordingly)
```
import os
from chimerax.atomic import selected_residues

# Get selected residues
residues = selected_residues(session)

# Group residues by (model name, chain id)
chain_res_dict = {}
for r in residues:
    model_name = os.path.splitext(r.structure.name)[0]  # remove .pdb or other extensions
    key = (model_name, r.chain_id)
    chain_res_dict.setdefault(key, []).append(r)

# Write sequences to a multi-FASTA file
with open("selected_sequences.fasta", "w") as f:
    for (model_name, chain_id), res_list in chain_res_dict.items():
        # Sort residues by position
        sorted_res = sorted(res_list, key=lambda r: r.number)
        # Get 1-letter codes
        sequence = ''.join([r.one_letter_code if r.one_letter_code else '?' for r in sorted_res])
        # Write to FASTA
        f.write(f">{model_name}_chain_{chain_id}\n{sequence}\n")
```

Fill gaps in selection (i.e. add to the selection all the residues between selected, non connected residues)
```
from chimerax.atomic import selected_residues, all_atomic_structures
sel_residues = set(selected_residues(session))
for s in all_atomic_structures(session):
	for c in s.chains:
		first_sel = last_sel = None
		for i, r in enumerate(c.residues):
			if not r:
				continue
			if r in sel_residues:
				if first_sel is None:
					first_sel = last_sel = i
				else:
					last_sel = i
		if first_sel is not None:
			for r in c.residues[first_sel:last_sel+1]:
				if r and r not in sel_residues:
					r.atoms.selecteds = True
```
