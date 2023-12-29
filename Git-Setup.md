### Installing Git
To make use of a GitHub repo, you must first have the `Git` installed. The Windows installation page for `Git` can be found [here](https://git-scm.com/download/win). NOTE:
- The default install location is fine
- Using `GitBash` as your `Git` terminal is preferred

### Setting up your profile
Once you have `Git` installed, you will want to update your profile. First, open a GitBash terminal and set your name by running the following command: 

`git config --global user.name "your-github-username-here"` 

Then set your email address with the following: 

`git config --global user.email "your-github-email@here.com"`

### Adding SSH keys
In order to clone the repo, you will need to setup your SSH keys. In order to generate a key, run the following command in your GitBash terminal:

`ssh-keygen -t ed25519 -C "your-github-email@here.com"`

You will be prompted to enter a name and passphrase. Simply hit enter without typing anything. This will then generate an SSH key using the `ed25519` protocol. To copy the key onto your clipboard, run the following command:

`clip < ~/.ssh/id_ed25519.pub`

Once this is done, navigate to your GitHub profile. Under settings, select SSH keys. Select the option to add a new key, and past your key into the box. Do not change anything about what was pasted. Add a meaningful name to your key.

### Cloning the repo
Navigate to whichever location you want the repository stored in (e.g. Desktop). Open a GitBash terminal in this location and run the following:

`git clone git@github.com:Ryanthescion/JfaRmPG.git "WhateverYouWantToNameTheFolder"`
