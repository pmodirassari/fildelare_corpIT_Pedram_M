Jag började med att klona tidigare vm jag haft och sedan göra den svag efter instruktioner för hur man lägger upp ett NFS.
Då jag haft tekniska problem så körde jag utan GUI, tog reda på ip-adressen och la till den i min värddator så att jag kunde ssha in till den.
Jag fortsatta att använda VBoxManager och klonade min NFSserver-maskin till två ytterligare vm som jag döpte till Client1 & Client2
Sedan la jag till möjligheten att ssh:a in i alla tre vm via min värddator.

Därefter installerade jag NFS-utils, skapade share folder i alla tre vm (mount i klienterna) och la till klienternas ip adresser i serverns exports-fil.  Jag la även ett undantag i firewall så att den skulle tillåta nfs-kommunikationen datorerna emellan.




