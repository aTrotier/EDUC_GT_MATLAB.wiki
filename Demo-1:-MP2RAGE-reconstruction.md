## Demo 1: MP2RAGE reconstruction

##### Bucket -> Show workflow latency difference

Aurélien?

##### Buffer -> Enhancing steps to allow multiple dimensions



##### Reconstruction with BART (called from Matlab)



##### Image processing gadget

Finally, the MP2RAGE image reconstruction can be performed by existing Gadgetron gadgets and only the image processing step can be included in a Matlab gadget. This exercise aims at inserting an image->image Matlab gadget that accumulates the 2 incoming images and outputs the MP2RAGE image as an extra series.

Let us start over from a simple configuration file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <version>2</version>
    <readers>
        <reader>
            <dll>gadgetron_mricore</dll>
            <classname>GadgetIsmrmrdAcquisitionMessageReader</classname>
        </reader>
        <reader>
            <dll>gadgetron_mricore</dll>
            <classname>GadgetIsmrmrdWaveformMessageReader</classname>
        </reader>
    </readers>
    <writers>
        <writer>
            <dll>gadgetron_mricore</dll>
            <classname>MRIImageWriter</classname>
        </writer>
    </writers>
    
    <stream>
        <gadget>
            <name>RemoveROOversampling</name>
            <dll>gadgetron_mricore</dll>
            <classname>RemoveROOversamplingGadget</classname>
        </gadget>

        <gadget>
            <name>AccTrig</name>
            <dll>gadgetron_mricore</dll>
            <classname>AcquisitionAccumulateTriggerGadget</classname>
        </gadget>

        <gadget>
            <name>Buffer</name>
            <dll>gadgetron_mricore</dll>
            <classname>BucketToBufferGadget</classname>
            <property>
                <name>split_slices</name>
                <value>true</value>
            </property>
        </gadget>

        <gadget>
            <name>SimpleRecon</name>
            <dll>gadgetron_mricore</dll>
            <classname>SimpleReconGadget</classname>
        </gadget>

        <gadget>
            <name>ImageArraySplit</name>
            <dll>gadgetron_mricore</dll>
            <classname>ImageArraySplitGadget</classname>
        </gadget>

        <gadget>
            <name>Extract</name>
            <dll>gadgetron_mricore</dll>
            <classname>ExtractGadget</classname>
        </gadget>

        <gadget>
            <name>ImageFinish</name>
            <dll>gadgetron_mricore</dll>
            <classname>ImageFinishGadget</classname>
        </gadget>
    </stream>
</configuration>
```

A new Matlab gadget is inserted as Image objects are created in the stream, after the ImageArraySplit gadget, before the Extract gadget:

```xml
<external>
   <execute name="gadgetron.custom.MP2RAGEcombination" type="matlab"/>
   <configuration/>
</external>
```

This new Matlab script will receive Image objects. We can even filter for these objects, to ensure stability.

```matlab
function next = passthrough_images(connection)

connection.filter('gadgetron.types.Image')
%init the accumulating array and a counter
allimages = gadgetron.types.Image.empty();
counter=0;

function accumulate()
        
    while true
        counter = counter+1;
        allimages(counter) = connection.next(); %get next image
        connection.send(allimages(counter));       %send it away immediatly
    end

end

tic, gadgetron.consume(@accumulate); toc
end
```

Let us create a function that can compute the MP2RAGE image:

```matlab
function MP2RAGE = MP2RAGE_combineEchos(img1, img2)
    multiFactor=mean(abs(img2(:)));  % for scaling
    MP2RAGE = real((conj(img1).*img2-multiFactor)...
        ./(abs(img1).^2+abs(img2).^2+2*multiFactor));

end
```

We want this function to produce the MP2RAGE combination once 2 images (the 2 'echoes') have been received. This terminal condition is inserted in the `while` loop:

```matlab
if counter==2 % terminal condition
    MP2RAGE = MP2RAGE_combineEchos(allimages(1).data,allimages(2).data);
    %use first image as template, just replace data
    allimages(1).data=MP2RAGE;
    %the data type changed from 'complex' to 'real'
    allimages(1).header.image_type = gadgetron.types.Image.REAL;
    %increment series index
    allimages(1).header.image_series_index=images(1).header.image_series_index+1;
    %send
    connection.send(allimages(1));
    break; 
end
```

Eventually, the script looks like this:

```matlab
function next = passthrough_images(connection)

connection.filter('gadgetron.types.Image')
%init the accumulating array and a counter
allimages = gadgetron.types.Image.empty();
counter=0;

function allimg = accumulate()

    while true
        counter = counter+1;
        allimages(counter) = connection.next(); %get next image
        connection.send(allimages(counter));       %send it away immediatly

        if counter==2 % terminal condition
            MP2RAGE = MP2RAGE_combineEchos(allimages(1).data,allimages(2).data);
            %use first image as template
            allimages(1).data=MP2RAGE;
            %the data type changes from 'complex' to 'real'
            allimages(1).header.image_type = gadgetron.types.Image.REAL;
            %increment series index
            allimages(1).header.image_series_index=allimages(1).header.image_series_index+1;
            %send
            connection.send(allimages(1));
            break; 
        end
	end

	allimg=allimages;
end

function MP2RAGE = MP2RAGE_combineEchos(img1, img2)
    multiFactor=mean(abs(img2(:)));  % for scaling
    MP2RAGE = real((conj(img1).*img2-multiFactor)...
        ./(abs(img1).^2+abs(img2).^2+2*multiFactor));

end

tic, gadgetron.consume(@accumulate); toc
end
```



