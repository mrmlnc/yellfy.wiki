## Only for Windows users.

In the Windows API, the maximum path length (MAX_PATH) is defined as 260 characters.

If the path consists of more characters - file or folder to delete will not work. For this you will need: either move the subfolders until the path each of them will not be less than the value of MAX_PATH, or rename folders in `c:/a/b/c/d/...`.

The solution to this problem is to use special software or a small batch file.

> **Attention!**
> Version 0.3.1 includes this method. To use this method you have to use the key `-rm`.

Create a text file and save it in the folder where it was installed Raptorius Web kit. Then change the permission to `.bat` and run.

    @echo off
    SetLocal EnableExtensions EnableDelayedExpansion
    
    :: ----------------------------------------
    :: Folder
    :: ----------------------------------------
    
    set mainfolder=node_modules
    
    
    :: ----------------------------------------
    :: Remove all files
    :: ----------------------------------------
    
    rd /s /q "%mainfolder%"
    
    
    :: ----------------------------------------
    :: Move and delete other files
    :: ----------------------------------------
    
    for /F "delims=" %%a in ('dir /b /s /d "%mainfolder%"') do (
      move "%%~a" "a"
      rd /s /q "a"
    )
    
    :: ----------------------------------------
    :: Remove folder %mainfolder%
    :: ----------------------------------------
    
    rd /s /q "%mainfolder%"



