# GitHub

## Configuration - Git config

The git config command is a convenience function that is used to set Git configuration values on a global or local project level. 

### git config levels and files

* Local
By default, git config will write to a local level if no configuration option is passed. Local level configuration is applied to the context repository git config gets invoked in. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config.

* Global
Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. ~ /.gitconfig on unix systems and C:\Users\\.gitconfig on windows

* System
System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos. The system level configuration file lives in a gitconfig file off the system root path.

Note - Thus the order of priority for configuration levels is: local, global, system.

## Writing a value in config file

command - git config --global user.email "your_email@example.com"

This example writes the value your_email@example.com to the configuration name user.email. It uses the --global flag so this value is set for the current operating system user.

* To configure which editor should be used by git

command - git config --global core.editor "atom --wait"

* To change the merge conflicts viewers (Merge conflicts Tools)

command - git config --global merge.tool kdiff3

