### What is Git LFS
`git lfs` (Large File System) is a software package which:
- Allows you to push large files into a `git` repository
- Adds the option to lock the editing of binary assets
- Saves `pointers` to files in the `git` history rather than multiple instances of the file

### Installation and Initialization
To install `git lfs`
1. Go to the [website](https://git-lfs.com/) and click `download`
2. Open a `git bash` terminal and run the following command: `git lfs install`

### Adding File Types to Track
To see what files are currently able to be managed through `git lfs`, open the `.gitattributes`. There you will see all of the file extensions being managed. Any asset of that extension will automatically be handled via `git lfs` and will require no input from the user to be managed properly. 

To add a new extension to track, on your branch run the command `git lfs track "*.png"` (replace `png` with whatever extension you are intending to track). Note that `git lfs` is for tracking binary files which `git` cannot resolve conflicts between (think images, video, and 3D assets). We will NEVER want `git lfs` to track the following file extensions:
- `.txt`
- `.md`
- `.gd`

### Using the Asset Lock
TODO