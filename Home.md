Welcome to the EDUC_GT_MATLAB wiki!

# Plan

1. Setup matlab and verify installation
2. Matlab external and execute
   * Running a Matlab gadget
   * Joining a Matlab session to debug
3. Description of available input(in)/output(out)
   * acquisition  (in&out)
   * bucket       (in)
   * buffer       (in)
   * imagearray   (in&out)
   * image        (in&out)
4. Context for each case above
   * acquisition -> selfgating / add traj / sliding window / filter
   * bucket      -> sparse matrix (CS) / non-Cartesian
   * Buffer      -> preferable, sorted acquisition data
   * imagearray  -> image processing (mapping)
   * image       -> masking, segmentation
6. Demo 1: MP2RAGE reconstruction
   * Bucket -> Show workflow latency difference
   * Buffer -> Enhancing steps to allow multiple dimensions
   * Reconstruction with BART (called from Matlab)
   * Image processing gadget
7. Demo 2: Non-Cartesian 
   * Reconstruction in Matlab (NUFFT or https://github.com/marcsous/nufft_3d)
   * Reconstruction using BART from Matlab
   * Add trajectory to acquisition and forward to gadgetron GriddingGadget