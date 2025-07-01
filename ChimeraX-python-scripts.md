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

