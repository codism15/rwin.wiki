If you set your cmd to run C:\rwin\autoexec.bat, the cd command will be enhanced to have the following features:

  cd -: return to the last directory

  cd ~: change current directory to home directory

  cd keeps track of all directories you have changed into so the historic information can be used later. The following are some examples on my machine (assuming current dir is at C:\):

  `cd etc`

Three dirs are listed for me to choose:

  0 - C:\Windows\System32\drivers\etc 
  1 - C:\cygwin\etc 
  2 - C:\cygwin\etc\alternatives 

If 0 is selected, the current directory will be set to C:\Windows\System32\drivers\etc accordingly. 

  `cd app tools`

  The current directory is set to C:\Program Files (x86)\Google\google_appengine\tools

The historic information is stored at %USERPROFILE%\cdhist.txt. It is a text file. You can edit it or delete it if there was a privacy concern during the last session.