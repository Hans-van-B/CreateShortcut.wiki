CreateShortcut is a command line tool that can create windows shortcuts.
It is intended to be used in silent installation scripts.

See the command-line help for more:
  cmd /k CreateShortcut.exe N=<Name> E=<ExecutablePath> L=<ShortCutLocation> S=<Subdirectory>
  Where the shortcut location can be defined as:
    N=    is the name of the shortcut
    E=    is the path to the executable (or directory etc.)
    L=CDT is the common desktop    | C:\Users\Public\Desktop
    L=CSM is the common start menu | C:\ProgramData\Microsoft\Windows\Start Menu
    L=CSU is the common startup    | C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
    L=DTD is the desktop directory | C:\Users\<user>\Desktop
    L=DT  is the desktop           | C:\Users\<user>\Desktop
    L=SM  is Start Menu            | C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu
    L=SU  is the startup           | C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup

    L=CSMP is the common start menu| C:\ProgramData\Microsoft\Windows\Start Menu\Programs
    L=SMP  is Start Menu + Programs| C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs
    L=C:\User\Etc                  | User specified location

    A=    Set the arguments list                                    (Optional)
    D=    Set the icon description or Comment field                 (Optional)
    I=    Set the iconlocation                                      (Optional)
          If none is specified then it will be set to the exe location
    K=    Set the shortcut key (ALT+T)                              (Optional)
    S=    Can be used to specify a subdirectory inside the location (Optional)
    W=    Set the working directory                                 (Optional)

  Switches:
    -c = Create target directory if required
    -d = Dryrun
    -h, --help, /h, /? = Display this Help text
    -s   = Silent
    -t   = Translate the location
    -v   = Verbose
    --vv = Verbose more
    --ws=min    = Windows style minimized
    --wd=<Path> = Set Working Directory (Obsolete)

  Examples:
    Display Help:
      >CreateShortcut.exe -h

    Dryrun
      >CreateShortcut -d N=RegEdit E=C:\Windows\regedit.exe L=CSU
      >CreateShortcut -d N=RegEdit E=C:\Windows\regedit.exe L=CSU S=Regedit
