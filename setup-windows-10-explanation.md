# Instructions to start a Nanodegree with the Template: Windows 10

Let's review how to start a Nanodegree using the
Nanodegree Template hosted at:

<https://github.com/oscarvartox/nanodegree-template>

First, we are going to review the requirements for Windows 10.

## Steps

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

2. Step 2 reads: "Fork this repo":
   <https://github.com/oscarvartox/nanodegree-template>

3. For me, %WORKDIR% is `C:\Users\ovarg`.
4. To clone your fork you should have `git` installed. You could install it using a

   + [GUI installer](https://git-scm.com/download/win).
   + [Command line installer with Chocolatey](https://chocolatey.org/), by using a `Powershell`
     with admin permissions:

    ```powershell
    choco install git
    ```

   Once you have `git` installed, clone your repo with `Powershell` with the usual instruction:

    ```powershell
    git clone git@github.com:oscarvartox/nanodegree-template.git ai-nanodegree
    ```

    If you wanted your nanodegree to be named `ai-nanodegree`. Notice I am using `ssh` protocol
    in the above instruction. You may need to switch to `https` if you don't want to create an
    ssh key. If you are comfortable with `chocolatey`, you may also install the required
    command-line tools with

     ```powershell
     choco install openssh
     ```

    Once you had installed `openssh`, you may be able to follow instructions from

      + <https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/>
      + <https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/>

    to use the `ssh` protocol.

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

   ![Pulling the docker image](images/docker-pull-scaffolding-template.png)

   Notice that the above instruction will work only if you have already started the docker
   service.

6. Once you have pulled the docker image, you can start using it by calling `.\run.ps1`:

   ```powershell
   > .\run.ps1
   ```

   ![Template working](images/template-Windows10-working.png)

   You can browse the initial Template using the `localhost:4000/scala-essentials-nanodegree/index.html` index page.

   *Note*: It may be possible that this step fails with a message saying that
   some folders don't exist.