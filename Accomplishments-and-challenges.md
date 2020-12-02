**Accomplishments**  
Of my 3 proposed tasks, I've successfully completed the first 2, as seen in [this website](https://srao.web.cern.ch/srao/). The main features of this website are:
* The user manual caters to users of different levels (novice, advanced, and developers).
* The website allows seamless content search across the restructured user manual, code reference, and news articles.
* The user manual content is in Markdown, and uses LaTeX only for the equations. This could encourage more contributions from users.

I had to revise my proposal and exclude the tutorials task early in the project, as it needed more time than I'd originally planned.

**Challenges**  
* **Working with multiple repositories**: being new to git and CMake, it took me the entire _Community Bonding phase_ (Aug-Sep) to understand the current workflow and how to maintain it as far as possible.
* **Running Allpix Squared on Windows Subsystem for Linux (WSL)**: To test the existing documentation, I attempted to run AP2 on WSL, and ran into quite a few issues. Eventually, I did manage to run an instance of AP2 on Ubuntu for Windows. Happy to report that the existing documentation needed no fixing! There is scope for enhancing the content for Windows users, in future.
* **Eliminating Pandoc from the workflow**: This step turned out to be trickier than we'd anticipated.  
  * It required converting the user manual content from LaTeX to Markdown for ease of use with static-site generators like Hugo and MkDocs.
  * We had to test multiple plugins to convert LaTeX to HTML, and eventually settled on Mathjax for MkDocs.
  * To ensure that the LaTeX equations were legible in both Gitlab as well as HTML, it was necessary to tweak the CMake files and edit the Markdown files at runtime only.  

My mentors made it all possible! 