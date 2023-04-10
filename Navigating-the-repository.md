## What am I looking at in the repository?

`assets/`: Contains documents used to build the project such as `BibTeX` files and document templates.

`code/`: Contains the code for the analyses and to generate the manuscripts. There are subfolders indicating the code used for different drafts of the manuscript. If one wants to replicate this project, they can find most of what they need in this subdirectory.

`data/`: Contains the data files used in the analyses for the manuscript.

`drafts/`: Contains the `.pdf` files that are generated with the `.qmd` files in the `code/` subdirectory. These are the drafts of the manuscript.

`renv/`: Contains some of the `renv` information for the repository. Should regenerate this folder by using `renv::restore()` with the `renv.lock` file.

`.RProfile`: Automatically activates the `renv` environment when starting up a R console in this directory.

`.gitattributes`: Provides some commands to github about recognizing the languages used in this project.

`.gitignore`: Provides directories that should not be recognized by git for version control or for publishing on github

`readme.md`: The `readme` page for this repository.

`renv.lock`: Documents the project's R dependencies and their versions so that others can use that file to recreate the R environment used by the authors when replicating the manuscript.


