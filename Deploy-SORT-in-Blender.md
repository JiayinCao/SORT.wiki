# Copying Blender Plugin
There is a folder with the name 'sortblend' in SORT root folder, which has all blender plugin python source code in it. In order to add SORT in Blender as a new renderer, it is mandatory to copy the source code folder to the following folder,
* **Windows**  
C:\Program Files\Blender\2.79\scripts\addons
* **Mac OS**  
~/Library/Application Support/Blender/2.79/script/addons/
* **Ubuntu**  
/home/$user/blender/2.79/scripts/addons/

Depending the exact version of Blender, the above paths could be slightly different. However, the paths should be very similar with them.

# Activate SORT in Blender
After compiling SORT with source code, there should be a binary folder with the name 'bin' in SORT root folder. Usually, the binary is named 'sort_r' for release version build and 'sort_d' for debugging version build. It is also fine to generate or copy the binary to any other desired folder with other binary file names.

Open the 'Blender User Preferences' in Blender by choosing 'User Preferences' in 'File' menu.
![](https://lh3.googleusercontent.com/FJBkshRAOSgvo-9yqtZXeRui972lLvWn739brsqEym--rPl75LreMo4XFwPfC5cxA0yaBJU7Tw0YwuUj_8gC-n2AdfWAIEHcjXsFM16ug0r9CTCVgyG1dpY_4hw0rvRuUcXlBG1ZAZKNQFcTmcYLeWsg2dL8vpsm539SjU6DyMsJE9svp_TC7mxwVDBMxnW90rSN8NcbFoWEcxjcRPJ7jUO60dXC62zV6_oqDg2VfDkaW4r7Ikfwt3K2xrAzM32eRxHNYU49R0P_5dHmPWYEnyI_p-8ShpxipiyRa4T_OJmkWOuMSAqtrOk8m62y1A7E4HmIZgxLX1pTO5J2Nm77xNxp8mDClnMzyIBf_zD1G6pya13ZKvG6XJlrKi27fCuQoM9_SzzQw8RxnsNXn0LIMsNSOilGG9D1wnuuAbGUjWiIMC7asEqaIcySZgEYltrPU0z01Vk36w9o3nSU0IPKN9YxhjCCROZLF0fApHxkqqNP3IctlJwK2V2pERR1cjyYrE5bU4Z-FNpzNvpiDlB4M4oGPGEdYT9mfPaXd1iPVS0sgkYo2VoDtJorJ3esaGqyDU844JdHyvvaido7PZMbPThL8qeIyrrV_TYzzpbOuMD40abfDRNupK5aNRG-hlGCd-_QZLoAgaUPsxjhYPsAL3oS5utnLoFtabAC4ZlYGQ9TMA2o-XwQkIaXiI6Xiz2y4nVZoQEshToxaJoGx_g=w1836-h1078-no)
Tick the checkbox before SORT and set the path of SORT binary to the folder that has SORT binary.
There is another optional path to be set, it is supposed to be set to the binary path of PBRT so that it can export some scene to PBRT for a reference rendering result. The compilation of PBRT is out of scope of this wiki, please refer [this page](https://pbrt.org/) for further detail. This path is totally optional, meaning SORT will work just fine without it being set to anything.

# Picking SORT as the Renderer
After SORT is activated in Blender, the next step is to pick SORT as the renderer in Blender so that Blender will send jobs to SORT for rendering.
![](https://lh3.googleusercontent.com/E5cQfkpdryBVoc293ihoZLFFM7aNcGCRppyBWO976ADqHlKBVxaeP9ZnN7YNjCPXOfD7hwUUQ5JHk_onDa4VEyq1nNvukXAOK6dXeR6UpEd1K_7gbAmRNiF-pnJSaP7AlLXwCXIiUj5307d2WTLqARLWCtxnGGd0y1zTXco3G_-6RxiFrAFp9d-JeyecAec7BDc0AKbQbGjabjCubfgu3DgquTfe8qUYBi8bXJvMTCID1igGx6GJfyy-LNbUArolkK0SfZtpt5ABn6ob6VYsiht5_1hE32L7vZpjyDCyD_7wLd6fIITINBqou3yByA6m2ZEaiJxx2tI-zYbpKi4JCmjW8GXFFf36k1Z0RyXWnr7gs8rEByoAcaCWph_I1L6_R4vVS5_hKHXQlPNZqs0tvJDBPE_VlT3TMbQDFQblEulXJ8JuiAexrv_iH5lBruwqU1tNF0MTaHJBRREREEXyioqXA9229AyEQOAgkqtTYJMK1cI_GwxVNfdZ7jbLfTNigb9wgpJqAZySz9T_Bpd2e5ak20ALiTyyj9QDcOkP7JGpPCN2JRQxsWq6axCyZDKik1I6FAdnXoGJxWYZYPAw8_Q7SAJqN9NiP_Uhhl5NHo9oxe5DbJLpIECfDfVMD_t-ZKT9bQX-2V9Mdvyg0YI0o9FTrKpYfaHHPMsP49k52Aso2MEWZTs8xUn3ZfdXVYS-sU9peuImB-idG_vVcKw=w1836-h1074-no)
Simply by choosing SORT in engine will pick it as the main renderer. The rendering process is no difference from other engines.