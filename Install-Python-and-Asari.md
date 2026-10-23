# On MS Windows


***

## On MacOS (no need of administrative privilege)



This was done on my institutional Mac Monterey M1 computer.

## Open Terminal and Type python3 

If Python3 is not install, this triggers XCode download and install. If not trigger, install XCode on your own.

## After Python3 is installed, update pip3. 
All packages below will be in user directory not systems directory.
```
$ pip3 install --upgrade pip
Defaulting to user installation because normal site-packages is not writeable
Collecting pip
  Downloading pip-22.1.2-py3-none-any.whl (2.1 MB)
     |████████████████████████████████| 2.1 MB 17.7 MB/s 
Installing collected packages: pip
  WARNING: The scripts pip, pip3, pip3.10 and pip3.8 are installed in '/Users/lish/Library/Python/3.8/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed pip-22.1.2
```

## Install asari
This will require some common Python data science packages, which are installed automatically.

```
$ pip3 install --upgrade numpy
$ pip3 install --upgrade asari-metabolomics
```

## Add asari to command line path. 
Replace the location with yours, which is something like "/Users/shuzhao/Library/Python/3.8/bin". Replace `.bash_profile` with `.zshrc` for zsh shell profile.
```
$ echo $PATH
/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
$ echo 'export PATH=/Users/shuzhao/Library/Python/3.8/bin:$PATH' >> .bash_profile
```
### Restart terminal
```
$ echo $PATH
/Users/shuzhao/Library/Python/3.8/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```
Now the user directory is in bash path.

## try asari

```
$ asari --version


~~~~~~~ Hello from Asari (1.9.2) ~~~~~~~~~

1.9.2
```

***

## On Linux


