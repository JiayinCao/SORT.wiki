SORT is supported on multiple platforms, Windows, Mac OS and Ubuntu.
CMake is necessary to compile SORT.

Visual studio solution project, xcode project and make file can be generated through CMake. With these, you can compile and build the project smoothly and easily. Once SORT is built successfully, a binary will be generated at "Debug"/"Release"/"bin" folder located at the root folder of SORT.

It is also simple to run the code. Theoretically, one can write scripts manually and feed the scripts in SORT binary. However there is no document about scripting the input and even if there is one, it would be terrible to edit those scripts without actually seeing anything when editing. A real time editor will accelerate the process quite a lot and SORT choose Blender as its host.
To try it in Blender, first copy the whole "sortblend" folder to Blender script folder. It is "~/Library/Application Support/Blender/2.75/scripts/addons" on my Mac and "C:\Program Files\Blender Foundation\Blender\2.75\scripts\addons" on my Windows.

Now you can open your Blender, "Ctrl+Alt+U" will bring up an user preference dialog, enable SORT and choose the folder that SORT binary is located. A debug folder can also be set if you want to debug it.

After everything is setup, there will be a new option in the renderer lists, which is SORT, :).