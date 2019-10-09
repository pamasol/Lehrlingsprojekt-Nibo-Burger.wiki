If you setup Atmel Studio as described in [Atmel Studio 7.0 Setup for NIBO Burger](https://github.com/pamasol/Lehrlingsprojekt-Nibo-Burger/wiki/Atmel-Studio-7.0-Setup-for-NIBO-Burger), the NIBO Burger libraries are included via project settings as archive libraries (file ending `.a`).

If you want to include the libraries as `.c` and `.h` files, instead as archive libraries, you can follow this guide.

The integration of c files in the project has advantages like:

* Other users do not have to download the library separately. They can just clone the git repo and they are ready to go.
* You can easily navigate through the library and check the functions from the library you are using in your code.

Open Atmel Studio 7.0 and perform following steps.

1. File > New > Project... > NIBO Burger_Vorlage1

![19_create_project_based_on_template](https://user-images.githubusercontent.com/7021907/66502731-2cf21e80-eac6-11e9-96d0-31a0f7e32603.png)

2. Add folder niboruger with c files to the project 

![20_Add_folder_to_project](https://user-images.githubusercontent.com/7021907/66502732-2cf21e80-eac6-11e9-95e4-27ee7b8e43b5.png)

3. Remove `C:\Program Files\NiboRoboLib\src\` in Directories and add relative project path `..`

![21_relative_path](https://user-images.githubusercontent.com/7021907/66502735-2d8ab500-eac6-11e9-9619-9ff066849240.png)

4. Don't compile `motpid2.c`

![22_dont_compile_motpid2](https://user-images.githubusercontent.com/7021907/66502736-2d8ab500-eac6-11e9-9a0e-67e46616e3ca.png)

5. Build Project






