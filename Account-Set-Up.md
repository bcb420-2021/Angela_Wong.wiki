## R Basics

- Detailed notes and information can be found [here](https://bcb420-2021.github.io/R_basics/)
- I have used R and am familiar with the coding style from BCB410
- General overview of notes and R basics reminders will be documented in the [R Basics Refreshers wiki page](https://github.com/bcb420-2021/Angela_Wong/wiki/R-Basics-Refresher)

## Installing Docker

- The steps to install and set up Docker and the background information are found in the [course notes](https://bcb420-2021.github.io/R_basics/r-install.html#docker)
- All submitted notebooks must compile and run using `bcb420-base-image:winter2021` docker image
- Notebooks must be able to run with no errors and render html notebook in order to receive marks
- [Docker](https://docs.docker.com/get-started/overview/) is very beneficial to Bioinformatics (i.e. no need to install or upgrade programming language to run a package)
- Container: self-contained running system; runnable instance of an image
- Image: blueprint of a container; read-only
- [Docker Volumes](https://docs.docker.com/storage/volumes/): ensure data remains even if container is turned off; maps to host system in a specific Docker area
- To create a docker container in Terminal:

```{r eval=False}
docker run -e PASSWORD=changeit --rm \
  -v /Users/risserlin/bcb420_code:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
```

- With the above code, any saved notebooks can be found in /Users/risserlin/bcb420_code on local computer
- Link to install Docker Desktop is [here](https://www.docker.com/products/docker-desktop)
- To use after installation: open Terminal and use

```{r eval=False}
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
```

- `-v "$(pwd)":/home/rstudio/projects` maps to current directory that was used to run code

## Creating First Notebook Using Docker

- Go to [localhost:8787](http://localhost:8787/) in web browser (username: rstudio; password: changeit)
- Make sure Docker is running (can check in Docker Desktop icon on top of screen)
- Will run a separate Rstudio from the locally installed version
- Make sure all files are saved to projects directory
- Create a new notebook through File --> New File --> R Notebook
- After saving, the file can be found in the director that was used to launch the Docker container on local computer