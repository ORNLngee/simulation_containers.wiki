
# Quick Guides

NOTE: it's more convenient for users to run model containers in [current Docker Desktop App](https://www.docker.com/products/docker-desktop/), although it's still great in command line mode.


## I. Pull Images

### I-a. _For model applications_

The following ELM-PFLOTRAN docker is pulling from repositories of NGEE-Arctic. [NGEE-Arctic GitHub
](https://github.com/NGEE-Arctic)

```
docker pull yuanfornl/elmpf_docker2026:latest
```

### I-b. _For model developers_

(i.e. You know how to work inside an (ubuntu) Linux OS, and know how to work with ELM, PFLOTRAN, and/or ATS)

#### I-b-1. ```ELM-alquimia-PFLOTRAN (bgc) base OS: scipy-notebook, gcc+openmpi, all support libs```

```
docker pull yuanfornl/elmpf_baseos:latest
```

#### I-b-2. ```Amanzi-ATS baseOS: scipy-notebook, gcc+openmpi, Watershed Workflow python packages, all support libs```

```
docker pull yuanfornl/elmats_baseos:ww-master
```


## II. Jupyter Notebook Based Containers in Docker Desktop App

[USER GUIDES for ATS(-ELM)](https://github.com/ORNLngee/simulation_containers/wiki/ATS(%E2%80%90ELM-PFLOTRAN)-Docker-Container-GUIDES)


[USER GUIDES for ELM(-alquimia-PFLOTRAN)](https://github.com/ORNLngee/simulation_containers/wiki/ELM(%E2%80%90PFLOTRAN)-Docker-Container-USER-GUIDES#elm-pflotran-docker-container-user-guides)


## III. Save Data and/or Local Image(s)
