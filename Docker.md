## Goal:
Create own Dockerfile to build new image and perform some matrix-related things in a created Notebook
## Estimate duration
* Time estimated: 2 h
* Taken 2 h
* Date started: 2024-02-13
* Date completed: 2024-02-13

## Things done:
### Create Dockerfile 
* Create Dockerfile based on the course base docker image [bcb420-base-image](https://hub.docker.com/r/risserlin/bcb420-base-image)
* Use `FROM risserlin/bcb420-base-image:winter2024-arm64` command to indicate the base of my image
* Use commands `RUN R -e 'BiocManager::install(<Package name>)'` to install packages from Bioconductor

  ```
  RUN R -e 'BiocManager::install("DESeq2")'
  RUN R -e 'BiocManager::install("enrichplot")'
  ```
* Use commands `RUN R -e 'install.packages(<Package name>)'` to install package from CRAN

  ```
  RUN R -e 'install.packages("pheatmap")'
  ```


### Create Docker image based on the new Dockerfile 
* Get into the directory of Dockerfile `cd <directory>`
* Run command `docker build -t <Image name> .` to build the new image based on the new Dockerfile
* It took 282.2s to build the image

### Create a container based on my image and use Rstudio in the local host
* Run command to crate the container, `0d899a537d752b5769d85746313c89655ac030b6f00e96c6ca5644029b521128` is the ID copied from the Dover App specific for my image
  ```
  docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 0d899a537d752b5769d85746313c89655ac030b6f00e96c6ca5644029b521128
   ```
* Go to `localhost:8787` to sue Rstudio, three required packages `DESeq2, pheatmap, enrichplot` can be loaded properly

## Conclusion and Outlook
* 
* 
* Next step: 





