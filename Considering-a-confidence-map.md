This tutorial illustrates how to use the COMMIT framework considering a _confidence map_ in the optimization process. The initial procedure is the same as [Getting Started](Getting-started). On the step **Fit the model to the data** the parameter `confidence_map_filename` and `confidence_map_rescale` are set to consider the confident map. 

- The `confidence_map_filename` is the path to a 3D or 4D NIFTI file with the confidence values. This file must have the same geometry (voxel size and number of voxels) as the data set used (`DWI.nii.gz` in this example). 
- It is possible to rescale the values to the range [0, 1] by setting the parameter `confidence_map_rescale=True`.
- The confidence map is used to create the diagonal matrix **W** of the cost function: `argmin_x 0.5*|| sqrt(W) ( Ax-y ) ||_2^2`. The default value of **W** is the identity.
- If the confidence map is used, when saving the results, two additional files are added to the default output: `fit_NRMSE_adjusted.nii.gz` and `fit_RMSE_adjusted.nii.gz`. Those are the Normalized Root Mean Square Error and Root Mean Square Error respectively, weighted by the confidence map. 

## Download data

**Download and extract the example dataset** used in the [Getting Started](Getting-started) tutorial:

- [MRI data](files/demo01_data.zip)
- [tractogram](files/demo01_fibers.tck)

## Initial setup

Open the *Python interpreter* and go to the folder obtained after extracting the ZIP archive, e.g. `demo01_data`. 
This step precomputes the *rotation matrices* used internally by COMMIT to *create the lookup table* for the response functions:

```python
import commit
commit.core.setup()
```

## Import the tractogram

Now, run the following commands:

```python
from commit import trk2dictionary
trk2dictionary.run(
    filename_tractogram = 'demo01_fibers.tck',
    filename_peaks      = 'peaks.nii.gz',
    filename_mask       = 'WM.nii.gz',
    fiber_shift         = 0.5,
    peaks_use_affine    = True
)
```

## Load the diffusion data

First, we need to convert the *bvals/bvecs pair* to a *single scheme file*, using the  `fsl2scheme` function of AMICO:

```python
import amico
amico.util.fsl2scheme( 'bvals.txt', 'bvecs.txt', 'DWI.scheme' )
```

Now, load the data (see [our conventions](Conventions#folder-structure) on the folder structure):

```python
mit = commit.Evaluation( '.', '.' )
mit.load_data( 'DWI.nii.gz', 'DWI.scheme' )
```

## Set the forward model

Setup the parameters of the model and **generate the lookup tables**:

```python
mit.set_model( 'StickZeppelinBall' )
d_par   = 1.7E-3             # Parallel diffusivity [mm^2/s]
d_perps = [ 0.51E-3 ]        # Perpendicular diffusivity(s) [mm^2/s]
d_isos  = [ 1.7E-3, 3.0E-3 ] # Isotropic diffusivity(s) [mm^2/s]
mit.model.set( d_par, d_perps, d_isos )
mit.generate_kernels( regenerate=True )
mit.load_kernels()
```

## Load the sparse data-structure

Load in memory the sparse data-structure previously created with `trk2dictionary.run()`:

```python
mit.load_dictionary( 'COMMIT' )
```

## Build the linear operator A

```python
mit.set_threads()
mit.build_operator()
```

NB: the *number of threads* is automatically set to the maximum number found in the system, but this value can be manually set, e.g., `mit.set_threads( 1 )`.

## Fit the model to the data

To fit the model to the data enameling the use of a confidence map, run:

```python
mit.fit( tol_fun=1e-3, max_iter=1000, confidence_map_filename='WM.nii.gz', confidence_map_rescale=True )
```
Before the optimization process starts, the confidence map is loaded and the corresponding information is displayed:

```
-> Loading confidence map:
	* Extending the confidence map volume to match the DWI signal volume(s)... 
		- dim    : 106 x 106 x 60 x 100
		- pixdim : 2.000 x 2.000 x 2.000
   [ 0.7 seconds ]
[ WARNING ] All voxels in the confidence map have the same value. The confidence map will not be used
```
In this example, we used the 'WM.nii.gz', as all voxels considered have the same value the confidence map is discarded. 

Another example

```python
mit.fit( tol_fun=1e-3, max_iter=1000, confidence_map_filename='DWI_noise.nii.gz', confidence_map_rescale=True )
```
Before the optimization process starts, the confidence map is loaded and the corresponding information is displayed:

```
-> Loading confidence map:
	* Extending the confidence map volume to match the DWI signal volume(s)... 
		- dim    : 106 x 106 x 60 x 100
		- pixdim : 2.000 x 2.000 x 2.000
   [ 3.0 seconds ]

   [Confidence map interval was scaled from the original [0.4, 24.3] to the intended [0.0, 1.0] linearly]
```

In this case, the content of the confidence map is valid and it will be used. 

## Storing the results

The *estimated streamline weights*, i.e., `streamline_weights.txt`, and the voxelwise output maps, i.e., `fit_RMSE.nii.gz`, can be stored to files as follows:

```python
mit.save_results()
```

As shown in the output, the results are saved in the folder `Results_StickZeppelinBall`:

```
-> Saving results to "Results_StickZeppelinBall/*":
	* Fitting errors:
		- RMSE...  [ 0.065 +/- 0.021 ]
		- NRMSE... [ 0.128 +/- 0.044 ]
		- RMSE considering the confidence map...  [ 0.065 +/- 0.021 ]
		- NRMSE considering the confidence map... [ 0.128 +/- 0.044 ]
	* Voxelwise contributions:
		- Intra-axonal... [ OK ]
		- Extra-axonal... [ OK ]
		- Isotropic...    [ OK ]
	* Configuration and results:
		- streamline_weights.txt... [ OK ]
		- results.pickle...         [ OK ]
   [ 2.5 seconds ]
```  
If the confidence map is used, two additional files to the standard output are created `fit_NRMSE_adjusted.nii.gz` and `fit_RMSE_adjusted.nii.gz`. 
