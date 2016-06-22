There are two ways to do it, 

***

1, find related keybind for these default operations in Atom, and set it in the keymap.cson file to override the settings the of vim-mode, I don't want to spend time to find the correct keymap, so, I choose following solution

***

2, open the setting panel, by select the menu item file->settings(or shortcut keys bind Ctrl+,),and click the '+install' on the left column of this panel, then find the vim-mode package which you have installed.
click settings to enter into the settings panel of vim-mode package, then click the 'View Code' button to open all source code of vim-mode package, in the left-column of the source code dialog, you can find the file vim-mode.cson under the keymaps folder, open the file vim-mode.cson, and comment all lines which which there is 'ctrl-a','ctrl-s','ctrl-v','ctrl-x' in it, for following lines, you may need to comment both of them, otherwise, you will get an error tip when you start Atom with the message 'invalid settings...' something like that.

```
# '.platform-darwin atom-text-editor.vim-mode:not(.normal-mode)':
  # 'ctrl-c': 'vim-mode:activate-normal-mode'
```



