# Instructions to start a Nanodegree with the Template: Windows 10

Let's review how to start a Nanodegree using the
Nanodegree Template hosted at:

<https://github.com/oscarvarto/nanodegree-template>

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

2.  Step 2 reads: "Fork this repo":
   <https://github.com/oscarvarto/nanodegree-template>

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
    git clone git@github.com:oscarvarto/nanodegree-template.git ai-nanodegree
    ```

    If you wanted your nanodegree to be named `ai-nanodegree`. Notice I am using `git` protocol
    in the above instruction. You may need to switch to `https` if you don't want to create an
    ssh key. If you are comfortable with `chocolatey`, you may also install the required
    command-line tools with

     ```powershell
     choco install openssh
     ```

    Once you had installed `openssh`, you may be able to follow instructions from

      + <https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/>
      + <https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/>

    to use the `git` protocol.