# eventsappstart
This is a simple events app

# GIT Command

These commands copy the files from a separate repository’s `main` branch into your current repository.

1. **Add a remote**
   ```bash
   git remote add eventsapp-start https://github.com/courserepos/eventsappstart
   ```
   Adds a named Git remote called `eventsapp-start` pointing to the starter repository.

   - `eventsapp-start` is just a local nickname.
   - It does not download anything yet.

2. **Fetch the remote repository**
   ```bash
   git fetch eventsapp-start
   ```
   Downloads the remote repository’s branches and commit objects.

   In particular, it creates/updates a remote-tracking reference named:
   ```text
   eventsapp-start/main
   ```
   This reference represents the remote’s `main` branch.

3. **Copy files from that branch**
   ```bash
   git checkout eventsapp-start/main -- .
   ```
   Copies every file from `eventsapp-start/main` into the current directory and stages those files in the current index.

   Important details:

   - `--` separates the source revision from pathspecs.
   - `.` means “all files under the current directory.”
   - It **does not switch branches**.
   - It **does not create a commit**.
   - It overwrites matching files in your current working tree and stages the replacements.
   - Files that exist in your current repository but are absent from the starter repository are not automatically deleted.
   - Existing uncommitted changes to matching files can be overwritten.

A modern equivalent is:

```bash
git restore --source=eventsapp-start/main --staged --worktree -- .
```

So, in practice, this sequence imports the starter repository’s `main` branch contents into your current branch without changing which branch you are on.

# Building Docker Images

## Use aws public image
FROM public.ecr.aws/docker/library/node:slim
## Copy application code.
COPY . /app/
## Change the working directory
WORKDIR /app
## Install dependencies.
RUN npm install
## Start the Express app
CMD ["node", "server.js"]

## Events app api and website build
cd /workspaces/eventsapp/events-api/
docker build . -t events-api:v1.0

cd /workspaces/eventsapp/events-website/
docker build . -t events-website:v1.0

## View docker image @techsubodh ➜ /workspaces/eventsapp/events-website (main) $ docker images
                                                                                                                           
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
events-api:v1.0       53d0f1a0419a        466MB          110MB        
events-website:v1.0   3de26db43bf1        472MB          109MB   

## run docker image 

docker run -d -p 8082:8082 events-api:v1.0

docker run -d -p 8080:8080 -e SERVER='http://localhost:8082' --network="host" events-website:v1.0

## Docker other command

○ docker images
○ docker ps -a
○ docker stop <ContainerID>
○ docker rm <ContainerID> --force