<p align="center">

<img width = "500" src="https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/4d701aaa2595a6033ac09cc8329f22469a675c54/images/photo_2022-05-31_14-49-38.jpg" alt="git logo">

</p>

# 2.0 Tools for Following this tutorial

⚫ A Computer

⚫ Reliable Internet Connection

⚫ Intel® oneAPI Base Toolkit on Intel® DevCloud


To access the Intel® oneAPI Base Toolkit on Intel® DevCloud, sign up for a free Intel DevCloud Account [here](https://www.intel.com/content/www/us/en/forms/idz/devcloud-registration.html?tgt=https://www.intel.com/content/www/us/en/secure/forms/devcloud-enrollment/account-provisioning.html) (Free access for 120 days with the possibility of an extension).

The DevCloud is a free remote development environment for learning about and programming oneAPI cross-architecture applications; it is equipped with the latest Intel CPUs, GPUs, FPGAs, and Intel oneAPI tools.

Please note that: You can also set up the Intel® oneAPI Base Toolkit on your computer by downloading the installer from [here](https://www.intel.com/content/www/us/en/developer/tools/oneapi/toolkits.html#base-kit)


# 3.0. Following the tutorial

Having signed up for a free devcloud account: please do the following: 

(*To know how to configure the DevCloud to use HTTPS and SSH for git clone, please check this article: [Cloning a git repository hosted on github.com or gitlab.com in Intel® DevCloud](https://devmesh.intel.com/post/1025129/cloning-a-git-repository-hosted-on-github-com-or-gitlab-com-in-intel-devcloud))*.

## 3.1. With git clone - DevCloud 

         >> On your local terminal (linux, cygwin, mingw64, e.t.c), communicate with your remote devcloud account (terminal - programming and runtime environment) :

         local-terminal $ ssh devcloud
         
         >> git colne repository

         login-node     $ git clone https://github.com/olutosinbanjo/Hello_World_dpcpp.git 
          
          ***OR***
          
         login-node     $ git clone git@github.com:olutosinbanjo/Hello_World_dpcpp.git
         
         >> change directory to repository folder
          
         login-node     $ cd Hello_World_dpcpp-main
          
         >> Request for a gpu computational node to access the Intel® Xeon® E-2176G CPU and its integrated graphics - Intel® UHD Graphics P630 [0x3e96]embedded P360 GPU
         
         login-node     $ qsub -I -l nodes=1:gpu:ppn=2 -d .
         
         >> Clean directory
         
         compute-node   $ ./clean.sh
         
         >> build source files
          
         compute-node   $ ./build.sh
         
         >> execute object files
          
         compute-node   $ cd bin
          
         compute-node   $ ./executable
         
         >> clean directory
          
         compute-node   $ cd ..
         
         compute-node   $ ./clean.sh
         
         
Read about the Intel® Xeon® E-2176G CPU [here](https://www.intel.com/content/www/us/en/products/sku/134860/intel-xeon-e2176g-processor-12m-cache-up-to-4-70-ghz/specifications.html).
          
## 3.2. Without git clone - DevCloud

          >> download zip folder from github.com
          
          local-terminal  $ download zip folder of this repository to your local computer (Hello_World_dpcpp-main.zip)
          
          >> open terminal (for Windows / Linux)
          
          >> change directory to where you have downloaded the zipped folder for the repository. Using WSL for example
          
          local-terminal  $ cd /mnt/c/users/username/downloads/ 
          
          >> send local file (downloaded zip file) to remote devcloud account
          
          local-terminal  $ scp Hello_World_dpcpp-main.zip devcloud:~/
          
          >> login to devcloud account 
          
          local-terminal  $ ssh devcloud
          
          >> unzip zipped file 
          
          login-node      $ unzip Hello_World_dpcpp-main.zip
          
          >> change directory to extracted folder of zipped file
          
          login-node      $ cd Hello_World_dpcpp-main
          
          >> Request for a gpu computational node
          
          login-node     $ qsub -I -l nodes=1:gpu:ppn=2 -d .
          
          >> Clean directory
         
          compute-node   $ ./clean-main.sh
         
          >> build source files
          
          compute-node   $ ./build-main.sh
         
          >> execute object files
          
          compute-node   $ cd bin
          
          compute-node   $ ./executable
         
          >> clean directory
          
          compute-node   $ cd ..
         
          compute-node   $ ./clean-main.sh