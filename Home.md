# How to use this app #

## Installation Guide ##
1. Download this repository
2. Unzip it to some location (Remember it!)
3. Open the "Wallpaper Animator" folder and start the "Wallpaper Animator.exe". It should look something like this:

![](https://user-images.githubusercontent.com/60315338/130852943-b30a7e84-fa02-4e3d-b989-c6ffe3047a53.png)

4. Once you started the .exe once, it should create two folders named "Display Data" and "Projects".
5. You need a valid FFmpeg installation on your computer. Once you have it, go to the settings and add the path to the _ffplay.exe_.

## Creating Animated Wallpapers ##
**You need:**
* 1 Wallpaper file (For example a video / image / gif, just something you want to have as a wallpaper)
* 1 Preview file (Optional, just an image / gif named "preview"; This will be used as a small preview (Suprise!!))

**Next steps:**
1. Put the neccessary files into a new folder and give it a nice name
2. Move the folder into the Projects directory
3. Start the "Wallpaper Animator.exe"; it will automatically detect your new project
4. If you click on the project, you should get a more detailed view. If the file shown there isn't your main wallpaper file, you can change it with the select button. (Don't forget to save it!)

**Note:** You can use multiple sub-folders to make the projects folder more organized.

## Using Wallpaper Engine Projects ##
You can also just take a project from the [Wallpaper Engine workshop](https://steamcommunity.com/app/431960/workshop/).
1. Select a project: Supported types are: Video (fully supported), Web (Can only redirect Mouse inputs) and Scene (experimental). You can filter these on the website
2. Download it (Figure this one out by yourself)
3. If the file is zipped, unzip it
4. Move the folder containing the downloaded files into the projects folder.
5. Start the "Wallpaper Animator.exe"

### Note: ###
The type Video is fully supported, but the type Web is only mostly supported. This just means you have a higher chance to run into bugs and only have limited input.

The type Scene works as follows: A Scene always has a .pkg file containing the data. Most of the times there are images inside, which this program tries to extract into seperate files. If there arent any images or the program doesnt know hoe to deal with the image format, nothing will happen. Also, the program won't be able to compile any shaders in a Scene.

## Playlists ##
If you are in the Projects-view, you can click on the three lines in the top right corner. In the newly opened menu you can manage your playlists

#### What is a playlist? ####
You can either assign a single project to a screen, or a playlist containing multiple projects. With a playlist the program chooses one of the projects according to the selected method.

## Settings ##
You can browse your Project folder, enable autostart for this program and start/stop the animated wallpaper

## Displays ##
Here you can assign a Wallpaper to a screen. It should look something like this:
![(Number of displays depends on your setup)](https://user-images.githubusercontent.com/60315338/130855439-aaeb223d-b974-4973-8bfb-e894e5e30603.png)
1. Click on the screen you want to assign a wallpaper to
2. Use the select button and select your project
3. Check if the screen is enabled
4. Start the Wallpaper Animator or use the Update Button

## Systray ##
A small icon will appear in your systray

![](https://github.com/Real-Gollum/Wallpaper-Animator/assets/60315338/b614b44c-9dde-43fe-be00-da9ef845ee78)

Click on it to open the interface, or right click it for more options

## Useful Information ##
- Your wallpaper will pause if your CPU or GPU-3D/GPU-Video-Decode exceeds 70%, and will start running again at less than 65%.
- Once you stop an animated Wallpaper it could stay visible for some time. Ignore it, change your wallpaper inside the windows settings, or reboot your system.
- Preview images load in the background, so they'll take some time to show up.
- Please stick to ascii when naming your projetcs / file, otherwise there is a possibility for random crashes (unlikely, but not impossible).
- Wallpapers will pause when not visible (If your system language is not on English / German, Aero peek will not be properly detected)
- Wallpapers with sound are handled differently