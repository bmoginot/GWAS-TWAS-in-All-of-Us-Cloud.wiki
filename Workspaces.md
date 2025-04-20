## Creating A Workspace
Go to the [Workbench](https://workbench.researchallofus.org/) and sign in  
Click the `+` button next to `Workspaces`  
Enter a name, and then click the field below `Data access tier` and select `Controlled Tier`
Fill out the rest of the fields, explaining the specifics of your research project  
Click `Create Workspace`

## Cloning this Repository
Once in your workspace, open the `Cloud Analysis Terminal` from the right panel  
Clone the repo  
```
git clone https://github.com/bmoginot/GWAS-TWAS-in-All-of-Us-Cloud.git
```

## Running scripts
### From the Command Line
If using the wrapper, e.g., run
```
./00wrapper.sh
```
from the Cloud Analysis Terminal
### From Jupyter Notebooks
If running S-PrediXcan by itself, e.g., click on `jupyter` at the top of the terminal  
From there, click on the `GWAS-TWAS-in-All-of-Us-Cloud` directory  
Then, click on the Jupyter Notebook you want to open, e.g., `predixcan-wrapper.ipynb`  
Wait for the kernel to start and then the notebook is ready to run