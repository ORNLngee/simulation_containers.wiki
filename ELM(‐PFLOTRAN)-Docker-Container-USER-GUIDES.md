# ELM(-PFLOTRAN) Docker Container USER GUIDES

Docker containers, quay.io/scipy-notebooks based, for setup/build/run ELM/PFLOTRAN, with point-mode datasets.

_created: 2025-06, ORNL._

## I.  Docker Images

### I-a. _baseOS with third-party libs and tools_
```
docker pull yuanfornl/elmpf_baseos:latest
```

### I-c. _ELM ready images_
```
docker pull yuanfornl/elmpf_docker2025:latest
```

## II.  Docker Desktop App - Pull Images

***It's recommended to use [current Docker Desktop App](https://www.docker.com/products/docker-desktop/), which much convenient for either ARM64 or AMD64 systems.*** 

HERE are how to:

### STEP II-a. Start Docker Desktop App, if not yet.

![docker_app](https://github.com/user-attachments/assets/f74d6ced-1e88-4d0d-b1b7-b2d1bf140c8a)


### STEP II-b. Click left-panel 'Docker Hub', Type image name in search box and then click 'Search' button.

![docker_app01](https://github.com/user-attachments/assets/76112af6-4260-4eef-a3a0-777051947f01)

![docker_app02](https://github.com/user-attachments/assets/62979995-33f0-4353-89c6-b01e2d851a1f)


### STEP II-c. In 'Docker Hub' window, pull upper-right drop-down box of 'Tag', choose one, and then click 'Pull' button.  

![docker_app03](https://github.com/user-attachments/assets/9b7c098c-fcd4-4e29-97b6-4ae327096b9a)

![docker_app04](https://github.com/user-attachments/assets/109d5f2c-2f34-4228-ba1e-afbbac6b59bf)


Then click left panel 'Image', the following window will be showing image downloading progress.
![docker_app05](https://github.com/user-attachments/assets/703186e7-af74-4dd2-ba49-8adbee06514e)



## III. Docker Desktop App - Initiate A Container

### III-a. After image downloaded, 'Image' window in the App will be like the following: (pay attention to the triangle Run button)

![docker_app06](https://github.com/user-attachments/assets/0784cac1-6bd3-4c55-910d-681eee8175df)


<br>
Click 'Run' button, a pop-up window will show like following. DON'T click 'Run' yet, and pay attention to the 'Optional settings' drop-down box.

![docker_app07](https://github.com/user-attachments/assets/ae606f0a-5ced-4ad8-947e-3f680e3d193a)

<br>
Clicking drop-down box, and Configuring docker container optional settings like the following. 

NOTE: (1) Ports for 'host port' appears have to be 8888; 
(2) 'Volumes' settings are better to be used for saving both data and image locally. 'Host Path' may be anything for convenience, but 'Container Path' MUST be '/home/jovyan' (which currently is the default by JupyterNotebook Lab)

![docker_app08](https://github.com/user-attachments/assets/0c167e02-fc57-4a4b-900c-24d898c8ba90)

### III-b. After clicking 'Run' button, a Jupyter notebook lab window will be initiated like the following.

![docker_app09](https://github.com/user-attachments/assets/1e35bac8-3f4e-4ca1-8986-7e6d8fd0faef)



Click the http link, which will pop-up open your internet browser. 
NOTE: a common issue when first time to open browser for this IS that it may be blocked. 

![elm_nblab00](https://github.com/user-attachments/assets/23e5cf7a-2b23-4267-91ea-18b9645fd8d0)


## IV.  Downloading inputs (point mode), and setup/run ELM  inside a running Container

This ELM docker container has a few built-in libs and tools. 
For example, downloading point elm inputs packages,  running ELM via OLMT, or running ELM via bash scripts. 
 
![elm_nblab01a](https://github.com/user-attachments/assets/b4f66252-9507-4182-9043-e0d6b6d082d1)


Other tools, useful to ELM setup and post-processing.

![elm_nblab01b](https://github.com/user-attachments/assets/0309dffc-26bc-4dc8-a143-38a8ca84d7df)


### IV-a. Open 'Terminal' to enter a conda scipy python env enabled linux os. 

![elm_nblab01](https://github.com/user-attachments/assets/c8839c0a-b171-475d-b39f-3eab7fa86635)

### IV-b. run a bash script to download input data pacakge.

![elm_nblab02](https://github.com/user-attachments/assets/edec0779-5998-468e-9d35-d83e901a29a0)

```
bash ./tools/scripts/download_elm_singlesite_forcing_data.sh
```

### IV-c. git clone E3SM repository as needed.

NOTE: in the container, there is an existed E3SM model under ```~/models/E3SM```, which is a version for NGEE Arctic IM works. You can use it (which updated on March 2025). OR you can use your own copy, as shown how to in the following,
 
```
cd models/

mv E3SM E3SM_ornlngee
(or simply delete it)

git clone https://github.com/E3SM-Project/E3SM.git

```

![elm_nblab03](https://github.com/user-attachments/assets/e03ec65a-a6ee-4736-be9f-f1b0cf33e62d)

<br>

AFTER successfully cloned, you have to initiate and update all external submodules. 
```
cd E3SM
git submodule init
git submodule update -f --recursive
```

And very likely, if this is the first time you're doing so, you will have trouble to connect to GitHub.com for most of those external submodules. Usually you have to set up locally GitHub ssh authorization settings with your account (check GitHub.com instructions).

OR, simply do the following commands under E3SM directory:

```
perl -pi -e 's/com:/com\//g' ./.gitmodules
perl -pi -e 's/git@/https:\/\//g' ./.gitmodules
git submodule init
git submodule update -f --recursive

```




### IV-d. Setup/run an ELM case, using OLMT or simply a bash script in ```~/tools/scripts/``

```
cd ~/tools/scripts/
```

![elm_nblab04](https://github.com/user-attachments/assets/9f3db266-c874-4aff-9167-85f71b4bdfea)

You can try one of those scripts, e.g.

![elm_nblab05](https://github.com/user-attachments/assets/07997f30-a581-4282-abb0-8ae60f5e4709)

## V. Post-processing of ELM outputs

(TODO)

