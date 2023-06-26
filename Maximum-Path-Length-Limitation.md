Nos encontramos con un problema en Windows 10 Enterprise acerca del limite de lenght sobre el SO. El error no permitia escribir una lengh larga para el Programa desarrollado a lo cual tuvimos que modificar el Regedit:

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem]
"LongPathsEnabled"=dword:00000001

Path

Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled

Vinculo 

[LongPaths](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=registry#enable-long-paths-in-windows-10-version-1607-and-later)