The following are the core tools we use in our projects. Individual Github repositories document their own requirements, including specific modules or libraries as well as software not listed here.

We recommend that anyone who will be working on our projects take the time to become familiar with Github and Git, as well as any of the other tools they will be using actively. We expect RAs to be proficient in all of the core tools.

### Github & Git

Github is the lynchpin of our work. We store our project repositories on Github. We use the Git version control system to organize our code and data. We use issues on Github to manage tasks and structure communication around projects. We use Github wikis to store supplemental information related to our projects.

Anyone who is new to Git / Github should start by reading the following Github guides
* [Git Handbook](https://guides.github.com/introduction/git-handbook/)
* [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
* [Mastering Issues](https://guides.github.com/features/issues/)
* [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

The book [Pro Git Second Edition](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) is the standard source of more detailed documentation. It provides a good practical reference for how to execute specific tasks. It is freely available online.

For deeper understanding, we strongly recommend that you read chapters 4-9 of the book [Version Control with Git, 2nd Edition](https://www.amazon.com/Version-Control-Git-collaborative-development-ebook/dp/B008Y4OR3A/ref=mt_kindle?_encoding=UTF8&me=&qid=1531951134). It provides a much more detailed ground up explanation of how Git works and why. Many aspects of Git are confusing to newcomers, and understanding the underlying structure will make your work more efficient (and less frustrating!).

**Setup Steps:** [Install the Github desktop client and create a Github account](https://help.github.com/articles/set-up-git/). When you install the desktop client, be sure to click the button to install the Git command line tools as well. Give your Github ID to a lab member who can give you permissions to the appropriate repositories.

### Git LFS

Git LFS is a separate piece of software that allows Git to handle large files. We require everyone running one of our repositories to have Git LFS installed because inadvertently committing large files directly can cause bad things to happen.

**Setup Steps:** [Install Git LFS](https://git-lfs.github.com/). Note that you only need to do step 1 under "Getting Started" at this point.

### Dropbox

We use Dropbox to store files that are too big for Github (even with LFS), as well as archives from pre-Github projects and other kinds of files that don't have a natural home in repositories.

**Setup Steps:** [Install Dropbox](https://www.dropbox.com/install). Ask a lab member to give you access to the any Dropbox directories you will need for your project(s).


### Python

We use Python to control the running of code and for many other data building and analysis tasks. There are many excellent online introductions to Python including [this one](http://swcarpentry.github.io/python-novice-inflammation/) from Software Carpentry. The book [Learning Python](https://www.amazon.com/Learning-Python-5th-Mark-Lutz/dp/1449355730/ref=sr_1_3?ie=UTF8&qid=1531952469&sr=8-3&keywords=learning+python) by Mark Lutz is the definitive manual. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses focusing specifically on data analysis; several introductory courses are free, while more advanced courses require a subscription. 

Python currently exists in two different development streams, Python 2 (versions numbered 2.X) and Python 3 (versions numbered 3.X). We use Python 3 for our projects and you should make sure you have this version installed.

We have developed some simple Python tools for managing the execution of code in our repositories which are collected in the [gslab_python](https://github.com/gslab-econ/gslab_python) repository. Everyone should have an updated version of these tools installed.

**Setup Steps:** 
1. All Mac / Linux machines and many Windows machines come with Python installed. You can confirm whether it is by going to a terminal / bash window and typing `python`. If it is installed, you should see a welcome message indicating the version of Python (you can type `quit()` to exit). If it is not installed, or if you only have the 2.X version, you can install the most recent version [here](https://www.python.org/getit/). 
2. [Install the GSLab Make Library](https://github.com/gentzkow/gslab_make).

### LyX

We use LyX as our front end Latex editor for most projects. Documentation is on the main page [here](https://www.lyx.org/). Note that you will need to install a TeX system such as MiKTeX on Windows or MacTex on Mac OS before installing the LyX software itself. Instructions for this are on the LyX download page.

**Setup Steps:** [Install LyX](https://www.lyx.org/Download)

### R

[R](https://www.r-project.org/) is one of the main statistical packages we use. Good resources for learning R are the [Analysis](http://swcarpentry.github.io/r-novice-gapminder/) and [Programming](http://swcarpentry.github.io/r-novice-inflammation/) tutorials from Software Carpentry. [R4DS](https://r4ds.had.co.nz/) is a great introduction to all stages of the data analysis pipeline. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses covering a wide range of topics; several introductory courses are free, while more advanced courses require a subscription. 

**Setup Steps:** [Install R](https://cran.cnr.berkeley.edu/). [Install R Studio](https://www.rstudio.com/), an extremely useful integrated development environment.

### Stata

[Stata](https://www.stata.com/) is the other main statistical package we use. Some resources for learning Stata are the [UNC Population Center Tutorial](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial) and Christopher Baum's lecture [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf).

**Setup Steps:** Stata is commercial software and will be typically purchased / installed through your university.