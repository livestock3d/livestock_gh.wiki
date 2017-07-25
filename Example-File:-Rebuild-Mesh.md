## Getting Started
If haven't already installed Livestock go to the installation [page](https://github.com/ocni-dtu/livestock_gh/wiki/Installation)\
Download the example file [here](https://github.com/ocni-dtu/livestock_gh/raw/master/grasshopper/examples/FixMesh%20Example.gh)

## Rebuild Mesh
### Set up SSH connection and Bash/Linux
![](https://github.com/ocni-dtu/livestock_gh/blob/master/wiki/RebuildMesh1.png)
Start by setting up the SSH connection to Bash/Linux. If you are using Bash with Livestock the already put in ip-adresse and port are correct otherwise you need to correct it.\
Put in your Bash user name and password.\
Open Bash and open SSH connection by typing:\
`sudo service ssh --full-restart`\
You will most likely be asked for your password. Type it in and press enter.\
The SSH connection are now ready.\
**DO NOT CLOSE THE BASH WINDOW!**
### Run The ReMesh Component
![](https://github.com/ocni-dtu/livestock_gh/blob/master/wiki/RebuildMesh2.png)
Choose the desired detail level:\
0: low, 1: medium, 2: high\
Run the component. A python console will open and run the script. Wait for it to terminate and inspect the result.
### Mesh before refinement
![Before](https://github.com/ocni-dtu/livestock_gh/blob/master/wiki/RebuildMesh3.png)
### Mesh after refinement with low detail level
![Low](https://github.com/ocni-dtu/livestock_gh/blob/master/wiki/RebuildMesh4.png)
### Mesh after refinement with medium detail level
![Medium](https://github.com/ocni-dtu/livestock_gh/blob/master/wiki/RebuildMesh5.png)
### Main page
Click to go back to main page [here](https://github.com/ocni-dtu/livestock_gh/wiki)