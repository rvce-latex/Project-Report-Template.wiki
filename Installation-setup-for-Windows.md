# Installation Setup:
## Download
The following are files needed for setting up Latex in your Windows machine:
1. Miktex - It's like a C compiler: Download it from [Here](https://miktex.org/download)
2. TeXstudio/Texmaker - It's like a Code editor, which provides more functionality than the native editor(TeXworks) that ships with Miktex: Download TeXstudio from [Here](https://www.texstudio.org/) (or) Texmaker from [Here](https://www.xm1math.net/texmaker/download.html).

Note: In Youtube videos, you might have seen using Texmaker, but I personally realized later TeXstudio is better. But it's upto your preference to choise.

Now that we have done with the basic setup to run a latex document in your system. Next we need to setup some more tools to work with Bibliography and Abbreviations (Acronyms) in your project report.
1. JabRef - It's a free reference manager: Download it from [Here](https://www.jabref.org/download/win)
1. Strawberry Perl - Tool needed to properly compile your Bibiliography: Download Strawberry Perl from [Here](https://strawberryperl.com/)

## Installation

Let's begin with the installation of Miktex, with all default setting. Once done, you can Update your packages using 'MiKTeX Console'.

![image](https://github.com/rvce-latex/Project-Report-Template/assets/85557733/ed35a648-9ded-44f9-bdf2-af89ff6000aa)

Next, install your preferred code editor, with default options during the installation.

Next, you can download the zip file of the Project report from [here](https://github.com/rvce-latex/Project-Report-Template).

![image](https://github.com/rvce-latex/Project-Report-Template/assets/85557733/24e559d6-8e15-4fed-9511-002fe72a9251)

Now extract the above downloaded zip file(Project-Report-Template-main.zip) in a preferred location of your machine and navigate to the location `\Project-Report-Template-main\Project-Report-Template-main`, where you will find `Main.tex` file. Open it with your preferred code editor, in my case it will be "TeXstudio".

![image](https://github.com/rvce-latex/Project-Report-Template/assets/85557733/198b7718-0012-4bab-b565-472c070bee9d)

After opening the file, you can click on Play button, as marked in the following image, you end up getting a Pop-up image for the additional package installations, you can either `install` directly [so that you can see which packages are all getting installed on your machine] (or) you can _Uncheck_ `Always show this dialog` option at the bottom of the pop-up window [which installs all the necessary packages to run the first latext document, but this might have to be re-enabled to ensure that you aren't installing any 'miscellaneous' package that might tread your data]. This process will take sometime and the 'play head' turns Gray and 'stop' button turns Red, so **be patient**.

![image](https://github.com/rvce-latex/Project-Report-Template/assets/85557733/cbfadbe9-69f8-4a1d-9a03-3a0f4807f024)

Once, you see back your play gets back to Green, you can use this 
![image](https://github.com/rvce-latex/Project-Report-Template/assets/85557733/51083ad2-950c-4c13-bcf4-40f50bf17488)
 to view the PDF file.

You might notice that your "Abbreviation" page turns *blank*. This is where you need to install Perl. After your sucessfull installation, you might look into [Compiling Abbreviations and List of symbols](https://github.com/rvce-latex/Project-Report-Template/wiki/Compiling-Abbreviations-and-List-of-symbols) page for that. Also, go through [Compiling Bibliography](https://github.com/rvce-latex/Project-Report-Template/wiki/Compiling-Bibliography) page for compiling your bibiliography.

