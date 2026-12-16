# MRI data from a human ex vivo brainstem specimen

Magnetic resonance imaging (MRI) was used to acquire a 50 µm isotropic
anatomical image of an ex vivo human brainstem specimen (7 T Agilent scanner,
gradient-echo sequence).

## Files

- `sub-S01/anat/sub-S01_T2w.nii.gz`: the original NIfTI image (int16, RAS, 50 µm).
- `sub-S01/anat/sub-S01_T2w.ome.zarr/`: the same voxels as OME-Zarr 0.6
  (Zarr v3, sharded, multiscale pyramid), written with nifti-zarr-py. The
  NIfTI header is embedded, so the NIfTI can be regenerated exactly with
  `zarr2nii`.
- `sub-S01/anat/sub-S01_T2w.json`: acquisition parameters.

The source NIfTI header did not record spatial units (`xyzt_units` = unknown);
the OME-Zarr copy records millimeters, consistent with the 0.05 voxel size.
