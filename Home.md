Welcome to the EDUC_GT_MATLAB wiki!

# Plan

1. setup matlab and test
2. Matlab external and execute
3. Description des entrées (voir [valery](https://github.com/valeryozenne/Tuto_GT/tree/master/Part2))
   * readout (acquisition)
   * bucket
   * buffer/kspace
   * Image
   * Image Array
4. Expliquer quand utiliser l'un ou l'autre
   * readout -> selfgating
   * bucket -> sparse matrix (comme en CS ça réduit le temps de tranfert)
   * Buffer/kspace -> on a déjà une matrice (attention lors de l'export il faut donner des infos d'une ligne acquise)
5. Exemple de bufferisation dans matlab (MP2RAGE) puis FFT
6. Description des sorties
   * image
   * readout
7. Advanced reconstruction : non cartesian
   * A quoi ressemble le jeu de donnée
   * Reconstruction possible dans gadgetron (C)
   * Librairie externe : bart/nufft +/- dcf