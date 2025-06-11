# ATS(-ELM) Docker Container USER GUIDES

Docker containers, quay.io/scipy-notebooks based, for building Amanzi-TPLS and ATS and optionally ELM/PFLOTRAN.

_created: 2025-06, ORNL._

## I.  Docker Images

### I-a. _baseOS with Watershed Workflow and Tools_
```
docker pull yuanfornl/elmats_baseos:ww-master
```

### I-b. _TPLS ready images_
```
docker pull yuanfornl/elmats_baseos:latest
```

### I-c. _ATS ready images_
```
```

## II.  Docker Desktop App - Pull Images

***It's recommended to use [current Docker Desktop App](https://www.docker.com/products/docker-desktop/), which much convenient for either ARM64 or AMD64 systems.*** 

HERE are how to:

### STEP II-a. Start Docker Desktop App, if not yet.

![docker_app](https://github.com/user-attachments/assets/f74d6ced-1e88-4d0d-b1b7-b2d1bf140c8a)


### STEP II-b. Click left-panel 'Docker Hub', Type image name in search box and then click 'Search' button.

![docker_app02](https://github.com/user-attachments/assets/e91003ea-b670-4e24-8ed4-715f2021cf32)

![docker_app03](https://github.com/user-attachments/assets/b85ea078-53fa-4b3c-ae6d-0b320bfc75e6)

### STEP II-c. In 'Docker Hub' window, pull upper-right drop-down box of 'Tag', choose one, and then click 'Pull' button.  

![docker_app04](https://github.com/user-attachments/assets/b0c3287e-c1ec-40f5-91ce-17c1531223c1)

Then click left panel 'Image', the following window will be showing image downloading progress.
![docker_app05](https://github.com/user-attachments/assets/703186e7-af74-4dd2-ba49-8adbee06514e)



## III. Docker Desktop App - Initiate A Container

### III-a. After image downloaded, 'Image' window in the App will be like the following: (pay attention to the triangle Run button)

![docker_app06](https://github.com/user-attachments/assets/c4ce2243-dfde-4163-896e-6939cae1869f)

<br>
Click 'Run' button, a pop-up window will show like following. DON'T click 'Run' yet, and pay attention to the 'Optional settings' drop-down box.

![docker_app07](https://github.com/user-attachments/assets/ef0bc901-3b06-4193-859f-26754e7dd927)

<br>
Clicking drop-down box, and Configuring docker container optional settings like the following. 

NOTE: (1) Ports for 'host port' appears have to be 8888; 
(2) 'Volumes' settings are better to be used for saving both data and image locally. 'Host Path' may be anything for convenience, but 'Container Path' MUST be '/home/jovyan' (which currently is the default by JupyterNotebook Lab)

![docker_app08](https://github.com/user-attachments/assets/9963ca0b-ffbd-4654-93fc-a769f0d829bb)


### III-b. After clicking 'Run' button, a Jupyter notebook lab window will be initiated like the following.


![docker_app09](https://github.com/user-attachments/assets/4b50ac9d-fe6d-4340-8b09-1654adca1e41)


Click the http link, which will pop-up open your internet browser. 
NOTE: a common issue when first time to open browser for this IS that it may be blocked. 

![ats_container](https://github.com/user-attachments/assets/6c6c78e7-eafa-4224-b714-6817c4f4e8f1)



## IV.  Build Amanzi-ATS inside a running Container

This ATS docker container has a few built-in libs and tools. 
For example, TWO (2) customerized bash scripts are provided to build Amanzi-TPLs and ATS, and ATS building using existing TPLs, such as:
 
![ats_container02](https://github.com/user-attachments/assets/dad2279a-c345-48ba-8142-9e1892dac87e)

### IV-a. Open 'Terminal' to enter Watershed-Workflow (master branch currently) (mamba-)managed conda env. 

![ats_container03](https://github.com/user-attachments/assets/45b0e7e7-61ab-4df7-8295-7bf4e7227cfc)


### IV-b. 'git' clone Amanzi-ats, and build full package of TPLs and ATS.

HERE, we enter directory ```/home/jovyanwork/``` and do ATS works as usual.

```
cd work
git clone --depth 1 --recursive https://github.com/amanzi/amanzi.git
```

![ats_container04](https://github.com/user-attachments/assets/e1dd1d3e-c3dd-44ba-a7b8-8d591dabdf01)


THEN, call the `~/tools/build_Amanzi_tpls.sh` script to build ATS full packages. 
NOTE: there are 4 inputs for this script: *ATS_BASE* (full-path directory), *TPLS version*, *AMANZI_TPL_DIR* (full path install directory of TPLS), and *ATS_DIR* (i.e. *AMANZI_DIR*, full path installation directory of Amanzi-ats). These names are totally user-preferred, i.e. what to install is upon just cloned codes.
 
```
cd amanzi/
bash ~/tools/build_Amanzi_tpls.sh ~/ATS_ROOT 0.98.10 ~/ATS_ROOT/install/tpls/v0.98.10 ~/ATS_ROOT/install/ats-master-tpls0.98.10

```

![ats_container05](https://github.com/user-attachments/assets/90e0e637-96d9-4fa7-8e44-add7b1e9a074)

<br>

### IV-c. using TPLs built above, build ATS.



## V.   Watershed Workflow inside a Container

  