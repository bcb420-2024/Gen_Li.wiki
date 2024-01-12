## Objective:
Setting up all the accounts needed for the BCB420 course
## Estimate duration
* Time estimated: 2 h
* Taken 2 h
* Date started: 2024-01-12
* Date completed: 2024-01-12

## Things done:
### Setting up GitHub repo
* Submitted an issue in the [ Student Wiki repo - issues](https://github.com/bcb420-2024/Student-wiki/issues) with my github account name and real name to be added into the BCB420 organization.
* Modified the README file in the home page of my repo to add the link to my WiKi and started the first WiKi page (this page) as the journal for the account setup.
* Added links to my wiki and repo to the main [Student Wiki page](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki).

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

### Conclusion and Outlook
* Account are set up successfully 
* Installed and Ran the docker and image provided successfully
* Next step: read General course prep and R Refresher and prepare for the upcoming quiz


{{CC-BY}}