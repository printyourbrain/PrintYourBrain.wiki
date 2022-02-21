# Running PYB pipeline on bash/zsh

## Pre-requisites
You need to have these installed on your computer:
* [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
* [ANTs](https://github.com/ANTsX/ANTs)
* [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation#Installing_FSL)


## Running pipeline
1. Set freesurfer environment variable [[Mac](https://surfer.nmr.mgh.harvard.edu/fswiki/SetupConfiguration_Mac) / [Linux](https://surfer.nmr.mgh.harvard.edu/fswiki/SetupConfiguration_Linux)]

2. Download a brain template for brain extraction on ANTs (available [here](https://figshare.com/articles/dataset/ANTs_ANTsR_Brain_Templates/915436)).

    You can experiment with different templates and see which works best for your data.


3. Download `pyb.sh` and `config.sh` from [here](https://github.com/printyourbrain/PrintYourBrain/tree/main/scripts).

4. Set up variables in `config.sh`.

5. Open terminal and go to the directory containing the scripts. Run pyb.sh
```
./pyb.sh
```

If you encounter a permission error (typical with zsh) `zsh: permission denied: ./pyb.sh`, run this instead:
```
bash ./pyb.sh
```


## Recommended folder structure
```
.
├── pyb.sh
├── config.sh
├── data
│   └── <subject_name>
│       └── <T1_name>.nii
└── templates
    └── <template_name>
        ├── <brainCerebellumProbabilityMask.nii>
        └── <brainTemplate.nii>
```