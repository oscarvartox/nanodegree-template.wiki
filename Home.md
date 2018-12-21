# Nanodegree-template wiki

## Instructions for maintainers/creators of the Nanodegrees

### Setup instructions

Use the corresponding page for your Operating System:

+ [Mac OS X development](setup-mac-explanation).
+ [Linux development](setup-linux-explanation).
+ [Windows 10 development](setup-windows-10-explanation).

### Customizing the Template

#### Working on Windows 10

You will need to customize some properties from `nanodegree/build.sbt` file. Don't worry, they
are simple strings you will have to change to quickly see some changes.

![build file location](images/build-sbt-location.png)

Change the original contents of the `lazy val root` to the following:

```sbt
lazy val root = (project in file(".")).
  settings(
    inThisBuild(List(
      organization := "com.intersysconsulting",
      scalaVersion := "2.12.7",
      version      := "0.0.0-SNAPSHOT"
    )),
    name := "ai-nanodegree",
    micrositeName := "AI Nanodegree",
    micrositeDescription      := "AI Nanodegree",
    micrositeBaseUrl          := "/ai-nanodegree",
    micrositeDocumentationUrl := "/ai-nanodegree/docs.html",
    micrositeStaticDirectory  := (resourceDirectory in Compile).value / "microsite" / "slides",
    micrositeAuthor           := "Intersys Consulting",
    micrositeGitterChannel    := true,
    micrositeGitterChannelUrl := "IntersysConsulting/ai-nanodegree",
    micrositeHomepage         := "https://oscarvartox.github.io/ai-nanodegree",
    micrositeGithubOwner      := "oscarvartox",
    micrositeGithubRepo       := "ai-nanodegree",
    micrositeHighlightLanguages ++= Seq("haskell", "fsharp", "scala", "python", "java", "csharp"),
    micrositeCDNDirectives    := CdnDirectives(
      jsList = List(
        "https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.5/MathJax.js?config=TeX-MML-AM_CHTML,https://oscarvarto.github.io/learning-scala/js/mathjax-config.js"
      )
    ),
    libraryDependencies += scalaTest % Test
  )
```

Notice we are only changing names of the nanodegrees and similar configurations. Once this is done,
publish locally again by calling `run.ps1`. You should get some newer contents in your local development
environment. After that, you should be able to see the new title in the landing page:

![AI Nanodegree landing page](images/ai-nanodegree-landing-page.png)

Now, let's modify the landing page. You will have to change the contents of
`nanodegree-template/nanodegree/src/main/tut/index.md` for that, as shown
in the following picture:

![Modifying landing page](images/modifying-landing-page.png)

Notice that the contents of the web browser doesn't reload automatically. Currently we have
to stop the `run.ps1` script, and run it again.

After you have stopped `run.ps1`, erase almost all the slides, and modules, as shown in the
following picture:

![Erase most modules](images/erase-most-modules-contents.png)

You will have to modify the list of modules in the file
`nanodegree-template/nanodegree/src/main/resources/microsite/data/menu.yml` :

![Location of menu.yml](images/location-menu-yml.png)

Erase all the sample contents, except that one for `module4.html`, which can
be a good guide for content writers on some of the stuff you can do with
current Template. Make it look something like the following:

```yml
options:

    #############################
    # DOCUMENTATION
    #############################

  - title: Welcome!
    url: docs.html
    menu_type: docs
  
  - title: M4 - Functions
    url: docs/module4.html
    menu_type: docs

    #############################
    # SLIDES
    #############################

  - title: M4 - Functions
    url: slides/module4.html
    menu_type: slides
```

Erase all the sample slides, except for those corresponding to `module4` in the following
location:

![Erase most slide contents](images/erase-most-slide-contents.png)

Modify `index.md` contents to suite your needs:

![Modify index.md](images/modify-index-md.png)

Execute `run.ps1` again, and inspect the landing page, the Documentation section as well as
the slide section.

![Inspecting landing page](images/inspecting-landing-page.png)

Take a look at the **sample contents of Module 4**, that will let you know some of the
things you can do out-of-the-box with the templating system as is at this point.

![Inspecting navigation menu](images/inspecting-navigation-menu.png)

+ **GitHub flavored Markdown support** for contents: different styling (bold, emphasis/italics),
  hyperlinks (external and internal), code snippets (using syntax highlighting for different
  programming languages).
+ **Math rendering support** for scientific contents, leveraging **MathJax**. You can use single
  dollar sign for inline math, and double dollar signs for displayed math. Inspect the sample
  contents if you want to take advantage of the built-in **support for LaTeX** we have in the
  template. This can be of great value to document Machine Learning, Computer Science
  algorithms, and other math heavy contents with **superb quality**.

**The slide section** has a clean and simple appeareance that you can customize, taking advantage
of modern Web technologies. To customize the Sliding for your Web site, take a look at the
documentation of the excellent `reveal.js` project.

+ <https://revealjs.com/#/>
+ <https://github.com/hakimel/reveal.js/>

![Inspecting slides](images/inspecting-slides.png)

**Gitter support** can be leveraged once you create a room in the IntersysConsulting organization
page. You should have admin priviles to do that, but once created, you could ask other members for
help there:

![Asking for help gitter channel](images/gitter-support-inline.png)

![Asking for help gitter channel 2](images/gitter-support.png)

### Publishing the Nanodegree to GitHub Pages

### From Windows 10

1. Remove current origin from the template.

   ```shell
   git remote remove origin
   ```

2. Create a repo somewhere you have permissions to publish in GitHub. For this example, I created
   `oscarvartox/ai-nanodegree`

   ```shell
   git remote add origin git@github.com:oscarvartox/ai-nanodegree.git
   ```

3. Create a `develop` branch with current contents, and push it to your new origin.

   ```shell
   git checkout -b develop
   git push -u origin develop
   ```

4. At this point, we don't have a remote `gh-pages` branch, and it is necessary to create that one
   in the remote repository. We recommend that you follow instructions given in the [`README.md`
   for `sbt-ghpages`](https://github.com/sbt/sbt-ghpages#initializing-the-gh-pages-branch). We
   are copying (somewhat tweaked for Powershell/Windows 10) those instructions here for the sake
   of completeness:

   ```powershell
   # Using a fresh, temporary clone is safest for this procedure
   > mkdir -p C:\tmp
   > pushd C:\tmp
   > git clone git@github.com:youruser/yourproject.git
   > cd yourproject

   # Create branch with no history or content
   > git checkout --orphan gh-pages
   > git rm -rf .

   # Establish the branch existence
   > git commit --allow-empty -m "Initialize gh-pages branch"
   > git push origin gh-pages

   # Return to original working copy clone, we're finished with the /tmp one
   > popd
   > rm -Recurse -Force C:\tmp\yourproject
   ```

   **Note**: even when those instructions were written with a Linux shell in mind, similar
   instructions work for Windows 10 as well. Specifically, you might need to change the
   paths given in the instructions. For example, instead of using `/tmp`, you might need to
   use `C:\tmp`.  

5. Verify the settings of your repository. You would need admin privileges (in your GitHub repo)
   for this.

   ![gh-pages branch is used to publish your site](images/gh-pages-branch-for-publishing.png)

6. The easiest way to publish your site on Windows 10 (YMMV), is by using Python's `ghp-import`.
   I recommend that you install it using `pip` (once you have already installed, say, Python 3.X
   and it is available in your `PATH`), with something like `> pip install ghp-import`.

   Once you have installed `ghp-import` and it is available in your `PATH` (you may need to add
   it from the `scripts` folder where it is installed by `pip`).

   ![Adding scripts folder to your PATH to find ghp-import](images/adding-scripts-folder-to-path.png)

   Now, you are ready to publish your site, you only need to pass `ghp-import` the `_site` folder
   as a parameter. You may need to do something like (assuming you are calling the command from
   the root of your repository):

   ```powershell
   > ghp-import.exe .\nanodegree\_site\
   ```

   Notice that using `publish.sh -s` script won't work smoothly on Docker. That is expected to
   work fine when you are developing using your "native" development environment
   (Linux/Mac OS X).

   After this, you *still* need to push your site contents. Simply do it with

   ```powershell
   > git push origin gh-pages
   ```

   Don't forget to commit and push your local changes to `develop` branch also (before pushing to
   `gh-pages`).