## Some hints

### Update your local repository
Also, keep your local changes and commits
```
git pull --rebase
```


### Original binaries

They are required to build the initial version.

The files `spf4orig` (to build on Linux, i386), `jpf375c.exe` (to build on Windows) — see at [spf4-cvs-archive release](https://github.com/rufig/spf4-cvs-archive/releases/tag/v1.0).

### Building from the sources

If you keep the files in your working directory in LF line-breaks, to build on Windows set `UNIX-LINES` in the host file system:
```
jpf375c.exe UNIX-LINES src\spf.f
```
