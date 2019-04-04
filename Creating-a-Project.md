Creating a new project should be a one time process. Before we create CNN or try Object Detection, it's important to properly setup your project (dataset).

In the configutation process, we already define where everything will be. However, the **create_project()** command will first take the /dataset/ folder and create the entire folders and classes (subfolders) with an 80:20 distribution of your data).

The only thing needs to be done is creating your own project folder, and upload the entire /dataset/ folder (as described in the main github page of BlastML.

Once you are ready, use this command (make sure you already have a BlastML() instance ready; the below code's instance name is: net).

**Run:**

```net.create_project()```

once this is done, you can comment this line or remove this line since all of the folders are now ready to use with BlastML.

If you want to create another project, the run this command again.