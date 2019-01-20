After compiling SORT with source code, there should be a binary folder with the name 'bin' in SORT root folder. Usually, the binary is named 'sort_r' for release version build and 'sort_d' for debugging version build. It is also fine to generate or copy the binary to any other desired folder with other binary file names.

# Copying Blender Plugin
There is a folder with the name 'sortblend', which has all blender plugin python source code in it. In order to add SORT in Blender as a new renderer, it is mandatory to copy the source code to the following folder,
* ##Windows##  
C:\Program Files\Blender\2.79\scripts\addons
* ##Mac OS##  
~/Library/Application Support/Blender/2.79/script/addons/
* ##Ubuntu##  
/home/$user/blender/2.79/scripts/addons/