# Introduction to Matlab environment

	### Review formalism of Matlab scripts and code

* Classes, packages in +folder, nested functions

Matlab can package a set of functions and classes in a folder starting with a `+` sign. By adding the parent folder in Matlab PATH, the whole package is exposed and can be called subsequently. If the gadgetron add-on has been added, from the `+gadgetron` folder, the class Constants can be called in Matlab:

```
>>gadgetron.Constants.ERROR

ans =

  uint16

   8
```

A lot of nested functions are employed in the following demonstration. Nested functions have a limited scope of definition.

```matlab
function next = noise_adjust(input, header)

noise_matrix        = [];

function transformation = calculate_whitening_transformation(data)
    covariance = (1.0 / (size(data, 1) - 1)) * (data' * data); 
    transformation = inv(chol(covariance, 'upper'));
end

function acquisition = apply_whitening_transformation(acquisition)
    acquisition.data = acquisition.data * noise_matrix; 
end

function acquisition = handle_noise(acquisition)    
        if acquisition.is_flag_set(acquisition.ACQ_IS_NOISE_MEASUREMENT)
   noise_matrix = calculate_whitening_transformation(acquisition.data);
        else 
   acquisition = apply_whitening_transformation(acquisition);
        end
end

next = @() handle_noise(input());

end
```

The variable noise_matrix is shared among all nested functions. One function can define it, while another can use it internally. Safeguards have been remove for clarity, they are the user's responsibility! 

* Data types and available input(in)/output(out)
  * acquisition  (in&out)     -> self-gating / add trajectory / sliding window / filter
  * bucket          (in)             -> sparse matrix (CS) / non-Cartesian acquisition
  * buffer           (in)             -> sorted acquisition data (assuming Cartesian)
  * imagearray  (in)             -> image processing (mapping)
  * image            (in&out)   -> masking, segmentation

These objects contain multiple objects inside, including:

​           Data, Headers, Waveforms, Metadata, Trajectory, Density

We will not review all these objects, their definitions, readers and writers (when completed) being available within the code.

== Let's move these parts into the next part==

* Retrieve protocol headers (former xml) in Matlab

While data (acquisition or image) carry individual headers, the global protocol header is the key to multiple parameters. Reader/writer for the protocol header are stored as:

 Writer to a xml format:  	 

```
gadgetron.type.xml.serialize
```

 Reader from a xml string:  

```
gadgetron.type.xml.deserialize
```

The xml header has been discussed during Day 2 by Vinai Roopchansingh & J. Andrew Derbyshire. This header is automatically appended to the "Connection" and available at any step as :

```
connection.header
```

* Connection next actions