# Lecture 9 : Prototyping at the scanner with MATLAB  part 2

Title : Prototyping at the scanner with MATLAB part 2

Schedule : June 25, 2020 | 16:00-17:00 

Speakers : Stanislas Rapacchi & Aurélien Trotier

## Summary

 - [Foreword](#foreword)
 - [Setup for demo](#Setup-for-demo)
 - [Take a look at the data](#Take-a-look-at-the-data)
 - [Reconstruction of non-cartesian data using BART](#Reconstruction-of-non-cartesian-data-using-BART)

## Foreword

Cartesian acquisition is a well known and documented type of MRI acquisition and Gadgetron is well equipped to reconstruct this kind of trajectory without going in a matlab/python gadget. non-cartesian acquisition has shown great promises in research however the flexibility in the trajectory choice is not well manage (for now) by Gadgetron during the reconstruction.

In this demo we will show you how to reconstruct a non-cartesian dataset (spiral) using the BART toolbox.

## Setup for demo

After the previous demo, you might be used to the following part : 

First you need to create the gadgetron config file **demo_2_nonCart.xml**.

Because we use a matlab gadget to manage the non-cartesian reconstruction, the config file is equivalent to a standard cartesian config file finishing by the **BucketToBufferGadget** before the call to matlab.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <version>2</version>

    <readers>
        <reader>
            <dll>gadgetron_core_readers</dll>
            <classname>AcquisitionReader</classname>
        </reader>
        <reader>
            <dll>gadgetron_core_readers</dll>
            <classname>WaveformReader</classname>
        </reader>
    </readers>

    <writers>
        <writer>
            <dll>gadgetron_core_writers</dll>
            <classname>ImageWriter</classname>
        </writer>
    </writers>

    <stream>
        <gadget>
            <dll>gadgetron_mricore</dll>
            <classname>NoiseAdjustGadget</classname>
        </gadget>

        <gadget>
            <dll>gadgetron_mricore</dll>
            <classname>RemoveROOversamplingGadget</classname>
        </gadget>

        <gadget>
          <name>PCA</name>
          <dll>gadgetron_mricore</dll>
          <classname>PCACoilGadget</classname>
        </gadget>

        <gadget>
          <name>CoilReduction</name>
          <dll>gadgetron_mricore</dll>
          <classname>CoilReductionGadget</classname>
          <property name="coils_out" value="4"/>
        </gadget>

          <!-- Data accumulation and trigger gadget -->
    <gadget>
        <name>AccTrig</name>
        <dll>gadgetron_mricore</dll>
        <classname>AcquisitionAccumulateTriggerGadget</classname>
        <property><name>trigger_dimension</name><value>repetition</value></property>
        <property><name>sorting_dimension</name><value></value></property>
    </gadget>

    <gadget>
        <name>BucketToBuffer</name>
        <dll>gadgetron_mricore</dll>
        <classname>BucketToBufferGadget</classname>
        <property><name>N_dimension</name><value>phase</value></property>
        <property><name>S_dimension</name><value>set</value></property>
        <property><name>split_slices</name><value>false</value></property>
        <property><name>ignore_segment</name><value>true</value></property>
        <property><name>verbose</name><value>true</value></property>
    </gadget>
    
        <external>
            <!-- Connect to a running process on port 18000. -->
            <connect port="18000"/>

            <!-- The configuration is sent to the external process. It's left pretty empty here. -->
            <configuration/>
        </external>
    </stream>
</configuration>
```

Then we will create a matlab function which will be called by Gadgetron : **GT_reco_nonCart.m**

```matlab
function GT_reco_nonCart(connection)
disp("GT_reco_nonCart was called.")
next_acquisition = @connection.next;

acquisition = next_acquisition(); % Call input function to produce the next 
end
```



This function is pretty empty but we want to prototype the reconstruction from there.

## Take a look at the data

We first want to know how is stored the non-cartesian data and what field is available. Put a breakpoint on end and take a look at **acquisition**. Some fields are empty, like **acquisition.bits.reference** which means no readout has been tag as a reference readout in the sequence. 

In the buffer we have access to these fields :

```
acquisition.bits.buffer.data
acquisition.bits.buffer.trajectory
acquisition.bits.buffer.density
acquisition.bits.buffer.headers
acquisition.bits.buffer.sampling_description
```

**Note that density is empty**

Lets see the size of the data and trajectory and deduce who is what

```matlab
K>> size(acquisition.bits.buffer.data)

ans =

        2554          48           1           4

K>> size(acquisition.bits.buffer.trajectory)

ans =

           3        2554          48
```

data :

* 2554 -> readout lenght
* 48 -> spiral interleaves
* 4 -> channel

trajectory : 

* 2554 -> readout lenght
* 48 -> spiral interleaves
* 3 -> kx/ky/kz trajectory

**However, we know that it is a 2D-spiral acquistion. Why do we have a kz trajectory ?**

We have to investigate, let's plot the first spiral interleaves of the trajectory and the "kz trajectory" :

```matlab
figure; 
subplot(2,1,1);plot(acquisition.bits.buffer.trajectory(1,:,1),...
										acquisition.bits.buffer.trajectory(2,:,1));
subplot(2,1,2);plot(acquisition.bits.buffer.trajectory(3,:,1));
```

So the first 2 dimensions are the kx/ky trajectory for sure. 

Finding the last one is a bit tricky, it is the density compensation function used to compensate the oversampling of the kspace during the gridding reconstruction. 

We can ask ourself why it is not store in the empty **density**. Short answer, in 2010 it was used like that and some C++ gadgets (like the [GriddingReconGadget](https://github.com/gadgetron/gadgetron/blob/master/gadgets/mri_noncartesian/GriddingReconGadgetBase.hpp)) know that the 3rd dimension store the **density** for 2D non-cartesian acquisition.



## Correct the reader

We want to correct our reader to take into account this "feature". Let's dive in the gadgetron-matlab. In **gadgetron-matlab/+gadgetron/+external/+readers** folder you can find all the reader available to read the data. We will create a new one based on the **read_recon_data.m** which is the one used when data are sent after the **BucketToBuffer gadget**.

Copy the **read_recon_data.m** to a new file **read_recon_data_and_separated_density_weights.m** and add this function at the end which separate the trajectory/density.

```matlab
function buffer = separate_traj_and_dcw(buffer) % retrocompatibility
    if(~isempty(buffer) && isempty(buffer.density) && ~isempty(buffer.trajectory))
        if(buffer.headers.trajectory_dimensions(1) == 3)
            buffer.density = buffer.trajectory(3,:,:);
            buffer.trajectory(3,:,:)=[];	  	    
            buffer.headers.trajectory_dimensions=... 	   
            			2*ones(size(buffer.headers.trajectory_dimensions));
        end
    end
end
```

We now need to call this function in the **read_recon_bit** function (available in this file) for both the buffer and the reference :

```matlab
function recon_bit = read_recon_bit(socket)
    recon_bit.buffer = read_recon_buffer(socket);
    recon_bit.buffer = separate_traj_and_dcw(recon_bit.buffer);
    recon_bit.reference = gadgetron.external.readers.read_optional(socket, @read_recon_buffer);
    recon_bit.reference = separate_traj_and_dcw(recon_bit.reference);
end
```

Our new reader is ready, in order to use it during the call we can use the **connection.add_reader** method of the connection object before reading the acquisition.

```matlab
function GT_reco_nonCart(connection)
disp("GT_reco_nonCart was called.")

connection.add_reader(uint32(gadgetron.Constants.RECON_DATA), @gadgetron.external.readers.read_recon_data_and_separated_density_weights);

next_acquisition = @connection.next;
acquisition = next_acquisition(); % Call input function to produce the next 
end
```

With that modification we now have a clean acquisition object :

```matlab
K>> size(acquisition.bits.buffer.density)

ans =

          1          2554           48

K>> size(acquisition.bits.buffer.trajectory)

ans =

           3        2554          48
```



### First conclusion

We are able to read the non-cartesian data in matlab. As we saw, non-cartesian acquisition are often not well tagged/filled and requires to check the data/trajectory.



## Reconstruction of non-cartesian data using BART