Welcome to the EDUC_GT_MATLAB wiki!

# Plan

1. setup matlab and test
2. Matlab external and execute
3. Description des entrées (voir [valery](https://github.com/valeryozenne/Tuto_GT/tree/master/Part2))
   * acquisition
   * bucket
   * buffer
   * Image
   * Image Array
4. Expliquer quand utiliser l'un ou l'autre
   * acquisition -> selfgating / ajouter traj / sliding window / filtre
   * bucket -> sparse matrix (comme en CS ça réduit le temps de tranfert) / non cartesienn
   * Buffer -> généralement on préfère travailler sur ça
5. Description des sorties **a voir ce que stan a fait**
   * image
   * readout
6. MP2RAGE -> 2 méthodes de reconstruction
   * Bucket -> Montrer la différence de temps de tranfert comme exemple
   * Buffer -> code clean de stan
   * Utilisation de bart ??
7. Non-cartésien 
   * 2D Reco dans matlab Bart et/ou https://github.com/marcsous/nufft_3d
   * 3D Reco dans matlab Bart -> parler dcf   
   * Ajouter trajectoire à acquisition et reconstruire avec gadgetron.