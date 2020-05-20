Welcome to the EDUC_GT_MATLAB wiki!

# Plan

1. setup matlab and test
2. Matlab external and execute
3. Description des entrées (voir [valery](https://github.com/valeryozenne/Tuto_GT/tree/master/Part2))
   * readout
   * bucket
   * buffer/kspace
4. Expliquer quand utiliser l'un ou l'autre
   * readout -> selfgating
   * bucket -> sparse matrix (comme en CS ça réduit le temps de tranfert)
   * Buffer/kspace -> on a déjà une matrice (attention lors de l'export il faut donner des infos d'une ligne acquise)
5. Exemple de bufferisation dans matlab (MP2RAGE) puis FFT
6. Description des sorties
   * **j'ai pas encore trop regardé les possibilités**
7. Advanced reconstruction with BART
   * Attention avec le soucis de vitesse d'écriture