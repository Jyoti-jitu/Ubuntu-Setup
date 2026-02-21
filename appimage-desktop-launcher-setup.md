# Requestly Desktop App Setup (Ubuntu)

This guide explains how to make the Requestly AppImage appear in the
Ubuntu application menu and launch like a normal installed app.

------------------------------------------------------------------------

## Step 1 --- Ensure AppImage is in a permanent location

Move it to your local bin folder:

``` bash
mkdir -p ~/.local/bin
mv ~/Downloads/Requestly-26.2.20.AppImage ~/.local/bin/requestly.AppImage
chmod +x ~/.local/bin/requestly.AppImage
```

------------------------------------------------------------------------

## Step 2 --- Create a Desktop Launcher

Create the launcher file:

``` bash
nano ~/.local/share/applications/requestly.desktop
```

Paste the following:

``` ini
[Desktop Entry]
Name=Requestly
Exec=/home/jitu/.local/bin/requestly.AppImage --no-sandbox
Type=Application
Categories=Development;
Terminal=false
```

Save the file: - Press CTRL+O - Press Enter - Press CTRL+X

------------------------------------------------------------------------

## Step 3 --- Make Launcher Executable

``` bash
chmod +x ~/.local/share/applications/requestly.desktop
```

------------------------------------------------------------------------

## Step 4 --- Refresh the App Menu

``` bash
update-desktop-database ~/.local/share/applications
```

If the app does not appear immediately, log out and log back in.

------------------------------------------------------------------------

## Done 🎉

Now press the Super (Windows) key, search Requestly, and launch it like
a normal application.
