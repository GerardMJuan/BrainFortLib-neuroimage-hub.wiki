Brain Imaging Data Sctucture (BIDS) is a way to organize and describe neuroimaging data with a concise structure that allows for better understanding and easier sharing with other researchers. The BIDS format is described in its [website](http://bids.neuroimaging.io/) and the [Nature scientific data paper](https://www.nature.com/articles/sdata201644) associated with it. The website also contains useful examples that you can download, tools to check if a directory follows the correct format, and other resources.

The main structure of the format is shown in the following image:

![BIDS format](https://images.nature.com/w926/nature-assets/sdata/2016/sdata201644/images_hires/sdata201644-f1.jpg)

A document detailing ongoing current discussion on BIDS can be found in:

[BIDS draft document](https://docs.google.com/document/d/1HFUkAEE-pB-angVcYe6pf_-fVf4sCpOHKesUvfb8Grc/edit#)

BIDS is a format for raw images, not processed. For processing, we will use BIDS derivatives, explained here:

[BIDS derivatives draft document](https://docs.google.com/document/d/1Wwc4A6Mow4ZPPszDIWfCUCRNstn7d_zzaWPcfcHmgI4/edit#)

For an easy interface and loading images in Python, we can use [PyBids](https://incf.github.io/pybids/index.html).


