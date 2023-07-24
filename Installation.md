# Installation

**Important:** The following intructuons are for Linux and assume you have Python and pip installed already. For installation on different systems, please see the links provided for the individual dependences.

## A. Manual Installation

### 1. Install getphylo
#### Installation using PyPI
The easiest way to install `getphylo` is using the command: 

`pip install getphylo`

This will fetch and install the latest version from: https://pypi.org/project/getphylo/

#### Installation using Git and Python
You can also install getphylo directly from the GitHub repository. Clone the repository, using: 

`git clone git@github.com:drboothtj/getphylo.git`

Then, navigate into the folder:

`cd getphylo`

Then, install getphylo using:

`python setup.py develop`


### 2. Installation of dependences

**Important:** getphylo requires DIAMOND, MUSCLE and FastTree2 to be installed to work correctly. These must be installed manually. BioPython should be installed automatically. Below are instructions to install each dependency:

#### 2.1 Install DIAMOND

You can install DIAMOND with the following command:

`sudo apt install diamond-aligner`

Further instructions for installing DIAMOND can be found, here: https://github.com/bbuchfink/diamond/wiki/2.-Installation.


#### 2.2. Install MUSCLE

You can install MUSCLE with the following command:

`sudo apt install muscle`

Further instructions for installing MUSCLE can be found, here: http://www.drive5.com/muscle/muscle.html

**IMPORTANT:** getphylo is not currently compatable with MUSCLE 5. We recommend using version 3.8 as this was the version used in development. Although, any version below 5.0 should work without issues.


#### 2.3 Install FastTree2

You can install FastTree2 with the following command:

`sudo apt install fasttree`

Further instructions for installing FastTree2 can be found, here: http://www.microbesonline.org/fasttree/.



## B. Conda Installation

### 1. Create a new conda environment from the getphylo.yml file
First get the environment (.yaml) file for getphylo with:

`wget https://raw.githubusercontent.com/drboothtj/getphylo/main/environment/getphylo_environment.yaml`

Then create a new conda environment from the file:

`conda env create -f getphylo_environment.yaml`

This will create a new conda environment and download getphylo's dependencies.

### 2. Install getphylo
To install getphylo, make sure you have activated the new environment:

`conda activate getphylo`

Then install getphylo, e.g.:

`pip install getphylo`

Finally, check getphylo is correctly installed:

`getphylo -h`

For more information on installing getphylo, see part A.1.