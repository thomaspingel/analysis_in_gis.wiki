#### Lab Facilities
The Wallace 101 room will serve as both lecture and lab space for the course.  The computers come with ArcGIS Pro and Anaconda (including the required analysis_in_gis environment) preinstalled.  Students should have a thumbdrive or some other way to keep track of data and notebooks throughout the semester.

#### Installing Anaconda at home
There are two primary ways to install Anaconda and the required environment.  The first uses a preconfigured yml document that guides the installation.  The second creates the environment and installs the packages through commands.

#### Installing with the YML file [<a href="https://www.youtube.com/watch?v=0-a0qvo2v9U">video</a>]
* First, <a target="_blank" href="https://github.com/thomaspingel/analysis_in_gis/blob/master/analysis_in_gis.yml">download the YML file</a> (View Raw, then Save.  Don't append a ".txt" on the end!), and remember where you download it.  (I download things like this to c:\temp so they're easy to find.)
* Then, open an <a href="https://docs.anaconda.com/anaconda/user-guide/getting-started/#open-prompt-win" target="_blank">Anaconda Prompt</a> and navigate via the command line to the directory you downloaded the file.
* You can navigate using drive letters to change drives ("c:" to get to the c drive), "dir" to list the files and directories in the current directory, and "cd" to change directory ("cd temp" to go into the temp directory, "cd /" to go to the root directory, "cd .." to go up a directory. There are many videos online to help you with this if this is new to you <a href="https://www.youtube.com/watch?v=5MfA2UT3yhQ">Here is one</a>, or feel free to ask for help.
* Finally, let's install the environment with
~~~
conda env create -f analysis_in_gis.yml
~~~ 

#### Installing an environment manually
* Start by opening a 