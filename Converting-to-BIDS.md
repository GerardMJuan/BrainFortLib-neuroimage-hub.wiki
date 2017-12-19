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
To change from the ADNI directory format to BIDS format, we will use the clinica software. Clinica is a toolbox integrating a lot of useful tools that we can use. It is a bit laborious to install. The installation procedure is explained on the Using HPC and installation of sotware page. Alternatively, you can use the already installed package in my HPC directory.

The function we want to use is the `adni_to_bids` (full specification here), which has the following format:

`
clinica convert adni-to-bids dataset_directory clinical_data_directory bids_directory
`

Remember that the different paths of the clinical and dataset directory can be found on the Locating the data page.

## Checking integrity
After the new BIDS directory has been created, we have to check it for it integrity. We can use scripts available in the BIDS webpage, such as : 

## Make manual modifications
