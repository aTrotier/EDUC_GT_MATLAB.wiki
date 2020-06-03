# Lecture 9 : Prototyping at the scanner with MATLAB  part 2

Title : Prototyping at the scanner with MATLAB part 2

Schedule : June 25, 2020 | 16:00-17:00 

Speakers : Stanislas Rapacchi & Aurélien Trotier

## Summary

 - [Foreword](#foreword)
 - [Procedure for demo](#Procedure for demo)
 - [A brief description of the class used to store readout, kspace or image data](#a-brief-description-of-the-class-used-to-store-readout-kspace-or-image-data)
   - [Readout](#readout)
   - [Kspace](#kspace)
   - [Image](#image)
 - [My First Data Buffered Gadget](#my-first-data-buffered-gadget)
   - [Writing the Buffered Gadget](#writing-the-buffered-gadget)
   - [Writing the XML](#les-issues)
   - [Compilation](#faq)
   - [Reconstruction and visualisation](#reconstruction-and-visualisation)
   - [Exercice 1: Fourier Transform using ismrmrd-python-tool](#exercice-1-fourier-transform-using-ismrmrd-python-tool)
   - [Exercice 2: Fourier Transform using SigPy](#exercice-2-fourier-transform-using-sigpy)
   - [Exercice 3: Fourier Transform using BART](#exercice-3-fourier-transform-using-bart)
   - [Exercice 4: Grappa reconstruction using PyGrappa](#exercice-4-grappa-reconstruction-using-pygrappa)



## Foreword

Cartesian acquisition is a well known and documented type of MRI acquisition and Gadgetron is well equipped to reconstruct this kind of trajectory without going in a matlab/python gadget. non-cartesian acquisition has shown great promises in research however the flexibility in the trajectory choice is not well manage (for now) by Gadgetron during the reconstruction.

In this demo we will show you how to reconstruct a non-cartesian dataset (spiral) using the BART toolbox.

## Setup for demo

After the previous demo, you might be used to the following part : 

First you need to create the gadgetron config file :

* the gadgetron config file : **demo_2_nonCart.xml**
* the matlab function called in from gadgetron : 

* Launch matlab