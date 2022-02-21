# Post-processing on Meshlab

From the previous steps, you should have:
* rh.stl
* lh.stl
* subcortical7.stl
* subcortical8.stl
* subcortical46.stl
* subcortical47.stl

in `output/mri/` folder.

<br>

Here, we explain how to perform post-processing on these files to get them ready for 3D printing.



## Pre-requisite
*  Install [Meshlab](https://www.meshlab.net/#download).


## Step 1: Process Cortex
#### 1. Open Meshlab.
#### 2. Import right hemisphere .stil file

`Files > Import Mesh > rh.stl`

You should see a 3D model of the right hemisphere on Meshlab.

#### 3. Perform smoothing

`Filters > Smoothing, Fairing and Deformation > ScaleDependent Laplacian Smooth` 
* Smoothing steps: 100
* delta - perc on: 0.1
* Click Apply


<img src="https://github.com/printyourbrain/PrintYourBrain/blob/main/resources/post-processing_smoothing.png" width="350"/>


#### 4. Export Mesh

`File > Export Mesh As > rh_final.stl` (or any other name of your choice)

* select Binary encoding
* deselect Materialise Color Encoding
* Click Ok

#### 5. Close Mesh. Repeat with the left hemisphere (lh.stl)

<br>

Outputs: `rh_final.stl`, `lh_final.stl`

<br>

## Step 2: Process Cerebellum
#### 1. Import the 4 cerebellum files

`Files > Import Mesh >`
Open all 4 cerebellum .stl files
* subcortical7.stl
* subcortical8.stl
* subcortical46.stl
* subcortical47.stl


#### 2. Merge the four files into one

`Filters > Mesh Layer > Flatten Visible Layers > Apply`

This will merge the four files into one layer.


#### 3. Perform smoothing (twice)

`Filters > Smoothing, Fairing and Deformation > ScaleDependent Laplacian Smooth` 

* Smoothing steps: 100
* delta - perc on: 0.1
* Click Apply

<br>


`Filters > Smoothing, Fairing and Deformation > ScaleDependent Laplacian Smooth`
* Smoothing steps: 75
* delta - perc on: 0.1
* Click Apply


#### 4. Export Mesh

`File > Export Mesh As > cerebellum_final.stl` (or any other name)
* select Binary encoding
* deselect Materialise Color Encoding
* Click Ok


## Done! 
You will have the following files:
* rh_final.stl
* lh.final.stl
* cerebellum_final.stl

These files are ready to be 3D printed 🧠🔥