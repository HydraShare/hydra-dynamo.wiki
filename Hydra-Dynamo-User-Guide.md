# Hydra-Dynamo User Guide
Hydra is a web platform that allows users to share example files from Dynamo directly to the web using GitHub.  You can efficiently export your scripts to the Hydra repository using the Dynamo node for sharing and community interaction!  There are a number of built in features to help organize, categorize, and preview your files online without having to download to make sure you are getting exactly what you expect.

Installation video coming soon...

## Getting Started
### Step 1 – Create an Account
* Visit https://github.com/join
* Fill out the require information to setup a personal account
* Choose your plan (free)

### Step 2 – Download Desktop Client
GitHub Desktop provides a fast, easy way to contribute to projects from OS X and Windows
* Visit https://desktop.github.com/
* After installing, go ahead and launch the client
* You will prompted to designate a repository location
(by default this points to C:\Users\user\Documents\GitHub)

### Step 3 – Fork!
A fork is a copy of a repository and can be accomplish in two simple steps
* Navigate to the repo at https://github.com/HydraShare/hydra
* In the top-right corner of the page, click Fork
(Make sure to select @yourusername)

### Step 4 – Hydra Node
* Download the Dynamo node by searching for Hydra in the Dynamo Package Manager
* The package manager can be found by navigating to top toolbar->Packages->Search for a Package->"Hydra"
* Select the left most arrow to download the latest build
* Hydra should now appear in the main library on the left
(Hydra can also be built/installed from the GitHub repo)

### Step 5 - Upload
* Add a code block node, a directory path node, and a Hydra node to the canvas
* The code block will contain a series of strings for the file name, file description, version, change log, and tags
* The directory path should be linked to the location of your hydra fork folder you specified above
* Your canvas should now look something like the sample below (ignoring the green comments in the code block) 
![Hydra Component Image](https://github.com/HydraShare/hydra-dynamo/blob/master/resources/Hydra_Node_Sample.jpg?raw=true)
* Click the Hydra logo located on the node to produce the necessary files locally in your Hydra fork
* Return to the GitHub Desktop Client to commit and push your new files to your fork (TODO add visual)
* [View the results!](http://hydrashare.github.io/hydra/)

### Notes for Use:
If you rename a Hydra, you'll create a new entry. If you want to cull out the older versions (under the earlier names) navigate to your local Hydra folder in the default GitHub location or otherwise), delete the older files there, and then commit and push your changes.  If you happen to name a Hydra instance with the same name as an existing file you will be warned in Dynamo with a pop-up asking if you would like to overwrite the existing files or quit the operation.
