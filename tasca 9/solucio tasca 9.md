# Pràctica 9: servidor DNS amb BIND

## 1. Objectiu i configuració inicial

En aquesta pràctica configurem un servidor DNS autoritari amb **BIND 9** per al domini privat `ivan.local`. El servidor tindrà l'adreça IP `192.168.4.8` i serà responsable de resoldre noms dins de la xarxa local, tant en sentit directe (nom → IP) com en sentit invers (IP → nom). També configurarem un encaminador o encaminador DNS i comprovarem consultes internes i externes.

> **Entorn de proves:** servidor Ubuntu en VirtualBox, xarxa `192.168.4.0/24`, servidor DNS `192.168.4.8` i equip client `192.168.4.108`.

## Pas 1 — Revisió de la configuració Netplan del servidor

Abans d'iniciar els serveis s'ha comprovat el fitxer `/etc/netplan/00-installer-config.yaml`. Aquesta configuració assigna una IP estàtica al servidor i deixa `192.168.4.254` com a porta d'enllaç. La interfície utilitza DHCP desactivat i DNS configurat amb `8.8.8.8`.

![Configuració Netplan del servidor](img/1.png)

## Pas 2 — Verificació del contingut de Netplan

Es torna a mostrar el mateix fitxer de configuració amb `cat` per confirmar que no hi ha errors de sintaxi ni opcions conflictius abans d'aplicar-ne els canvis. En aquesta configuració:

- `192.168.4.8/24` és la IP fixa del servidor DNS.
- `192.168.4.254` és la porta d'enllaç predeterminada.
- `8.8.8.8` és el servidor DNS públic utilitzat temporalment per les proves externes.
- `dhcp4: false` indica que no s'ha d'obtenir una IP per DHCP.

![Verificació de 00-installer-config.yaml](img/2.png)

## Pas 3 — Configuració manual de la xarxa al client

Aquesta imatge mostra la finestra de xarxa d'Ubuntu configurada manualment. S'ha assignat al client la IP `192.168.4.108`, la màscara `255.255.255.0` i la porta d'enllaç `192.168.4.254`. El camp DNS apunta a `192.168.4.8`, és a dir, al servidor BIND que acabem de crear.

Això obliga el client a enviar les consultes DNS primer al nostre servidor local, en lloc d'utilitzar directament un resolutor públic.

![Configuració IPv4 manual del client](img/3.png)

## Pas 4 — Configuració global de BIND

S'ha editat `/etc/bind/named.conf.options`, el fitxer encarregat de les opcions globals del servidor. Aquest fitxer estableix:

- La recursió DNS està permesa per als clients configurats.
- Les consultes s'escolten exclusivament o principalment sobre `192.168.4.8` i IPv4.
- Les transferències de zona estan desactivades per defecte.
- Els reenviadors són `8.8.8.8` i `8.8.4.4`; BIND els utilitza quan el nom no pertany a la zona local.

Amb aquesta configuració, BIND pot actuar simultàniament com a servidor autoritari per a `ivan.local` i com a reenviador/resolutor cap a Internet.

![Opcions globals i reenviadors de BIND](img/4.png)

## Pas 5 — Validació i arrencada del servei BIND

Després de modificar la configuració s'executa `named-checkconf`. Si no mostra cap error, la sintaxi global és vàlida i es pot reiniciar el servei:

```sh
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
```

La sortida mostra que `named.service` està actiu i executant-se amb la versió 9.18. Els missatges inicials sobre `resolving './IN/DNSKEY'` i els reenviadors indiquen que el servidor està intentant contactar servidors externs i carregar els DNSSEC corresponents.

![Validació, reinici i estat del servei named](img/5.png)

## Pas 6 — Comprovació d'una resolució externa

Amb `dig google.com` es comprova si BIND encara pot resoldre noms que no formen part de la zona local. La resposta mostra l'adreça IP pública de Google i confirma que els reenviadors funcionen. En aquest cas, el servidor consultat és `127.0.0.53`; aquesta és la sortida local mentre BIND actua com a resolutor.

Els camps principals són:

- `status: NOERROR`: la consulta s'ha resolt correctament.
- `ANSWER`: nombre de registres retornats.
- `IN A`: el tipus de registre és IPv4.
- `Query time`: temps necessari per obtenir la resposta.

![Consulta externa amb dig](img/6.png)

## Pas 7 — Declaració de les zones locals

En `/etc/bind/named.conf.local` s'han declarat les zones administrades directament pel servidor:

- `ivan.local` és la zona directa.
- `4.168.192.in-addr.arpa` és la zona inversa corresponent a la xarxa `192.168.4.0/24`.
- Ambdues zones són `master`, perquè aquest servidor conté els fitxers originals dels registres.

Cada zona indica l'arxiu BIND que conté els registres. El servei només funcionarà si aquests fitxers existeixen i tenen una sintaxi correcta.

![Declaració de les zones directa i inversa](img/7.png)

## Pas 8 — Comprovació del directori de zones

S'ha listat `/etc/bind/zones` i `/var/lib/bind` per verificar les carpetes i els fitxers disponibles. Aquesta comprovació ajuda a detectar errors en les rutes definides a `named.conf.local`.

![Estructura i fitxers de zones](img/8.png)

## Pas 9 — Creació del fitxer de zona directa

A continuació s'ha obert el fitxer `/etc/bind/zones/db.ivan.local` amb Nano. Aquest arxiu conté els noms i les adreces associades al domini `ivan.local`. La zona és de tipus `IN` i utilitza registres estàndard de DNS.

Els elements mostrats inclouen la capçalera SOA i un registre NS perquè el domini tingui un servidor autoritari.

![Edició del fitxer db.ivan.local](img/9.png)

## Pas 10 — Contingut de la zona directa

El fitxer de zona directa defineix:

- `SOA`: dades d'autoritat i informació de manteniment de la zona.
- `NS`: `ns1.ivan.local` és el servidor de noms autoritari.
- `ns1`: A → `192.168.4.8`, és a dir, el nom del servidor apunta a la seva IP.
- `gateway`: A → `192.168.4.254`.
- `client`: A → `192.168.4.8` o `192.168.4.108` segons el nombre d'equips i la prova real configurada.

Els valors TTL indiquen durant quant de temps els altres resolutors poden emmagatzemar els registres abans de tornar a consultar el servidor.

![Zona directa amb els registres NS i A](img/10.png)

## Pas 11 — Fitxer de zona inversa

També s'ha creat el fitxer `/etc/bind/zones/db.192.168.4`, que gestiona les consultes inverses de la xarxa `192.168.4.0/24`. Conté un SOA i un registre NS per definir aquesta zona com a autoritat local.

![Creació i revisió de la zona inversa](img/11.png)

## Pas 12 — Registres PTR de la zona inversa

La zona inversa associa adreces IP amb noms mitjançant registres **PTR**:

- `8 PTR ns1.ivan.local` relaciona `192.168.4.8` amb el servidor DNS.
- `254 PTR gateway.ivan.local` relaciona `192.168.4.254` amb la porta d'enllaç.
- Altres adreces poden relacionar-se amb `client.ivan.local` o altres equips.

Aquesta configuració permet fer consultes en sentit contrari amb `dig -x 192.168.4.8`.

![Edició dels registres PTR](img/12.png)

## Pas 13 — Validació i recàrrega posterior a la creació de zones

S'ha executat de nou `named-checkzone`, `systemctl restart bind9` i `systemctl status bind9`. Aquest pas valida que les zones declarades coincideixen amb els fitxers i que el servei pot carregar-los sense errors.

Els avisos `timed out resolving` i `managed-keys-zone` poden aparèixer mentre BIND espera DNS externs o actualitzacions DNSSEC. No impedeixen necessàriament que funcioni la resolució local.

![Reinici i estat de BIND després de configurar les zones](img/13.png)

## Pas 14 — Prova de resolució directa del domini local

Amb `dig ivan.local` i `dig ivan.local NS` es comprova que el nom i el servidor autoritari s'han carregat correctament. La resposta de tipus `A` indica que `ivan.local` resol als valors configurats i apareix el servidor `127.0.0.53` com a origen local de la consulta.

L'avís reservat per a mDNS indica que poden haver-hi consultes compatibles amb `.local` i serveix com a alerta de diagnòstic, no com a una fallada essencial.

![Consultes directe i NS per a ivan.local](img/14.png)

## Pas 15 — Resolució externa des del servidor DNS

Una nova consulta `dig google.com` confirma que BIND continua reenviant les consultes fora de la zona local i que obté una resposta de `NOERROR`. Això separa dues funcionalitats: resolució autoritària per a `ivan.local` i resolució recursiva per a noms d'Internet.

![Comprovació de la resolució externa](img/15.png)

## Pas 16 — Comprovació dels servidors de noms

Amb `dig ns1.ivan.local NS` i `dig gateway.ivan.local NS` es comprova com BIND tracta els noms locals. La zona no té informació autoritària necessària quan les consultes no coincideixen exactament amb el tipus o registre esperat; en el resultat apareix l'estat `SERVFAIL` i un advertiment d'una zona mDNS reservada.

Aquestes proves també evidencien que cal consultar el tipus correcte i l'host exacte configurat a cada registre.

![Comprovació NS dels noms locals](img/16.png)

## Pas 17 — Consulta amb tots els tipus de registre

La comanda `dig -t any ivan.local` sol·licita tots els tipus de registre disponibles per al domini. El resultat mostra el registre `A` i una adreça IPv6 `AAAA` buit o associada al multicast `.local` segons l'entorn.

`ANY` no sempre és una consulta fiable en tots els servidors moderns, ja que molts resolutors la poden limitar o retornar només els registres que considerin rellevants.

![Consulta ANY del domini local](img/17.png)

## Pas 18 — Configuració final de la zona mestre

En aquesta configuració final `/etc/bind/named.conf.local` activa el mode mestre per a `ivan.local`. S'ha definit:

- `type master`.
- `file` apunta al fitxer de zona directa.
- `allow-transfer` i `also-notify` permeten avisar i enviar dades a un servidor esclau `192.168.4.8` o `192.168.4.108`, segons la pràctica i l'equip usat.

Aquesta configuració prepara BIND per enviar les actualitzacions als servidors secundaris.

![Configuració mestre i transferències de zona](img/18.png)

## Pas 19 — Configuració d'una zona esclava

En el servidor secundari s'ha configurat `ivan.local` com a zona `slave`. El camp `masters` indica la IP del servidor mestre i `file` estableix l'arxiu local on BIND desarà una còpia transferida.

La zona esclava no es modifica manualment: rep i actualitza les dades des del mestre mitjançant una transferència AXFR.

![Configuració de la zona esclava](img/19.png)

## Pas 20 — Sol·licitud de refresc de la zona

Al mestre i a l'esclau s'ha utilitzat `rndc refresh ivan.local` i `rndc reload`. Aquestes ordres:

- Actualitzen o recarreguen les zones carregades.
- Indiquen que BIND ha posat una zona a la cua de refresc.
- Obliguen a llegir una configuració o un fitxer modificat sense reiniciar tot el sistema.

![Refresc i recàrrega de la zona](img/20.png)

## Pas 21 — Comprovació final del servei

Es torna a consultar l'estat amb `systemctl status bind9 --no-pager`. El servei apareix com a actiu i en execució. Les ordres de refresc i recàrrega tornen la confirmació `zone refresh queued` i `server reload successful`.

![Estat final i aplicació dels canvis](img/21.png)

## Pas 22 — Resultat de la transferència i diari de BIND

Finalment, `journalctl -u bind9 --no-pager` registra les operacions de transferència. Els missatges indiquen que:

- El servei mestre intenta enviar o autoritzar la zona al servidor secundari.
- La primera transferència pot ser refusada temporalment si no es permeten les transferències o l'esclau encara no està preparat.
- Quan la configuració és correcta, BIND mostra `Transfer status: success`, transfereix els registres i deixa un missatge amb el nombre de dades enviades.

Aquest registre és la comprovació final de la sincronització entre el servidor mestre i l'esclau.

![Diari de la transferència de zona i estat final](img/22.png)

## Conclusions

La pràctica ha configurat un servidor DNS complet amb BIND:

1. El servidor disposa d'una IP fixa i una configuració Netplan vàlida.
2. El client apunta el seu DNS a `192.168.4.8`.
3. BIND reenvia les consultes externes i resol els noms locals.
4. Existeix una zona directa `ivan.local` i una zona inversa `4.168.192.in-addr.arpa`.
5. Els registres A, NS i PTR permeten les resolucions directa i inversa.
6. Les ordres `named-checkconf`, `named-checkzone`, `rndc` i `dig` permeten validar i diagnosticar el servidor.
7. Una configuració mestre/esclava permet sincronitzar les zones i mantenir la redundància.

## Comandes útils per a futures proves

```sh
sudo named-checkconf
sudo named-checkzone ivan.local /etc/bind/zones/db.ivan.local
sudo named-checkzone 4.168.192.in-addr.arpa /etc/bind/zones/db.192.168.4
dig ivan.local
 dig ns1.ivan.local
dig -x 192.168.4.8
sudo systemctl status bind9
sudo journalctl -u bind9 --no-pager
sudo rndc reload
sudo rndc refresh ivan.local
```


















