### To copy one file using ssh:
#### To copy a file from B to A while logged into B:

`scp /path/to/file username@a:/path/to/destination`
#### To copy a file from B to A while logged into A:

`scp username@b:/path/to/file /path/to/destination`

### To open WLS2 linux root
with a WSL2 running press Press Win+R 3. Type `\\wsl$`
this will show you the virtual machine net.

### Syncronize excluding hidden files and folders
`rsync -aP --exclude=".*" --exclude="_Projects" ./FGM carlos@thor4:/home/carlos/Adina_RD/Adina/sysXX/`