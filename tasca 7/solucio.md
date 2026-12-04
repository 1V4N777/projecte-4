# Anàlisi i monitoratge del sistema Linux

## 1. Informació general de la màquina

En aquesta captura s'executa `sudo dmidecode -t system`. Aquesta ordre consulta les dades que proporciona el firmware del sistema i mostra informació de la virtualització. Aquí es pot comprovar que la màquina és virtualitzada per VirtualBox, que usa una arquitectura de 64 bits i que el sistema és un host Linux virtual. Aquesta comprovació és útil per saber en quin entorn s'està treballant i diferenciar una màquina física d'una màquina virtual.

![alt image](img/1.png)

## 2. Inventari de dispositius i hardware

Amb `sudo lshw -short` s'obté un resum de tots els components visibles del sistema. La sortida mostra els dispositius, les unitats de memòria i els seus tipus, com ara memòria RAM, processador, discos, controladores i dispositius d'entrada i xarxa. Aquesta informació permet fer una revisió ràpida del hardware detectat i confirmar les característiques bàsiques del sistema sense mostrar dades excessivament llargues.

![alt image](img/2.png)

## 3. Característiques del processador

La captura correspon a la consulta del processador mitjançant `lscpu`. El resultat indica que el model és un Intel Core Ultra 5 235 i que el sistema treballa amb una arquitectura de 64 bits. També es mostren el nombre de núvols, el tipus de virtualització i les memòries cau. Aquestes dades permeten entendre la capacitat de càlcul disponible i comprovar que el processador virtualitzat té suport per a les instruccions necessàries.

![alt image](img/3.png)

## 4. Monitoratge inicial amb Top

S'inicia el monitor de processos `top`, que mostra l'estat general del sistema en temps real. Les dades principals indiquen el temps actiu, el nombre de processos i l'ús de la CPU i de la memòria. Cada fila representa un procés i permet veure el usuari, el consum de CPU, la memòria utilitzada i el nom de l'ordre. En aquest moment la càrrega és baixa i la majoria de processos són processos del nucli o serveis del sistema.

![alt image](img/4.png)

## 5. Processos i serveis actius amb Htop

Aquesta captura mostra `htop`, una forma més visual d'examinar els processos. Aquí es poden veure les diferents àrees de CPU, l'ús de memòria i de swap, així com la xarxa i l'activitat de disc. També apareix una llista ordenada dels processos amb els seus comandaments. Destaquen processos de Webmin, systemd, networkd-dispatcher i múltiples processos pol·lit d'actualitzacions o de sistema.

![alt image](img/5.png)

## 6. Memòria RAM i memòria d'intercanvi disponible

S'utilitza `free -h` per mostrar la memòria física i la memòria swap en un format fàcil de llegir. Es pot observar la quantitat total, usada i disponible. Els valors indiquen que existeix una memòria suficient per al treball actual i que pràcticament no s'està utilitzant la partició de swap. Això és una senyal que el sistema no té ara mateix pressió de memòria.

![alt image](img/6.png)

## 7. Estat de la memòria dels processos amb VMSI

La captura correspon a l'ús de `vmstat 1 5`, que obté cinc mostra d'estat del sistema amb un interval d'un segon. En aquesta eina es pot observar el comportament de la memòria, les operacions d'intercanvi, les esperes d'E/S i l'activitat de CPU. Els valors gairebé nuls de swap i d'entrada-sortida indiquen que el sistema està en repòs i que no té una càrrega greu momentània.

![alt image](img/7.png)

## 8. Monitoratge avançat amb Btop

En aquesta imatge s'obre Btop, una eina gràfica per terminal que resumeix tota l'activitat del sistema. Es poden veure l'ús de CPU, de memòria i dels discos, així com una llista visual dels processos més actius i el trànsit de xarxa. Btop ajuda a identificar ràpidament possibles colls d'ampolla i facilita la comparació de l'activitat de diferents recursos al mateix temps.

![alt image](img/8.png)

## 9. Panell general de Webmin

La imatge mostra el tauler principal de Webmin, una interfície web per administrar Linux. Els gràfics indiquen un consum baix de CPU i virtual memory, mentre que la RAM i el disc local presenten un ús més gran. També apareix informació del sistema operatiu, la versió de Webmin, el temps en funcionament, el kernel i el nombre de processos actius. Aquest panell proporciona una visió global sense usar la línia d'ordres.

![alt image](img/9.png)

## 10. Consulta i revisió de les interfícies de xarxa

Mitjançant `ip addr` es mostra la configuració de les interfícies. La interfície lo és la loopback i opera amb l'adreça 127.0.0.1. La segona interfície, probablement enp0s3, té una adreça privada 192.168.56.255 i funciona amb un rang de xarxa local. També es poden observar les adreces IPv6 generades automàticament i l'estat actiu de les connexions.

![alt image](img/10.png)

## 11. Espai disponible i utilitzat en els sistemes de fitxers

La comanda `df -h` mostra l'espai disponible i utilitzat en totes les particions i muntatges. Es pot comprovar que el sistema principal /dev/sda2 ocupa aproximadament 50 % i disposa d'uns 6 GB lliures. Els altres muntatges són carpetes temporals o recursos virtuals, i molts tenen una utilització nul·la. Aquesta informació serveix per evitar que una partició s'ompli i provoqui errors.

![alt image](img/11.png)

## 12. Pes del directori /var/log

Mitjançant `sudo du -sh /var/log` es calcula l'ocupació total del directori que guarda els registres del sistema. El resultat és de 4364 K, és a dir, aproximadament 4,3 MB. Això indica que els logs no ocupen encara massa espai al disc i que la seva rotació i gestió actual són molt lleugeres.

![alt image](img/12.png)

## 13. Exploració visual de carpetes i ocupació

Aquesta captura mostra el programa `ncdu`, que permet navegar per les carpetes i veure quines ocupen més espai. La interfície ordena els directori i indica la mida que ocupa cadascun. D'aquesta manera és més fàcil trobar fitxers o carpetes grans i decidir si cal eliminar dades, comprimir-les o moure-les.

![alt image](img/13.png)

## 14. Activitat d'entrada i sortida de discos

La captura de `iotop -x z 1` mostra quins processos estan llegint o escrivint dades al disc i la seva velocitat. Durant la prova pràcticament no apareix activitat intensa: la majoria de processos tenen valors i/o bytes d'E/S molt baixos. Això confirma que el sistema no està patint ara una càrrega greu del disc.

![alt image](img/14.png)

## 15. Repetició de l'anàlisi de memòria i CPU

Aquí es torna a executar `vmstat 1 5` per repetir l'observació del sistema en cinc intervals consecutius. Aquesta mesura permet comparar l'estat inicial i comprovar si hi ha canvis en l'ús de memòria, E/S i CPU. Els resultats continuen sent estables i gairebé sense processos bloqueats o activitat d'intercanvi.

![alt image](img/15.png)

## 16. Revisió dels serveis i sockets actius

Mitjançant una ordre de l'`ss` es comprova quins serveis estan escoltant connexions i quins sockets estan connectats. Es poden veure ports locals i processos associats, inclosos ssh, webmin i diversos serveis de systemd. Aquesta revisió és útil per confirmar quins serveis estan realment exposats i investigar possibles connexions no esperades.

![alt image](img/16.png)

## 17. Inicis i aturades del servei SSH

Aquest registre mostra l'arrencada i aturada del servidor SSH, juntament amb les sessions obertes i tancades. També apareixen accessos reeixits i refusats des de l'equip Windows i altres ordinadors de la xarxa. El registre deixa constància de les IP, els ports i les vegades que el servei s'ha iniciat o reiniciat.

![alt image](img/17.png)

## 18. Consultes al journal amb missatges reals

S'ha utilitzat `sudo journalctl -f` per seguir els missatges del sistema en temps real i `sudo journalctl -f` no just un fitxer. Les entrades mostren sessions PAM, ordres executades com sudo i els registres generats pel servei i els processos. Aquesta monitorització permet detectar al moment accessos, ordres i canvis d'estat del sistema.

![alt image](img/18.png)

## 19. Registre del kernel i errors detectats

Aquesta captura mostra el log del kernel amb diferents avisos i errors. Es poden observar missatges relacionats amb VMX, el buffer de memòria, el procés d'arrencada i la targeta gràfica. Els missatges indiquen que el kernel no pot usar totes les funcions d'acceleració virtual o que una configuració no és compatible amb l'entorn. Són avisos, no necessàriament una indisponibilitat completa del sistema.

![alt image](img/19.png)

## 20. Visor de journal des de Webmin

Aquesta imatge mostra el visor de registres integrat a Webmin. Permet filtrar els últims missatges i les entrades relacionades amb PAM, systemd i serveis del sistema. Els registres inclouen inici de serveis, sessions obertes i tancades i execucions d'ordres. La funcionalitat és útil per revisar l'activitat sense haver d'introduir les ordres directament al terminal.

![alt image](img/20.png)

## 21. Anàlisi dels intents de connexió fallits

Amb `sudo journalctl -u ssh -n 30` i posteriorment `grep` es filtren els últims intents fallits d'autenticació SSH. Els missatges indiquen contrasenyes incorrectes, usuaris inexistents i accessos des de diverses adreces IP. Aquest procés permet detectar possibles intents de força bruta i investigar quin equip intenta accedir al servidor.

![alt image](img/21.png)

## 22. Connexió des de Windows i control d'accés

En aquesta captura es mostra un intent de connexió SSH des de PowerShell de Windows. El servidor mostra un missatge de permission denied, fet que indica que la contrasenya o les credencials no són vàlides. Aquest resultat demostra que el servidor SSH està actiu i que controla l'accés abans de permetre l'obertura de la sessió remota.

![alt image](img/22.png)

## 23. Edició de la tasca programada amb Cron

Aquí s'obre el fitxer de Cron amb `nano /tmp/crontab.../crontab`. L'arxiu conté les explicacions sobre la sintaxi de la tasca i els camps minut, hora, dia, mes i dia de la setmana. Es descriu com escriure una línia amb una ordre i com les actualitzacions se solen enviar per correu. L'objectiu és preparar una tasca automàtica sense haver-la d'executar manualment.

![alt image](img/23.png)

## 24. Comprovació del servei Cron

Mitjançant `sudo systemctl status cron` es comprova que el servei Cron està carregat i actiu. La sortida indica que és un dimoni regular que executa tasques programades i que funciona sense haver-se deixat de carregar. Aquest estat confirma que el sistema és capaç d'executar ordres automàtiques al termini configurat.

![alt image](img/24.png)

## 25. Configuració i prova del registre d'actualitzacions

L'última captura mostra l'edició del crontab i la revisió del registre `/var/log/apt/history.log`. Aquesta prova confirma que les actualitzacions automàtiques i les ordres apt han eliminat paquets i han actualitzat el sistema. També permet veure les dates d'inici i fi i les actualitzacions de paquets com udé AMD64 i llibres del sistema. El registre serveix per auditar exactament què ha passat i quan.

![alt image](img/25.png)

