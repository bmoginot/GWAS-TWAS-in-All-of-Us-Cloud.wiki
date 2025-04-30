***
# Accessing the website
To access All of Us, you must go to https://workbench.researchallofus.org/. Your home page should look like this: 
We highly recommend you use Google Chrome since it is in a Google Cloud Storage. 
<img width="1106" alt="image" src="https://github.com/user-attachments/assets/d076e00d-385e-4333-996b-aebd8fd8c7f7" />
***
# Navigating to Workspaces 
To access your workspaces to begin looking at data and coding, click on the three lines 
<img width="33" alt="image" src="https://github.com/user-attachments/assets/dd669199-18e5-4154-9f39-d8ff0522c7a3" />
and navigate to the workspaces tab 
![image](https://github.com/user-attachments/assets/bb596c0e-53af-4167-aa2f-9d8f8014334a)

***
# Creating a workspace 
To create a new workspace, click on the "create a workspace square" 
<img width="180" alt="image" src="https://github.com/user-attachments/assets/dd84ba80-d109-4311-835a-247940c88023" />
it will bring you to a page that looks like this: 
![image](https://github.com/user-attachments/assets/087d2596-5dba-488a-8e8b-f43e8b43002f)
1. Name your workspace as you see fit. 
2. When it comes to "data access tier" there will be 2 options: Registered tier and Controlled tier. These are regarding the training courses you took to register for all of us. The main difference between the two is that the registered tier gives you access to less sensitive data like surveys or health records. The controlled tier gives you access to genomic data. TO DO THE ANALYSIS WE WANT TO DO WITH OUR PIPELINE, YOU WILL NEED A **CONTROLLED TIER** WORKSPACE.
3. Dataset version: use the most recent one unless you were told to use another. 
4. For billing, All of Us gives all users a free $300 in credit to begin. Depending on the workspaces, scripts, or buckets you create, the money will be drained eventually, but $300 is more than enough for what we want to do. 
5. From here, there will be 7 questions for you to answer about the purpose of your project, the subjects, the goal, and other details. These are necessary to fill out due to the sensitivity of the data. Once those are filled out, your workspace will be ready to use!

***
# Navigating your workspace 
Once you are in your workspace you will see a page that looks like below:
![image](https://github.com/user-attachments/assets/ed01e43b-f717-464a-9698-d47e09cb3f18)

If you are interested in a certain group of participants or criteria you could make your own cohort. then, for data about that cohort for analysis then you would create a dataset. The cohort data and dataset data together will inform your dataset. You can also do this all in a jupyter notebook as well, which is what we did.

We created an environment "bucket" to keep our datasets. See ```01pull_data.py``` if interested in how we did that. 

To make scripts, click on the "analysis" tab. (arrow pointing to it in image above)
***
# Creating Scripts 
Once you click the "analysis" tab, you will now be able to create scripts in your workspace. Below is how your workspace may look: 
![image](https://github.com/user-attachments/assets/998f9caf-1875-49d1-ae1a-ef1c92bac942)
On the right, are the different resources you can use and environments you can make. Cromwell, R, SAS, Jupyter Notebook, and a personal terminal (not shared with people in your workspace) are included. All scripts/files you create will be shared with others in the workspace and they will be able to edit and run them as well (if you give them the rights). To create a script, click on "choose an app". The following will pop up:<img width="239" alt="image" src="https://github.com/user-attachments/assets/3ec2332b-b2d2-4933-9fdb-38e65af626b7" />

We like to use Jupyter Notebook and choose the language of the Notebook. Jupyter allows for R and Python, these are the only languages we need for this pipeline.<img width="240" alt="image" src="https://github.com/user-attachments/assets/b91b9bad-194f-4222-a2d0-74d88fbe5d7c" />


** now you are ready to write code to start analyzing your data! **

