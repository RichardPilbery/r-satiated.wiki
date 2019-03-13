1. Install [Docker](https://www.docker.com/products/docker-desktop)
2. Run Docker
3. Copy the [Dockerfile](https://raw.githubusercontent.com/RichardPilbery/r-satiated/master/Dockerfile) and place it into an empty folder
3. Open a terminal window (or Powershell in Windoze) and change the directory to match the folder that contains the Dockerfile
4. Enter the following command: `docker build ./`
5. This might take a while, but you should end with a comment like *Successfully built IMAGEID*
6. Run the command: `docker run --rm -p  8787:8787 -e PASSWORD=password IMAGEID` where IMAGEID is the IMAGEID value from step 5
7. Open a browser window and head to: *http://127.0.0.1:8787*. Log in with the username: rstudio and password: password
8. In the browser window, you should see an RStudio environment


