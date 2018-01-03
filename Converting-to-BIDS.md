Brain Imaging Data Sctucture (BIDS) is a way to organize and describe neuroimaging data with a concise structure that allows for better understanding and easier sharing with other researchers. The BIDS format is described in its [website](http://bids.neuroimaging.io/) and the [Nature scientific data paper](https://www.nature.com/articles/sdata201644) associated with it. The website also contains useful examples that you can download, tools to check if a directory follows the correct format, and other resources.

The main structure of the format is shown in the following image:

![BIDS format](https://images.nature.com/w926/nature-assets/sdata/2016/sdata201644/images_hires/sdata201644-f1.jpg)

## Current task
What we want to do is to pass all the data we have to the BIDS format. This means:
* Using tools to automatically create the BIDS format.
* Checking the integrity of the created new directory with available tools.
* Manually make all the modifications that are needed for the format to be correct. Check integrity again.
* (Extra) Modify existing scripts so that they are adecuated to the BIDS format.

Each of these subtasks link to an existing issue, to keep track of how every issue is going.

## ADNI to BIDS
To change from the ADNI directory format to BIDS format, we will use the clinica software. Clinica is a toolbox integrating a lot of useful tools that we can use. It is a bit laborious to install. The installation procedure is explained on the Using HPC and installation of sotware page.

The function to use is the `adni_to_bids` (full specification here), which has the following format:

`
clinica convert adni-to-bids dataset_directory clinical_data_directory bids_directory
`

Remember that the different paths of the clinical and dataset directory can be found on the Locating the data page.
NOTE: this software currently has some errors and i do not advise to use it. I have used a heavely modified version that seems to do the job, but it may have mistakes.

## Checking integrity
After the new BIDS directory has been created, we have to check it for it integrity. We can use scripts available in the BIDS webpage for this. Simply run the scripts on the BIDS directory, and check for any errors you may find.

## Make manual modifications
Once we have checked the integrity of the converted files, we will have to check manually that they have converted correctly. This can be done by checking the file `t1_paths.tsv`, located in <BIDS dir>/conversion_info/. This file gives us information about all the converted images and their original location. This can help us into determining which samples have been correctly converted and which ones have not. Some approaches to do this:
 * Compare this file to `ADNIMERGE.csv`, and check if there are any subjects that have not been included. Try to understand why.
 * Check if any of the subjects that appear in t1_paths.tsv has their corresponding correct directory in <BIDS dir>. If it is not the case, add it manually. This can also be done via a script.
 * For any missing data or weird things into the directory, try to understand why those could have happened.
After adding several files manually to the BIDS directory (following the BIDS specifications), I recommend to use again the integrity checking scripts to make sure that we are following the format correctly.