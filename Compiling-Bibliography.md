In this page, we will see how compile **Bibliography** in *TexMaker*.

There are 2 ways you can do this.
1. Setting appropriate **Quick Build** option
   - Goto: *Options* -> *Configure TexMaker* and under *Quick Build* category, provide the settings as shown below
   
   ![Quick_build](https://user-images.githubusercontent.com/85557733/174432982-ee3810a0-2119-4517-b8e0-ea0bc33bdf39.JPG)
   
   - Now you can click on the **Quick Build** run bottun directly
   ![Quick_build_btn](https://user-images.githubusercontent.com/85557733/174433149-987a4f09-a2a7-4479-aed9-2e91c6a3872a.JPG)

2. Swapping between different run options
   - Run `PDFLatex` either - by selecting the *PDFLatex* option under run menu (or) - by selecting *Quick Build* (which is set to `PDFLaTex + View PDF` under *Configure TexMaker*) the option under run menu.

   ![PDFLatex_btn](https://user-images.githubusercontent.com/85557733/174433402-df6f54f3-b38e-4d0e-844e-54b90642d2be.JPG)
   (or)
   ![Quick_build_btn](https://user-images.githubusercontent.com/85557733/174433428-50e5af11-8bca-4ca9-96f8-3253c09e2c59.JPG) with appropriate settings under *Configure TexMaker*.

   - Run `BibTex` by selecting the *BibTex* option under run menu

![Bibtex_btn](https://user-images.githubusercontent.com/85557733/174433418-779cfa3e-a326-46e4-8f63-5584f3da6e7f.JPG)

   - Re-run `PDFLatex` again.

## Difference between them.
If you follow (1), the compiling time will be more, every time you want to compile for any update you do to your document. So prefer not to use this option. Better use it at the begining (or) if you have added some references and feeling tired of swapping between menus to get your Bibliography page.