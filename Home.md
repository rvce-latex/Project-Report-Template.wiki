<meta name="google-site-verification" content="mvhdIa0eXt6JYMR45a00JHBgMvNx97rICw2YLtejZk8" />
Welcome to the Latex Project-Report-Template wiki!

>THIS template is shared for the students (UG & PG) of RV College of Engineering, Bengaluru, India.
---

## Compiling **Abbreviations** and **List of symbols**

In this section, we look at important setting that needs to be done in *TexMaker*, before we compile them.

1. Define custom command:
   - In your *texmaker*, goto: User -> User Commands -> Edit User Commands

   ![Custom_cmd_opt](https://user-images.githubusercontent.com/85557733/174431388-698e3fbf-3bff-4fde-9106-89d9f42727c4.JPG)

   - Enter: *Menu Item* `makeglossaries` and *Command* `makeglossaries %` as shown below

   ![Custom_cmd_def](https://user-images.githubusercontent.com/85557733/174431530-19e94743-14b8-4c4d-a9cd-d6cd68ef48c2.JPG)

   - After clicking **Ok**, this should bring in a new command under *Run* menu

   ![Custom_cmd_run](https://user-images.githubusercontent.com/85557733/174431742-946b1ed0-b142-49e1-83b2-3df9e5b9f914.JPG)


2. Run this custom command
   - After running `pdflatex`
      - This could be done either by running Quick Build or PDFLatex
   - Now switch to `makeglossaries` and it once.
      - If you get an error message as shown below, then, you can download perl from [strawberryperl.com](https://strawberryperl.com/) (for windows user).

   ![makeglossaries](https://user-images.githubusercontent.com/85557733/174431835-a5184c81-2b17-4ae5-a0e6-72914773b054.JPG)
   
   - Re-run `pdflatex`
