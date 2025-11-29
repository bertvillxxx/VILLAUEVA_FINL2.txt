# VILLAUEVA_FINL2.txt

Microsoft Windows [Version 10.0.26200.7171]
(c) Microsoft Corporation. All rights reserved.

C:\Windows\System32>cd %USERPROFILE%\Desktop

C:\Users\Admin\Desktop>mkdir "System Files"

C:\Users\Admin\Desktop>mkdir "Program Files"

C:\Users\Admin\Desktop>echo SYSTEM FILE CONTENT > "System Files\sys.txt"

C:\Users\Admin\Desktop>echo PROGRAM FILE CONTENT > "Program Files\prog.txt"

C:\Users\Admin\Desktop>icacls "System Files"
System Files BUILTIN\Users:(I)(OI)(CI)(M)
             NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
             BUILTIN\Administrators:(I)(OI)(CI)(F)
             DCP23TEC-44102\Admin:(I)(OI)(CI)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "Program Files"
Program Files BUILTIN\Users:(I)(OI)(CI)(M)
              NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
              BUILTIN\Administrators:(I)(OI)(CI)(F)
              DCP23TEC-44102\Admin:(I)(OI)(CI)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "System Files\sys.txt"
System Files\sys.txt BUILTIN\Users:(I)(M)
                     NT AUTHORITY\SYSTEM:(I)(F)
                     BUILTIN\Administrators:(I)(F)
                     DCP23TEC-44102\Admin:(I)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "Program Files\prog.txt"
Program Files\prog.txt BUILTIN\Users:(I)(M)
                       NT AUTHORITY\SYSTEM:(I)(F)
                       BUILTIN\Administrators:(I)(F)
                       DCP23TEC-44102\Admin:(I)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "System Files" /grant DesktopUser:(F,M,WDAC)
DesktopUser: No mapping between account names and security IDs was done.
Successfully processed 0 files; Failed processing 1 files

C:\Users\Admin\Desktop>icacls "Program Files" /grant DesktopUser:(F,M,WDAC)
DesktopUser: No mapping between account names and security IDs was done.
Successfully processed 0 files; Failed processing 1 files

C:\Users\Admin\Desktop>icacls "System Files\sys.txt" /deny DesktopUser:(D,WDAC)
DesktopUser: No mapping between account names and security IDs was done.
Successfully processed 0 files; Failed processing 1 files

C:\Users\Admin\Desktop>icacls "System Files" /grant DesktopUser:(F,M,WDAC)
DesktopUser: No mapping between account names and security IDs was done.
Successfully processed 0 files; Failed processing 1 files

C:\Users\Admin\Desktop>net user DesktopUser /add
The command completed successfully.


C:\Users\Admin\Desktop>net user

User accounts for \\DCP23TEC-44102

-------------------------------------------------------------------------------
Admin                    Administrator            DefaultAccount
DesktopUser              Guest                    Student
Teacher                  WDAGUtilityAccount
The command completed successfully.


C:\Users\Admin\Desktop>icacls "System Files" /grant DesktopUser:(F,M,WDAC)
processed file: System Files
Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "Program Files" /grant DesktopUser:(F,M,WDAC)
processed file: Program Files
Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "System Files\sys.txt" /deny DesktopUser:(D,WDAC)
processed file: System Files\sys.txt
Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "Program Files\prog.txt" /deny DesktopUser:(D,WDAC)
processed file: Program Files\prog.txt
Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "System Files" "Program Files" "System Files\sys.txt" "Program Files\prog.txt"
Invalid parameter "Program Files"

C:\Users\Admin\Desktop>icacls "System Files" Program Files" "System Files\sys.txt" "Program Files\prog.txt"
Invalid parameter "Program"

C:\Users\Admin\Desktop>icacls "System Files" "Program Files" "System Files\sys.txt" "Program Files\prog.txt"
Invalid parameter "Program Files"

C:\Users\Admin\Desktop>icacls "System Files"
System Files DCP23TEC-44102\DesktopUser:(F)
             BUILTIN\Users:(I)(OI)(CI)(M)
             NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
             BUILTIN\Administrators:(I)(OI)(CI)(F)
             DCP23TEC-44102\Admin:(I)(OI)(CI)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "Program Files"
Program Files DCP23TEC-44102\DesktopUser:(F)
              BUILTIN\Users:(I)(OI)(CI)(M)
              NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
              BUILTIN\Administrators:(I)(OI)(CI)(F)
              DCP23TEC-44102\Admin:(I)(OI)(CI)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "System Files\sys.txt"
System Files\sys.txt DCP23TEC-44102\DesktopUser:(DENY)(D,WDAC)
                     BUILTIN\Users:(I)(M)
                     NT AUTHORITY\SYSTEM:(I)(F)
                     BUILTIN\Administrators:(I)(F)
                     DCP23TEC-44102\Admin:(I)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>icacls "Program Files\prog.txt"
Program Files\prog.txt DCP23TEC-44102\DesktopUser:(DENY)(D,WDAC)
                       BUILTIN\Users:(I)(M)
                       NT AUTHORITY\SYSTEM:(I)(F)
                       BUILTIN\Administrators:(I)(F)
                       DCP23TEC-44102\Admin:(I)(F)

Successfully processed 1 files; Failed processing 0 files

C:\Users\Admin\Desktop>rmdir "Program Files"
The directory is not empty.

C:\Users\Admin\Desktop>del "System Files\sys.txt"

C:\Users\Admin\Desktop>icacls "%USERPROFILE%\Desktop" /grant DesktopUser1:(OI)(CI)(F)
DesktopUser1: No mapping between account names and security IDs was done.
Successfully processed 0 files; Failed processing 1 files

C:\Users\Admin\Desktop>icacls "%USERPROFILE%\Admin" /grant DesktopUser1:(OI)(CI)(F)
DesktopUser1: No mapping between account names and security IDs was done.
Successfully processed 0 files; Failed processing 1 files

C:\Users\Admin\Desktop>
