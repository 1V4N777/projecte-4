# Guia de Cockpit

En aquesta pràctica s'instal·la Cockpit en un servidor Ubuntu i s'utilitza la seva interfície web per consultar l'estat del sistema i gestionar alguns serveis i comptes.

**1. Actualització del sistema**

S'executen `sudo apt update` i `sudo apt upgrade -y` per actualitzar la informació dels paquets i aplicar les actualitzacions disponibles. La sortida indica que no hi havia paquets pendents d'actualitzar.

![](img/1cockpit.png)

**2. Instal·lació de Cockpit**

S'executa `sudo apt install cockpit -y`. APT prepara la instal·lació de Cockpit i dels components necessaris, com ara `cockpit-bridge` i `cockpit-system`.

![](img/2cockpit.png)

**3. Comprovació del servei**

Amb `sudo systemctl status cockpit.socket` es comprova que el socket de Cockpit està carregat, habilitat i actiu. També s'hi veu que escolta al port 9090, que és el port utilitzat per accedir a la interfície web.

![](img/3cockpit.png)

**4. Consulta de les adreces IP**

L'ordre `ip a` mostra les interfícies de xarxa i les seves adreces. En aquesta captura, la interfície `enp0s8` té l'adreça `192.168.56.103`, que permet identificar una de les adreces del servidor.

![](img/4cockpit.png)

**5. Inici de sessió**

S'obre la pàgina d'accés de Cockpit per al servidor `sergi`. S'hi introdueixen les credencials d'un usuari del servidor per entrar al panell d'administració.

![](img/5cockpit.png)

**6. Resum de l'estat del servidor**

La vista general confirma que Cockpit ha iniciat sessió i mostra informació del sistema, l'ús de la CPU i la memòria, l'estat de les actualitzacions i opcions com l'emmagatzematge, la xarxa i els comptes.

![](img/6cockpit.png)

**7. Revisió dels registres**

S'obre la secció de registres amb un filtre per mostrar errors i avisos. Hi apareixen missatges de `chronyd` perquè no es pot connectar als servidors NTP i avisos del controlador gràfic virtual `vmwgfx`. La captura mostra aquests missatges, però no indica que s'hagin corregit.

![](img/7cockpit.png)

**8. Consulta de l'emmagatzematge**

La pantalla mostra els discos i les particions del servidor. S'hi veu el disc virtual de 26,8 GB, la partició `/boot` i una partició identificada com a volum físic LVM.

![](img/8cockpit.png)

**9. Consulta de la xarxa**

La secció de xarxa mostra gràfics del trànsit i les interfícies no gestionades. En la captura, `enp0s3` té l'adreça `10.0.2.15`; també s'hi ofereixen opcions per afegir interfícies de xarxa.

![](img/9cockpit.png)

**10. Llista de serveis**

Es consulta la llista de serveis del sistema i el seu estat. Per exemple, `apparmor` apareix en execució i habilitat, mentre que alguns altres serveis no s'estan executant.

![](img/10cockpit.png)

**11. Consulta dels comptes**

La secció de comptes mostra els usuaris existents, els seus identificadors i els grups als quals pertanyen. Des d'aquesta pantalla també es pot iniciar la creació d'un compte nou.

![](img/11cockpit.png)

**12. Formulari per crear un usuari**

S'omple el formulari per crear l'usuari `prova`, amb el directori personal `/home/prova`, l'intèrpret `/bin/sh` i l'UID 1006. Cockpit mostra que la contrasenya introduïda és feble; la captura mostra el formulari, però no confirma que el compte s'hagi desat.

![](img/12cockpit.png)

**13. Comprovació d'actualitzacions**

S'obre l'eina d'actualitzacions de programari. En el moment de la captura, Cockpit està comprovant l'estat del programari i actualitzant la informació dels paquets; encara no s'hi mostra el resultat de la comprovació.

![](img/13cockpit.png)

**14. Estat del servei SSH**

Es filtra la llista de serveis per `ssh.service`. El resultat mostra que el servidor OpenSSH està en execució i habilitat per iniciar-se automàticament.

![](img/14cockpit.png)