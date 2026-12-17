
Då jag redan hade Vagrant och Visual Studio installerade så utgick jag från
vagrant-lektionen och med den som mall så skrev jag en ny vagrantfil där jag bad den skapa tre vms.
Länk till en spegling av en oracle-maskin, en vmbox, återanvände jag, och Oracle Virtual Box definierades återigen som "provider"  
en som heter uppg2nfsserv, en som heter uppg2client1 och en som heter uppg2client2
jag tilldelade dessa tre olika ip-adresser 

vagrant up funkade inte först, så jag fick göra sedvanlig felsökning, bolla med ai, filen låg i fel folder, blev sedan korrumperad med rader som försvann o.s.v. så jag fick jag fick skriva om den, validera och sedan spinna upp igen med vagrant up och då fungerade det till slut. Jag hade en del problem med att spinna upp alla tre på samma gång, då programmet hängde sig/tajmade ut, så jag fick spinna upp klienterna var för sig. Namnet jag hade gett de tre olika vms:en  blev likaså missledande då jag räkade få vagrantfilen att fungera i Linux1-katalogen och detta kom med som ett prefix på vms:en. Nå'ja.

<img width="1261" height="926" alt="Screenshot 2026-12-17 115107" src="https://github.com/user-attachments/assets/1724dca9-2944-41ce-adec-c6d5e751f548" />

<img width="1254" height="917" alt="Screenshot 2026-12-17 123159" src="https://github.com/user-attachments/assets/aca6d8ea-bff8-46aa-9aa0-32d4998e0aad" />

<img width="1173" height="681" alt="Screenshot 2026-12-17 135135" src="https://github.com/user-attachments/assets/e9b22f27-7091-4ada-ab36-04f81fef4a5d" />
