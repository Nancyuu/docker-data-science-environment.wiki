
Date: March 2023

![image](https://user-images.githubusercontent.com/98412963/230491010-49615ddb-40e2-4815-aef4-05be79128856.png)
[#image#](https://makeronsite.com/install-jupyter-by-docker.html)


### Background
What better way to cement one's understanding than with a good ol' hands-on experience? Let's face it, who doesn't love a challenge? With the guidance of Professor [Gebre-Medhin](https://www.mtholyoke.edu/directory/faculty-staff/benjamin-gebre-medhin) from the Department of Sociology and Anthropology,as well as the support of [Abby](https://lits.mtholyoke.edu/about-lits/staff/abby-drury) and [Sarah](https://lits.mtholyoke.edu/about-lits/staff/sarah-oelker) from the [Educational Technology department in LITS](https://lits.mtholyoke.edu/about-lits/departments/research-instructional-support/educational-technology), I have honed my skills through countless hours of tinkering with the construction of campus Jupyterhub infrastructure. And now, it's time to put my newfound expertise to the test with an actual small project. Because let's be real, there's nothing like a little trial by fire to really solidify one's knowledge!


### Introduction
This [portfolio project](https://github.com/Nancyuu/docker-data-science-environment/minimal-notebook_Nancy) was crafted with the care and precision, utilizing a robust Dockerized [environment framework](https://github.com/mtholyoke/docker-data-science-environment) specifically designed for data science Jupyter notebooks. This environment has been carefully curated to support only the Python programming language, ensuring minimal clutter and maximum efficiency. While the data science Jupyter notebook Docker container is a veritable smorgasbord of data analysis libraries from the Julia, Python, and R communities, its comprehensive nature may prove too heavy-handed for users who prefer a lean and mean Python-only environment.

### Procedures

##### Step 1: Docker Image Selection

I opted for the jupyter/minimal-notebook image as detailed on the [website](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html). This online resource presents a comprehensive overview of Docker Stacks, making it an excellent source for acquiring foundational knowledge about Docker containers.

##### Step 2 Clone the Forked repository and Docker installation

This project is an extension of Dockerized framework of data-science jupyternotebook on Github, so it is important to clone the forked repository rather than original repository. When you fork a repository, you create a copy of the original repository but the repository remains on your GitHub account. So, cloning forked repository will allow people to make edition on repository without change anything on original repository. In the end, it is also important to install Docker from the [website](https://www.docker.com/) and make sure it is updated version.  

##### Step 3 Create required files 

From [environment/README.md](https://github.com/Nancyuu/docker-data-science-environment/blob/main/environment/README.md) in original repository, there are two important file required for Docker continer structure: Dockerfile and compose.yml. 

1. Dockerfile
> Compared with the Dockerfile in original repository, codes for installing R packages and JupyterLab extensions will be deleted and core stack version will be changed into `minimal-notebook` with the version of 2023-03-09. It is important to know that the minimal-notebook with version of 2023-03-09 is not the newest version of minimal Jupyter notebook. Since the newest version of minimal Jupyter notebook is not fully well-built, the usage of "older" version of minimal Jupyter notebook is a safer choice. 

2. Compose.yml 
> In this file, the `services` will be changed into `minimal-notebook` and make sure the version of Python will be the updated one. Then, we currently map port 8888 in the container to port 10000 on the host machine, but these port numbers can be changed in the future. 

##### Step 4 Open the Docker and run the codes in terminal

When you are running Docker, your computer fan will start to run and make a loud noise. That's because your computer needs to run a lot of things behind and it is a "normal" situation. Normally, it will take around 10 minutes for computer to stop blowing. If your computer fan running and heating constantly for a very long time, it is better to quit Docker and reopen again. Otherwise, it is also good to look for help in [Tech Help Desk](https://lits.mtholyoke.edu/about-lits/service-desks/technology-help-desk). 

After opening the Docker, putting following command lines in the terminal: 

```bash
docker compose -f environment/compose.yml build
docker compose -f environment/compose.yml up -d
```  
YES! YOU DID IT! The container called `minimal-notebook-1` under `environment` will be shown in the Docker and you can access the Jupyterlab through the `Port(s)` number. 

### Potential issues and solution

* Error message: `no such file or directory`
> Before go to Step 4, check if you are in correct directory. If not, you will get this warning message and you should double check the directory. 

* Error message: `failed to solve: rpc error: code = Unknown desc = failed to solve with frontend dockerfile.v0:failed to create LLB definition: dockerfile parse error line 11: unknown instruction: FIX-PERMISSIONS`
> This warning message appear when there is a typographical error(typo) happened in Dockerfile. You should double check if there is extra space or unexpected letters in the Dockerfile.   



To learn more about my other projects, please check up ![my website](https://nancyuu.github.io/)
![image](https://user-images.githubusercontent.com/98412963/231869233-0ffc4ddc-e60d-452f-931a-8ecb615df29c.png)


