The application has a rather minimal amount of UI elements, therefore every possible action has a shortcut.

## Navigation

Navigation is done via the arrow keys, the `Left` and `Right` arrow keys are for leaving the current folder and entering the selected folder. The `Up` and `Down` arrow keys are for adjusting the selection.

Alternatively to using the `Left` and `Right` keys for leaving and entering folders, you can also use `Backspace` or `Mouse Button 4` for leaving and `Double Left Click`, `Spacebar` or `Enter` for entering a folder.

Additional to moving the selection manually, you can also search for a name. There are two different name search behaviours. The first one activates as soon as you start typing and doesn't support whitespace characters and such. The second on is the original search feature of the `TreeView` component in GTK, you can activate it via `<Ctrl>F`.

## Creating files and folders

There is only one shortcut for creating files and folders, that is `<Ctrl>W`, which stands for `Write`.

In order to create a new file, simply hit `<Ctrl>W`, type your desired name and hit `Enter`. If you wanna create a folder instead, simply put a `/` in the end of your filename. The desired filename can also contain parent folders, if some of them do not exist, they'll automatically be created for you.

## Deleting files

Deleting files is done via the `Delete` key. By default this moves the files into the systems trashbin. In case you wish to permanently delete a file, hit `<Ctrl>Delete`. **WARNING: Currently, there are no security question whatsoever, so use the unsafe delete with caution.**

## Moving files

You can move a file or folder by hitting `<Ctrl>M`. If you preprend a `/` in the beginning of the new path, it will be an absolute path, otherwise the path will be relative. In case that any folders do not exist, they will automatically be created.

## Linking files

TODO

## File panes

Since Organiza is a multi-pane filebrowser, you can create as many file panes as you want to. Simply hit `<Ctrl><Shift>N` to create a new filepane. If you want the new filepane to have the same directory as the previous one, use `<Ctrl><Shift><Alt>N` instead.

If you want to delete your currently focused filepane, hit `<Ctrl><Shift>D`.

## The terminal

At the bottom of the application, there is a terminal, you can use it for whatever you want. You can synchronize the working directory of your currently focused filepane with the terminals workingdirectoy by hitting `<Ctrl>S` followed by `Enter`, which stands for `Synchronize`.

Like in most terminals, you can use `<Ctrl><Shift>C` for copying and `<Ctrl><Shift>V` for pasting.