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

***It's recommended to use [current Docker Desktop App](), which much convenient for either ARM64 or AMD64 systems.*** 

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



## III. Docker Desktop App - Initial A Container


## IV.  Build Amanzi-ATS inside a Container


## V.   Watershed Workflow inside a Container

  