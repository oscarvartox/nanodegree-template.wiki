# Instructions to start a Nanodegree with the Template: Mac OS X

Let's review how to start a Nanodegree using the
Nanodegree Template hosted at:

<https://github.com/oscarvartox/nanodegree-template>

## Developing by direct installation of prerequisites

If you know your way, this is the recommended approach for Mac OS X. It will be faster and simpler.
Personally, I recommend the usage of `homebrew` to install (some) dependencies. Install it following 
[Homebrew install instructions](https://brew.sh/).

Some prerequisites:

+ ruby
+ jekyll
+ pandoc
+ sbt
+ scala
+ A recent version of OpenJDK

Clone this repo, and focus in the contents of the inner folder `nanodegree`. Use `publish.sh` to
develop locally and to publish your site to GitHub pages. You may need to setup `gh-pages` branch first
because we are assuming you are using this branch to publish your site. Take a look at the
documentation from `sbt-ghpages` plugin, that is used by this project. You may find the section
<https://github.com/sbt/sbt-ghpages#initializing-the-gh-pages-branch> specially valuable.

## Developing using Docker

1. Install docker for your platform.

   The easiest way to do it for Mac OS X is to download the
   community edition from:

   <https://www.docker.com/products/docker-desktop>

   Once you have installed it, you have to provide enough
   computational resources to your Docker installation in
   order to be able to use it smoothly.

   For example, make sure you assign enough RAM and
   computational power to it.

   You also have to make sure to provide enough permissions so that
   docker can use some directories in your hard drive to mount them
   into Docker containers.

2. Step 2 reads: "Fork this repo":
   <https://github.com/oscarvartox/nanodegree-template>

3. Step 3: For me, my $WORKDIR `/Users/oscarvarto/gitRepos/nanodegree-template`.
4. Clone this repo. You can use the command line to do it, and use something like:

   ```shell
   git clone https://github.com/oscarvartox/nanodegree-template
   ```

5. **Inside** your newly cloned repo, you would find the following directory
   structure:

   ```shell
   $ tree . -L 2
   .
   ├── Dockerfile
   ├── LICENSE.md
   ├── README.md
   ├── build.ps1
   ├── build.sh
   ├── nanodegree
   │   ├── CONTRIBUTING.md
   │   ├── LICENSE.md
   │   ├── README.md
   │   ├── build.sbt
   │   ├── project
   │   ├── publish.sh
   │   ├── setup
   │   ├── slides
   │   └── src
   ├── run.ps1
   └── run.sh
   ```

   We are only inspecting the first two levels here. The important files for
   you, as a Nanodegree creator, are:

   ```shell
   $ tree . -L 2
   .
   ├── Dockerfile
   ├── build.sh
   ├── nanodegree
   │   ├── publish.sh
   └── run.sh
   ```

   + `build.sh`.

   This super-simple bash script has the unique responsibility to build the docker image
   you will be using.

       ```shell
       docker build -t nanodegree-scaffolding .
       ```

   + `run.sh`

   Once you had built your docker image, you are ready to use it. For that you can use the
   `run.sh` bash script:

   ```shell
   docker run -it --rm \
    -p 35729:35729 \
    -p 4000:4000 \
    --name=scaffold \
    -v ~/.ivy2:/root/.ivy2  -v ~/.sbt:/root/.sbt \
    -w /nanodegree \
    -v $(pwd)/nanodegree:/nanodegree \
    nanodegree-scaffolding ./publish.sh -l
   ```

   This is a little bit more complex than the previous script, but you don't have to worry too
   much about its contents.

   TODO: fully explain the command line arguments for the docker command above.

   + `publish.sh`

   This bash script can be run with three different arguments:

    + `-h` or `--help`: To provide brief documentation about the usage of `publish.sh`.
    + `-l` or `--local`: To develop locally, and be able to preview your
      nanodegree contents before publishing.
    + `-s` or `--site`: To publish to GitHub pages. Notice you need to have configured your
      GitHub repository in order to use this feature correctly.

6. Build the docker image with: `./build.sh`. It will take a while the first time you do it.
7. Execute `./run.sh` and wait. Again, it will take a while the first time, because it has to
   download all the dependencies required to build the project.
8. Open your browser at

   + <http://127.0.0.1:4000/scala-essentials-nanodegree/>
   + <http://localhost:4000/scala-essentials-nanodegree/>
   + <http://localhost:4000/scala-essentials-nanodegree/index.html>

You should see your newly created Nanodegree with some Scala sample contents here. Next videos
will show you how to customize this sample contents for your own purposes.