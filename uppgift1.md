
Jag började med att klona tidigare vm jag haft och sedan göra den svag efter instruktioner för hur man lägger upp ett NFS.
Då jag haft tekniska problem så körde jag utan GUI, tog reda på ip-adressen och la till den i min värddator så att jag kunde ssha in till den.
Jag fortsatta att använda VBoxManager och klonade min NFSserver-maskin till två ytterligare vm som jag döpte till Client1 & Client2
Sedan la jag till möjligheten att ssh:a in i alla tre vm via min värddator.

Därefter installerade jag NFS-utils, skapade share folder i alla tre vm (mount i klienterna) och la till klienternas ip adresser i serverns exports-fil.  Jag la även ett undantag i firewall så att den skulle tillåta nfs-kommunikationen datorerna emellan.

<img width="1011" height="493" alt="Screenshot 2026-12-16 150256" src="https://github.com/user-attachments/assets/a5aeaf61-4948-4b7f-8c23-d3d87ebac14e" />

<img width="1193" height="467" alt="Screenshot 2026-12-16 151924" src="https://github.com/user-attachments/assets/49be18d2-6684-4a92-bd48-a088b96cb6b7" />

<img width="712" height="129" alt="Screenshot 2026-12-17 085215" src="https://github.com/user-attachments/assets/95ee098a-b1d0-4da4-bf11-cf2aaa790287" />

<img width="707" height="489" alt="Screenshot 2026-12-17 090606" src="https://github.com/user-attachments/assets/09195e6b-03e5-4b7b-b19c-c273b736caac" />

<img width="713" height="278" alt="Screenshot 2026-12-17 091300" src="https://github.com/user-attachments/assets/4c88f407-7b6c-44a4-83fd-1b5ee54569a4" />

<img width="1715" height="243" alt="Screenshot 2026-12-17 103310" src="https://github.com/user-attachments/assets/38628d96-e5fd-4488-9756-ce62b73e8403" />
