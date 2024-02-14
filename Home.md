Benvenuti nella Wiki.

Questa repository è un mirror di convenienza della repository centrale di GAzie.

L'aggiornamento è gestito con git-svn in questa maniera:

```
git svn fetch
git merge --ff-only git-svn
git push codeberg master
```

Il branch master rispecchia la history lineare dell'upstream. Altri eventuali branch contengono invece linee di sviluppo locali.

Chi ha privilegi di commit sul repository centrale di GAzie e desidera lavorare con git può riprodurre il setup [[descritto qui|Setup git-svn]].

