# Overview

There are a number of different file formats for transforming between difference spaces. The two major types of transformations are affine (linear) transformations and nonlinear warps.

# Affine file types
## FLIRT

Generally use the `.mat` file extension. Just a text file with the affine transformation matrix. An example:

```
0.9988006845  0.02757188983  0.04046092656  23.89935104  
-0.02068207044  0.986610928  -0.1617730237  34.78686629  
-0.04437958531  0.1607421011  0.9859983776  -62.62405962  
0  0  0  1
```

The FLIRT format is not compatible with ANTs, but there is a script included with ANTs that can convert these files to a format that can be used with ANTs functions (and vice-versa): `c3d_affine_tool`.

## ANTS

The version of the engine used by ANTS, ITK (insight toolkit), was updated within the last few years. Confusingly, ANTS has some scripts that use ITK v3 and some that use ITK v4. As a consequence, different ANTS scripts output different file formats.

### Old scripts

The old scripts include:
```bash
ANTS # calculates transformations
WarpImageMultiTransform # applies an arbitrary number of transformations
```
These scripts are still used by the `buildtemplateparallel.sh` script, which we use to create anatomical templates. They output affine transformations in the older ITK format. For example:

```bash
#Insight Transform File V1.0
# Transform 0
Transform: MatrixOffsetTransformBase_double_3_3
Parameters: 0.999979 0.00310613 -0.00568361 -0.00309245 0.999993 0.0024171 0.00569106 -0.00239948 0.999981 -0.220616 0.0119545 1.85387
FixedParameters: 0 0 0
```

The older scripts don't seem to support BSpline interpolation, which generally gives superior performance to the default linear transformation. The new scripts do support BSpline interpolation.

### New scripts

The new scripts include:
```bash
antsRegistration # general registration script
antsRegistrationSyN.sh # less general, easier to use script for common registration types
antsApplyTransforms # general script for applying multiple transformations
```

The affine transformation file format for the new scripts is binary, and cannot easily be viewed as text. The ANTS script ConvertTransformFile can be used to convert binary format files to the old ITK text format.

# Nonlinear (warp) file types

## ANTS

ANTs warp files are saved as .nii.gz files, which I think contain a vector at each voxel mapping that point in space to a different point in space. I've confirmed that a warp file generated using the original ANTS script works with both WarpImageMultiTransform and antsApplyTransforms, so at least the new scripts are backwards compatible with old warp files. Probably the reverse will work also (i.e. using antsRegistration to generate a warp, and WarpImageMultiTransform to apply the warp), but I haven't tested it, and there generally isn't a need for that anyway.