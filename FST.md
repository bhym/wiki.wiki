Wright [1] introduced FST as the correlation between two gametes drawn at random from each sub-population when the correlation of two randomly sampled gametes from the total population is set to zero.  and measures the degree of genetic differentiation of sub-populations 

Limits of Wright:
* neutral genes
* no migration, no selection
* two alleles
* infinitely large sub-populations

Nei [2,3] showed that gene diversity of the total population can be partitioned into its components: intra-subopopulational and inter-subpopulational gene diversities, where gene diversity is defined as the heterozygosity (frequency of heterozygotes) expected under HW equilibrium. His framework has been devised for large number of loci among a finite number of sub-populations, also relaxing the selection/migration constraint.
For Nei, given a biallelic locus in N sub-populations, we have

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;F_{\text{ST}}&space;=&space;\frac{\overline{p^{2}}-\bar{p}^{2}}{\bar{p}(1-\bar{p})}&space;=&space;1-\frac{\bar{p}-\overline{p^{2}}}{\bar{p}-\bar{p}^{2}}})

It is worth noting that the denominator is actually the heterozygosis expected under HW.

This agrees with the usual definition of FST where the numerator is var(_p_), since

![](https://latex.codecogs.com/png.latex?\bg_white&space;\inline&space;{\color{black}&space;\begin{align*}&space;\text{var}(p)&space;&=&space;\frac{1}{N}&space;\sum_{i}(p_{i}-\bar{p})^{2}\\\\&space;&=&space;\frac{1}{N}\sum_{i}(p_{i}^{2}-2p_{i}\bar{p}&plus;\bar{p}^2)\\\\&space;&=&space;\frac{1}{N}\sum_{i}p_{i}^{2}-\frac{1}{N}\sum_{i}(2p_{i}\bar{p})&plus;\frac{1}{N}N\bar{p}^2\\\\&space;&=&space;\frac{1}{N}\sum_{i}p_{i}^{2}-2\bar{p}\left(\frac{1}{N}\sum_{i}p_{i}\right)&plus;\bar{p}^2\\\\&space;&=&space;\overline{p^{2}}-2\bar{p}\bar{p}&plus;\overline{p}^2\\\\&space;&=&space;\overline{p^{2}}-2\bar{p}^{2}&plus;\overline{p}^{2}\\\\&space;&=&space;\overline{p^{2}}-\bar{p}^{2}&space;\end{align}})

In the case of multi-allelic loci, Nei defines

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;F_{\text{ST}}&space;=&space;\frac{H_{T}-H_{S}}{H_{T}}})

where expected heterozygosis overall and across subpops are respectively defined as

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;H_{T}=&space;1&space;-&space;\sum_{k}&space;\overline{p_{k}}^{2}&space;})

and

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;H_{S}&space;=&space;\frac{\sum_{i}w_{i}H_{S{i}}}{\sum_{i}w_{i}};&space;H_{S_{i}}=&space;1&space;-&space;\sum_{k}p_{ik}^{2}&space;}) 

If the sub-populations all contribute equally to the total population

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;H_{S}&space;=&space;\frac{1}{N}\sum_{i}H_{S{i}}&space;})

This again agrees with the usual definition of FST where the numerator is var(_p_), since

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;\begin{align*}&space;H_{T}-H_{S}&=1-\sum_{k}\overline{p_{k}}^{2}-\frac{1}{N}\sum_{i}\left(1-\sum_{k}p_{ik}^2\right)\\\\&space;&=1-\sum_{k}\overline{p_{k}}^{2}-\frac{1}{N}\sum_{i}1&plus;\frac{1}{N}\sum_{i}\sum_{k}p_{ik}^2\\\\&space;&=1-\sum_{k}\overline{p_{k}}^{2}-\frac{1}{N}N&plus;\frac{1}{N}\sum_{i}\sum_{k}p_{ik}^2\\\\&space;&=1-\sum_{k}\overline{p_{k}}^{2}-1&plus;\sum_{k}\frac{1}{N}\sum_{i}p_{ik}^2\\\\&space;&=-\sum_{k}\overline{p_{k}}^{2}&plus;\sum_{k}\overline{p_{k}^2}\\\\&space;&=\sum_{k}\overline{p_{k}^2}-\sum_{k}\overline{p_{k}}^{2}\\\\&space;&=\sum_{k}\overline{p_{k}^2}-\overline{p_{k}}^{2}\\\\&space;&=\sum_{k}var(p_{k})&space;\end{align}&space;})

FST always lies between 0 and 1, and is zero if and only if ![](https://latex.codecogs.com/png.latex?\bg_white&space;\inline&space;{\color{black}&space;H_{T}&space;=&space;H_{S}}). FST increases as the genetic differentiation between the various sub-populations increases, and the theoretical maximum of 1 is reached if and only if each sub-population is entirely monomorphic (and homozygous).

***
It is also possible to express Nei's multiallelic FST in terms of expected and total **homo**zygosis, in which case we have:

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}h_{T}=1-H_{T}=\sum_{k}\overline{p_{k}}^{2}})

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}h_{S}=\frac{\sum_{i}w_{i}h_{S{i}}}{\sum_{i}w_{i}};&space;~~&space;h_{S_{i}}=&space;1&space;-&space;H_{S_{i}}=\sum_{k}p_{ik}^{2}})

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}F_{\text{st}}=\frac{H_{T}-H_{S}}{H_{T}}&space;=&space;\frac{1-h_{T}-(1-h_{S})}{1-h_{T}}&space;=&space;\frac{h_{S}&space;-&space;h_{T}}{1-h_{T}}&space;})
***

Nei's FST formula can be simplified for pairwise comparison (i.e. calculation between two populations) as long as those have the same contribution to the total population. In this case:

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}\begin{align*}H_{T}&=1-\sum_{k}\overline{p_{k}}^{2}=1-\sum_{k}\left[\frac{1}{2}(p_{1k}&plus;p_{2k})\right]^{2}\\\\&=1-\frac{1}{4}\sum_{k}(p_{1k}&plus;p_{2k})^{2}\end{align}})

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}\begin{align*}{}H_{S}&=\frac{1}{N}\sum_{i}\left(1-\sum_{k}p_{ik}^{2}\right)=\frac{1}{2}\left[\left(1-\sum_{k}p_{1k}^{2}\right)&plus;\left(1-\sum_{k}p_{2k}^{2}\right)\right]=\frac{1}{2}\left[2-\sum_{k}(p_{1k}^{2}&plus;p_{2k}^{2})\right]\\\\&=1-\frac{1}{2}\sum_{k}(p_{1k}^{2}&plus;p_{2k}^{2})\end{align}})


![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;\begin{align*}H_{T}-H_{S}&=\left(1-\frac{1}{4}\sum_{k}(p_{1k}&plus;p_{2k})^{2}\right)-\left(1-\frac{1}{2}\sum_{k}(p_{1k}^{2}&plus;p_{2k}^{2})\right)\\\\&=-\frac{1}{4}\sum_{k}(p_{1k}&plus;p_{2k})^{2}&space;&plus;\frac{1}{2}\sum_{k}(p_{1k}^{2}&plus;p_{2k}^{2})\\\\&=\frac{1}{4}\left[-\sum_{k}(p_{1k}&plus;p_{2k})^{2}&plus;2\sum_{k}(p_{1k}^{2}&plus;p_{2k}^{2})\right]\\\\&=\frac{1}{4}\sum_{k}\left[-(p_{1k}&plus;p_{2k})^{2}&plus;2(p_{1k}^{2}&plus;p_{2k}^{2})\right]\\\\&=\frac{1}{4}\sum_{k}\left[2p_{1k}^{2}&plus;2p_{2k}^{2}-(p_{1k}&plus;p_{2k})^{2}\right]\\\\&=\frac{1}{4}\sum_{k}\left[2p_{1k}^{2}&plus;2p_{2k}^{2}-(p_{1k}^{2}&plus;2p_{1k}p_{2k}&plus;p_{2k}^{2})\right]\\\\&=\frac{1}{4}\sum_{k}\left[2p_{1k}^{2}&plus;2p_{2k}^{2}-p_{1k}^{2}-2p_{1k}p_{2k}-p_{2k}^{2}\right]\\\\&=\frac{1}{4}\sum_{k}\left[p_{1k}^{2}-2p_{1k}p_{2k}&plus;p_{2k}^{2}\right]\\\\&=\frac{1}{4}\sum_{k}(p_{1k}-p_{2k})^{2}\end{align}})

![](https://latex.codecogs.com/png.latex?\bg_white&space;{\color{black}&space;\begin{align*}F_{ST}&=\frac{H_{T}-H_{S}}{H_{T}}=\frac{\frac{1}{4}\sum_{k}(p_{1k}-p_{2k})^{2}}{1-\frac{1}{4}\sum_{k}(p_{1k}&plus;p_{2k})^{2}}=\frac{\frac{1}{4}\sum_{k}(p_{1k}-p_{2k})^{2}}{\frac{4-\sum_{k}(p_{1k}&plus;p_{2k})^{2}}{4}}=\frac{\frac{1}{4}\sum_{k}(p_{1k}-p_{2k})^{2}}{\frac{1}{4}(4-\sum_{k}(p_{1k}&plus;p_{2k})^{2})}\\\\&=\frac{\sum_{k}(p_{1k}-p_{2k})^{2}}{4-\sum_{k}(p_{1k}&plus;p_{2k})^{2}}\end{align}})

