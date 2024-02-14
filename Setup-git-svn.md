Questa repository è stata creata utilizzando [[git-svn|https://git-scm.com/docs/git-svn]].

Clonare questa repository non permette di interagire direttamente con il server svn del progetto GAzie.

Chi volesse ricreare un ambiente git-svn completo e indipendente può procedere così:

1. clonare il progetto dal primo commit al cambio di layout
```
git svn clone -r 1:1329 https://svn.code.sf.net/p/gazie/code/ gazie

```
2. editare il file *.git/config* in modo da riflettere il cambio di layout (commit [[1330|https://sourceforge.net/p/gazie/code/1330]]):
```
[svn-remote "svn"]
        url = https://svn.code.sf.net/p/gazie/code
        fetch = trunk:refs/remotes/git-svn
        branches = branches/*:refs/remotes/branches/*
```
3. recuperare il resto della history:
```
git svn fetch -r 1330:HEAD
git merge --ff-only git-svn
```

Citando la guida di git-svn:

> For the sake of simplicity and interoperating with Subversion, it is recommended that all git svn users clone, fetch and dcommit directly from the SVN server, and avoid all git clone/pull/merge/push operations between Git repositories and branches. The recommended method of exchanging code between Git branches and users is git format-patch and git am, or just 'dcommit’ing to the SVN repository.