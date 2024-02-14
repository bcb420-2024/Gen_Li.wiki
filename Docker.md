## Objective:
Create own Dockerfile to build new image and perform some matrix-related things in a created Notebook
## Estimate duration
* Time estimated: 2 h
* Taken 2 h
* Date started: 2024-02-13
* Date completed: 2024-02-13

## Things done:
### Create Docker file based on the course base docker image [bcb420-base-image](https://q.utoronto.ca/(https//hub.docker.com/repository/docker/risserlin/bcb420-base-image)
* Use `FROM risserlin/bcb420-base-image:winter2024-arm64` command to indicate the base of my own image to be created
* Use commands `RUN R -e 'BiocManager::install(<Package name>)'` to install packages from Bioconductor

  ```
  RUN R -e 'BiocManager::install("DESeq2")'\n
  RUN R -e 'BiocManager::install("enrichplot")'
  ```


### Docker installation 
* Downloaded Docker for Mac with Apple chip from [here](https://www.docker.com/products/docker-desktop/) and install it
* Register using the GitHub account
* Pulled the image created by using the command found [here](https://hub.docker.com/r/risserlin/bcb420-base-image)
```
docker pull risserlin/bcb420-base-image
```
* Run the following command to create a container (`--rm` indicates the deletion of container after exiting):
```
docker run -e PASSWORD=changeit --rm -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
```

* Found that command that creates the container could pull the image automatically.
* To make sure that the container could be kept, remove `--rm`:
```
docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
```
* Open a web browser to localhost:8787 and log in with username: rstudio and password: changeit to rstudio on the webpage
* Create some files on the desktop to check if it works. (it works)

## Conclusion and Outlook
* Account are set up successfully 
* Installed and Ran the docker and image provided successfully
* Next step: read General course prep and R Refresher and prepare for the upcoming quiz




Add FROM and RUN command
`cd <directory the Dockerfile is in>` 
Use 
`docker build -t reagan_docker_image_bcb420_docker_assignment .` 
to build the new image based on the Dockerfiles.