# Instructions to start a Nanodegree with the Template

## Windows 10 with Windows Subsystem for Linux

If you know how your way through linux command line, it might be more convenient for you to use WSL, and
install the prerequisites:

+ ruby
+ jekyll
+ pandoc
+ sbt
+ scala
+ A recent version of OpenJDK

Use `publish.sh` to develop locally and publish your site to GitHub pages.

## Windows 10 with Docker

### Prerequisites: Java and sbt

This solution, will only work, of course, if you already have installed `sbt` and
a working installation of java.

+ If you are doing development, it might make sense for you to download
  [latest HotSpot (version 11 at the moment of writing) from AdoptOpenJDK](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot)
  for your Windows installation. You can unzip the file in `C:\jdk-11.0.1-13`
  (or similar name, according to your preferences, and the version you actually
  downloaded). That location can be the value of your `JAVA_HOME` environment
  variable.

  ![jdk-11 decompressed](images/jdk-11-decompressed.png)

  You have to make sure that `java` is in your `PATH`. You can add `%JAVA_HOME%\bin` manually to your `PATH` environment variables by
  *editing your system/user environment variables*:

  ![Edit your PATH environment variable](images/edit-environment-variables.png)

  Press the `Environment Variables` button in the dialog:

  ![Press env var button](images/edit-environment-variables-2.png)

  Create a `JAVA_HOME` variable with the value of your actual path you used to unzip
  your JAVA OpenJDK download:

  ![Create a JAVA_HOME env var](images/java-home-environment-variable.png)

  And finally, make sure to add `%JAVA_HOME%\bin` to your `PATH`. If you have admin
  privileges, you could modify your System Variables, otherwise, you would have to
  modify your `User` environment variables accordingly, following an identical procedure.

  ![Adding bin directory to your PATH](images/adding-javahome-bin-to-path.png)

  Verify you can call `java`/`javac` from a newly created powershell window, by reading the
  version you have installed in your system.

  ![Java and Javac in PATH verification](images/java-javac-in-path-verification.png)

+ Install sbt from https://www.scala-sbt.org/download.html.

  Verify that you have sbt installed and present in your `PATH`, by calling `sbt about`.

  ![Calling sbt about for the first time](images/calling-sbt-about.png)

  This downloads binaries and caches them in sbt/scala/ivy specific directories. **It is
  important that this directories exist** in your development machine installation, because
  the docker image mounts this locations as volumes, so that the downloads are cached there,
  and you don't have to download everything every time you use the Template system.

  ![Final output of sbt about](images/final-output-sbt-about.png)

## Using the templating system

Let's review how to start a Nanodegree using the
Nanodegree Template hosted at:

<https://github.com/oscarvartox/nanodegree-template>

First, we are going to review the requirements for Windows 10.

1. Install docker for Windows 10 from:

   <https://store.docker.com/editions/community/docker-ce-desktop-windows>

   You will need to create an ID and download an installer once you have logged in. It will be
   necessary to turn some features on:

   ![Turn windows features on/off](images/turn-containers-hyper-v-on.png)

   Specifically, you need to activate:

     + Containers
     + Hyper-V

   You should configure some Docker settings, for example:

     + Assign enough RAM and processing power

     ![Assign enough RAM and processing power](images/assign-enough-resources.PNG)

     + Allow local drive usage

     ![Allow local drive usage](images/assign-disk-permissions.PNG)

     **Note**: If you are using your corporate account, you may be unable to share your local
     drive. In that case, a workaround is to create another User account, that is not using
     your Microsoft (work) credentials to login, and add that account to the `docker-users` group.

     ![Add your account to docker-users group](images/add-docker-users-computer-management.png)

     For more information, please [take a look at this ticket](https://github.com/docker/for-win/issues/868)

2. Step 2 reads: "Fork this repo":
   <https://github.com/oscarvartox/nanodegree-template>

3. For me, %WORKDIR% is `C:\Users\ovarg`.
4. To clone your fork you should have `git` installed. You could install it using a

   + [GUI installer](https://git-scm.com/download/win).
   + [Command line installer with Chocolatey](https://chocolatey.org/), by using a `Powershell`
     with admin permissions:

     To install `chocolatey`, follow instructions for `cmd.exe` or `powershell` (your choice)
     from <https://chocolatey.org/install>

    ```powershell
    choco install git
    ```

   Once you have `git` installed, clone your repo with `Powershell` with the usual instruction:

    ```powershell
    git clone git@github.com:oscarvartox/nanodegree-template.git
    ```

    Notice I am using `ssh` protocol in the above instruction. You may need to switch to
    `https` if you don't want to create an ssh key. If you are comfortable with `chocolatey`,
    you may also install the required command-line tools with

     ```powershell
     choco install openssh
     ```

    Once you had installed `openssh`, you may be able to follow instructions from

      + <https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/>
      + <https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/>

    to use the `ssh` protocol.

    It is strongly recommended that you use `ssh` for additional security and development
    convenience. You will be able to perform `git` operations (e.g. `push`, `pull`, etc.)
    without entering your credentials every time. That will speed up your development cycle
    in the long term.

5. **Inside** your newly cloned repo, you should see the following directory structure:

   ![WORKDIR](images/nanodegree-template-structure.png)

   and the inner `nanodegree` folder should look similar to this:

   ![Inner directory](images/nanodegree-template-structure-inner-dir.png)

   The important files for you, as a Nanodegree creator, are:

     + `pull.ps1`
     + `nanodegree\publish.sh`
     + `run.ps1`

   **Optionally**, and only if you want to get newer packages/dependencies: `Dockerfile` and `build.sh`.  

   In the simplest use case, you would only need to call `pull.ps1`. It is (very) possible, that
   you have to `Set-ExecutionPolicy` first using a Powershell window with admin privileges. For
   example, if we try to execute the `build.ps1` script as is, we get an error because we don't
   have enough permissions to execute arbitrary powershell scripts:

   ![Running scripts is disabled on this system](images/before-set-execution-policy.png)

   So, we have to allow the execution of our scripts with a Powershell Admin window, and using
   `Set-ExecutionPolicy`, as shown in the following picture:  

   ![Modifying execution policy](images/execution-policy.png)

   After this change, it is possible to call any of our scripts. Use your elevated permissions
   with care and call `pull.ps1`, which simply pulls tag `v0.1` of our `nanodegree-scaffolding`
   template docker image.

    ```powershell
    > .\pull.ps1
    ```

   And you should see something like this:  

   ![Pulling the image](images/docker-pull.png)

   Notice that the above instruction will work only if you have already started the docker
   service.

6. Once you have pulled the docker image, you can start using it by calling `.\run.ps1`:

   ```powershell
   > .\run.ps1
   ```

   ![Template working](images/template-Windows10-working.png)

   You can browse the initial Template using the `localhost:4000/scala-essentials-nanodegree/index.html` index page.

   **Note**: It may be possible that this step fails with a message saying that
   some folders don't exist. That might happen if you have never used `sbt` in your
   development machine. One way to solve the error message saying that `.ivy2` folders
   and others don't exist, is to call sbt for the very first time and simply asking
   that it returns the version you have installed:

   ```powershell
   > sbt about
   ```
