#### Lab Facilities
The Wallace 101 generally serves as both lecture and lab space for the course.  The computers come with ArcGIS Pro and Anaconda (including the required analysis_in_gis environment) preinstalled.  During the Fall 2020 semester, due to room occupancy restrictions as a result of the COVID-19 pandemic, students can remote in (instructions provided on Canvas) or they may choose to set up an Anaconda installation.

#### Installing Anaconda at home
* [Download](https://www.anaconda.com/products/individual) and install Anaconda

#### Installing with the YML file [<a href="https://www.youtube.com/watch?v=0-a0qvo2v9U">video</a>]
* First, <a target="_blank" href="https://github.com/thomaspingel/analysis_in_gis/blob/master/analysis_in_gis.yml">download the YML file</a> (View Raw, then Save.  Don't append a ".txt" on the end!  See <a href="https://youtu.be/eEEO51LK0Qk?t=49">this part of the assignment video</a> for an analog if you're not sure.), and remember where you download it.  (I download things like this to c:\temp so they're easy to find.)
* Then, open an <a href="https://docs.anaconda.com/anaconda/user-guide/getting-started/#open-prompt-win" target="_blank">Anaconda Prompt</a> and navigate via the command line to the directory you downloaded the file.
* You can navigate using drive letters to change drives ("c:" to get to the c drive), "dir" to list the files and directories in the current directory, and "cd" to change directory ("cd temp" to go into the temp directory, "cd /" to go to the root directory, "cd .." to go up a directory. There are many videos online to help you with this if this is new to you <a href="https://www.youtube.com/watch?v=5MfA2UT3yhQ">Here is one</a>, or feel free to ask for help.
* Finally, let's install the environment with
~~~
conda env create -f analysis_in_gis.yml
~~~ 

#### Alternative: Installing an environment manually
* Open an Anaconda Prompt
* Create an environment manually by running "conda create --name analysis_in_gis --clone base"
* Activate that environment by running "conda activate analysis_in_gis"
* Install the main packages with "conda install -c conda-forge cartopy geopandas rasterio rasterstats tifffile geotiff"
* Use pip to install pysal with "pip install pysal"

#### Running Notebooks
* Open the Anaconda Prompt linked to the analysis_in_gis environment
* Start jupyter notebook, specifying the root directory you want to work from: "jupyter-notebook --notebook-dir="C:\directory\you\want\to\start\from"
