### Main Source:

https://www.nature.com/articles/s41586-021-03819-2

### interesting sources:
* [OpiG blog post](https://www.blopig.com/blog/2021/07/alphafold-2-is-here-whats-behind-the-structure-prediction-miracle/)
* [Technical notes by one of the Nature paper's reviewer](https://moalquraishi.wordpress.com/2021/07/25/the-alphafold2-method-paper-a-fount-of-good-ideas/#more-1384)
two versions
2018 (AlphaFOld)
2020 (AlphaFold2)

AlphaFold is an AI program developed by DeepMind which performs predictions of protein structure.
Predict shape from aa sequence
Very nice result in CASP (Critical Assessment of protein Structure Prediction)
Designed as a deep learning syustem, attention network.
pieces together local chunks first before fitting these into a whole
Trained on sequence and structure on around 170K proteins taken from pdb (~5% of human proteome)
So it is possibe AF is biased toward "easier" structures
but CASP structures are quite different from known.

THe original 2018 AF worked like this:
1. a MSA (multiple sequence alignemt) that compares a protein's sequence with similar ones in database to reveal pairs of aa that do not lie next to each other in a chain but that tend to appear in dandem. This suggests that these trwo amino acids are lcated near each other in the folded protein.
2. use the information from the MSA to train two NNs: one that predict the distance between the pair in the folded protein, and the other that predict the angles of the joi9nts between consecutive aa in the folded protein chain.
3. creates a physically possbile folding arrangement using gradient descent, and refine the structure so it cape close to the first prediction.
AF18 build a multiple sequence alignment (MSA) of homologous protein sequences then extract summary statistics out of this alignment. This summarized information is then fed into a neural network to predict a “distogram”, a matrix of the probabilities of pairwise distances between all Cβ atoms.

current standard:
AF20 work with all raw sequences: at every step it takes the distogram previously predicted and uses it to choose the sequence to use to update the distogram. In this way it start outs building the local structure within individual protein diomains before branching out to more global features (e.g. relative orientation of two domains within a protein).  This way AF2 can use deeper MSA for intra-domain prediction and shallower ones for whole proteins (inter-domain) 

ccompared multiple sequences and looked for aa pairs often ending up close together in folded structures
uses this data to guess distance betwen aa pairs of unknown structures
The new 2020 AF2  also takes into account physical and geometrical constraints that determine how a protein folds.

Struggles to model individual structures in protein complexes, or groups,. whereby interaction with others proteins distort their shape.

AF2 accuracy not high enough for a third of its prediction, and does not increase understanding of protein folding
RMSD might be calculated only by comparing the positions of the alpha-Carbon atoms in the protein backbone – a reasonable way to estimate the accuracy of the overall fold of the protein. Or, it might be calculated over all the atomic positions, a much more rigorous test. 
the method cannot yet reliably tackle predictions of proteins that are components of multi-protein complexes
To do that, we want to be confident of atomic positions to within a margin of around 0.3 Å. AlphaFold 2’s best prediction has an RMSD for all atoms of 0.9 Å. Many of the predictions contributing to their average of 1.6 Å will have deviations in atomic positions even greater than that. 


Rosetta (David Baker, hgead of Institute for protein Design at the UoW)

#(AlphaFold Protein Structure Database)[https://alphafold.ebi.ac.uk/]

Our first release covers over 350,000 structures, including the human proteome - all of the ~20,000 known proteins expressed in the human body - along with the proteomes of 20 additional organisms important for biological research, including yeast, the fruit fly and the mouse.