# Docker Daemon 
* Runs on host machine
* Creat and manage Docker obejcts: Images, Contaienrs, Networks, Volumes, Data, etc.
* Data does not directly interact with the Daemon, but instead through the Docker client

# Docker Client
* Primary user interface to Docker
* Accepts commands from the user and communicates back and forth with a Docker daemon

# Docker Images
* Images are used to create Docker containers
* Docker provides a simply way to build new images or update existing images. 
* Docker images are the build component of Docker

# Docker Registries
* Registries store images
* These are public or private stores from which user can upload/download images
* Can be done on Docker Hub, which is Docker's version of GitHub
* Docker registries are the distribution component of Docker

# Docker Containers
* Contaienrs are created from Docker images
* Hold everything that is needed for an application to run
* Each containers is an isolated and secure application platform
* Docker containers are the run component of Docker
