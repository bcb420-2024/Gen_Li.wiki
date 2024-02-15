## Goals:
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
* Run command to crate the container, `0d899a537d752b5769d85746313c89655ac030b6f00e96c6ca5644029b521128` is the ID copied from the Docker App specific for my image
  ```
  docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 0d899a537d752b5769d85746313c89655ac030b6f00e96c6ca5644029b521128
   ```
* Go to `localhost:8787` to use Rstudio, three required packages `DESeq2, pheatmap, enrichplot` can be loaded properly

### Create Matrix and manipulate it as required
-create a 5 by 10 matrix of random integers\
-define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5\
-define row names as gene1, gene2, gene3 ...\
-Compute the fold change for each gene.

```
set.seed(42)
random_matrix <- matrix(sample.int(1000, size=50), nrow=5, ncol=10)
colnames(random_matrix) <- c("cond1", "cond2", "cond3", "cond4", "cond5", "ctrl1", "ctrl2", "ctrl3", "ctrl4", "ctrl5")
rownames(random_matrix) <- c("gene1", "gene2", "gene3", "gene4", "gene5")

condition_expression <- c(mean(random_matrix[, 1:5][1,]), mean(random_matrix[, 1:5][2,]), mean(random_matrix[, 1:5][3,]), mean(random_matrix[, 1:5][4,]), mean(random_matrix[, 1:5][5,]))

control_expression <- c(mean(random_matrix[, 6:10][1,]), mean(random_matrix[, 6:10][2,]), mean(random_matrix[, 6:10][3,]), mean(random_matrix[, 6:10][4,]), mean(random_matrix[, 6:10][5,]))

random_matrix <- cbind(random_matrix, condition_expression, control_expression)

fold_change <- random_matrix[, 11] / random_matrix[, 12]

random_matrix <- cbind(random_matrix, fold_change)
``` 
After writing the code, I commit and push Dockerfile and RNotebook to my repo

## Conclusion and Outlook
* I calculated the fold change according to the definition found from Wiki, but I noticed that DESeq2 provides complete pipeline for differential expression analysis. Is there any difference between my method and DESeq2 for the calculation of fold change?






