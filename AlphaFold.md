### Interesting links:
[Foldseek](https://search.foldseek.com/search) 
[Aggregated Views of Proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins/P06766/structures)
### Main Source:

[Nature paper](https://www.nature.com/articles/s41586-021-03819-2)  (2021-07-15)

### interesting sources:
* [OpiG blog post](https://www.blopig.com/blog/2021/07/alphafold-2-is-here-whats-behind-the-structure-prediction-miracle/)  (2021-07)
* [Technical notes by one of the Nature paper's reviewer](https://moalquraishi.wordpress.com/2021/07/25/the-alphafold2-method-paper-a-fount-of-good-ideas/#more-1384) (2021-07-25)
* [EMBL webinar](https://youtu.be/UqeQfRDA8Yk)  (2021-09-08)
* [Kendrew lecture (pt1 --- Hassabis)](https://www.youtube.com/watch?v=sm-VkgVX-2o) (2021-10-20)
* [Kendrew lecture (pt2 --- Jumper)](https://www.youtube.com/watch?v=jTO6odQNp90) (2021-10-20)
* [sokrypton youtu] (https://www.youtube.com/watch?v=Rfw7thgGTwI) (2021-08-06)
* [sokrypton slides] (https://docs.google.com/presentation/d/1mnffk23ev2QMDzGZ5w1skXEadTe54l8-Uei6ACce8eI) (2021-08-06)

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
AF20 work with all raw sequences: at every step it takes the distogram previously predicted and uses it to choose the sequence to use to update the distogram. In this way it start outs building the local structure within individual protein domains before branching out to more global features (e.g. relative orientation of two domains within a protein). 


Rosetta (David Baker, hgead of Institute for protein Design at the UoW)

#(AlphaFold Protein Structure Database)[https://alphafold.ebi.ac.uk/]

Our first release covers over 350,000 structures, including the human proteome - all of the ~20,000 known proteins expressed in the human body - along with the proteomes of 20 additional organisms important for biological research, including yeast, the fruit fly and the mouse.