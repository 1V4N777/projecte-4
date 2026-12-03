# Fase 2 — Treball en grup i proposta unificada

## 1. Discussió i consens

Després de comparar les dues propostes individuals, hem observat que coincideixen en els aspectes més importants de l'estratègia de còpies de seguretat. Ambdues donen prioritat a les dades del servidor Ubuntu, especialment a les bases de dades de **Comptabilitat** i **Clients**, els documents dels projectes i les carpetes personals dels usuaris.

També coincidem a protegir els documents importants dels deu ordinadors amb Windows 11, sense necessitat de copiar tot el contingut dels equips, ja que això ocuparia massa espai d'emmagatzematge.

### Principals semblances

- Les dues propostes prioritzen les bases de dades de Comptabilitat i Clients.
- Proposen còpies incrementals cada quatre hores per a les dades més crítiques.
- Estableixen còpies incrementals diàries per als documents i les carpetes personals.
- Proposen còpies completes setmanals i mensuals.
- Utilitzen un **NAS** i el **Cloud** com a sistemes d'emmagatzematge.
- Coincideixen a aplicar la regla **3-2-1**.

### Principals diferències

| Element | Primer document | Segon document |
|---|---|---|
| **Dades protegides** | Servidor i documents importants dels ordinadors. | Els mateixos elements, però explicats amb més detall. |
| **Periodicitat** | Cada 4 hores, diària, setmanal i mensual. | Estableix la mateixa periodicitat. |
| **Tipus de còpia** | Incremental i completa. | Incremental i completa. |
| **Mitjans** | NAS, disc dur extern i Cloud. | NAS i Cloud, diferenciant les dades originals del servidor. |
| **Seguretat** | Desconnexió del disc extern després de fer la còpia. | Xifratge, credencials segures i protecció contra esborraments al Cloud. |
| **Bases de dades** | Còpies cada quatre hores. | Còpies cada quatre hores, consistents i compatibles amb el gestor de bases de dades. |

El primer document destaca per proposar un **disc dur extern desconnectat** després de fer la còpia, cosa que afegeix protecció davant possibles atacs informàtics. El segon document aporta més detalls tècnics, especialment sobre la seguretat del Cloud i la necessitat de fer còpies consistents de les bases de dades.

### Consens final

Hem decidit combinar les dues propostes, mantenint la periodicitat i els tipus de còpia compartits, utilitzant el **NAS** i el **Cloud** com a mitjans principals i incorporant també el **disc dur extern desconnectat** com a protecció addicional.

---

## 2. Elaboració d'una proposta unificada

Després de valorar les dues opcions, hem establert una única estratègia de còpies de seguretat que combina els avantatges de cadascuna.

| Element | Proposta unificada | Justificació |
|---|---|---|
| **Dades crítiques** | Bases de dades de Comptabilitat i Clients. | Contenen informació econòmica i dades dels clients. La seva pèrdua afectaria directament l'activitat de l'empresa. |
| **Periodicitat** | Cada 4 hores per a les bases de dades i diària per a la resta de documents. | Permet mantenir les dades actualitzades i reduir la possible pèrdua d'informació. |
| **Tipus de còpia** | Còpia incremental cada 4 hores i diària; còpia completa setmanal i mensual. | Les còpies incrementals estalvien espai i permeten actualitzar-les amb rapidesa, mentre que les còpies completes faciliten recuperar la informació completa del sistema. |
| **Mitjà 1 — local** | NAS de l'empresa. | Permet recuperar les dades ràpidament en cas d'avaria del servidor i conservar una còpia disponible dins de les instal·lacions. |
| **Mitjà 2 — extern** | Emmagatzematge al Cloud. | Protegeix les dades davant d'incendis, robatoris o altres incidents que afectin les instal·lacions de l'empresa i constitueix la còpia situada fora de lloc. |


A més, utilitzarem un **disc dur extern desconnectat** després de cada còpia com a mesura addicional de seguretat davant d'atacs o esborraments accidentals.

---

## 3. Elaboració de la proposta final

### 3.1. Dades objecte de la còpia de seguretat

Hem classificat les dades segons la seva importància i el seu impacte sobre l'activitat de l'empresa:

#### Dades crítiques

- **Bases de dades de Comptabilitat:** contenen factures, operacions econòmiques i informació financera.
- **Bases de dades de Clients:** contenen dades personals i informació necessària per gestionar els serveis contractats.

Aquestes dades són les més importants, ja que la seva pèrdua podria paralitzar l'activitat econòmica i administrativa de l'empresa. Per això, les protegirem amb còpies incrementals cada quatre hores.

#### Dades importants

- **Documents de projectes:** plànols, especificacions tècniques i documentació de treball.
- **Carpetes personals dels usuaris:** documents i arxius relacionats amb l'activitat laboral.
- **Documents dels deu ordinadors Windows 11:** únicament els fitxers importants que no estiguin emmagatzemats al servidor.

Aquestes dades tindran còpies incrementals diàries i còpies completes setmanals.

> No es copiarà tot el contingut dels ordinadors dels usuaris, perquè ocuparia massa espai i inclouria aplicacions o fitxers temporals sense valor empresarial.

### 3.2. Cronograma setmanal detallat

Les bases de dades crítiques es copiaran **cada quatre hores**, durant tots els dies de la setmana. Aquesta freqüència garanteix que, en cas d'incident, només es puguin perdre un màxim de quatre hores de dades.

| Dia | Dades | Tipus de còpia | Mitjà |
|---|---|---|---|
| Dilluns | Bases de dades, documents de projectes i carpetes personals. | Incremental diària i incrementals cada 4 hores. | NAS i disc dur extern si està programat. |
| Dimarts | Bases de dades, documents de projectes i carpetes personals. | Incremental diària i incrementals cada 4 hores. | NAS i disc dur extern si està programat. |
| Dimecres | Bases de dades, documents de projectes i carpetes personals. | Incremental diària i incrementals cada 4 hores. | NAS i disc dur extern si està programat. |
| Dijous | Bases de dades, documents de projectes i carpetes personals. | Incremental diària i incrementals cada 4 hores. | NAS i disc dur extern si està programat. |
| Divendres | Bases de dades, documents de projectes i carpetes personals. | Incremental diària i incrementals cada 4 hores. | NAS i disc dur extern si està programat. |
| Dissabte | Bases de dades, documents de projectes i carpetes personals. | Incremental diària i incrementals cada 4 hores. | NAS. |
| Diumenge | Totes les dades importants i crítiques del servidor i els ordinadors. | Còpia completa. | NAS i Cloud. |

#### Horaris i altres programacions

| Tasca | Periodicitat | Hora aproximada | Informació inclosa |
|---|---|---|---|
| Còpia incremental crítica | Cada 4 hores | 00:00, 04:00, 08:00, 12:00, 16:00 i 20:00 | Bases de dades de Comptabilitat i Clients. |
| Còpia incremental de documents | Diària | Final de la jornada laboral | Projectes i carpetes personals. |
| Còpia completa setmanal | Setmanal, cada diumenge | Fora de l'horari laboral | Servidor i documents importants dels ordinadors. |
| Còpia completa mensual | Primer diumenge de cada mes | Fora de l'horari laboral | Totalitat de les dades seleccionades. |
| Còpia externa | Després de cada còpia completa | Automàtica o manual, segons disponibilitat | Còpia xifrada al Cloud. |

Les còpies mensuals es conservaran durant un mínim de **30 dies**, o més temps si així ho estableixen les necessitats legals i empresarials.

### 3.3. Elecció dels mitjans i ubicació

#### Mitjà 1 — NAS local

Utilitzarem un **NAS dins de les instal·lacions de l'empresa** per guardar les còpies diàries i les còpies completes setmanals.

- Permetrà accedir ràpidament a les còpies si el servidor falla.
- Estarà configurat amb RAID per protegir-lo davant del fallada d'un disc.
- Només els administradors tindran accés d'escriptura.
- Les còpies estaran separades dels discos originals del servidor.
- El NAS i el servidor tindran una supervisió i un manteniment periòdic.

#### Mitjà 2 — Cloud extern

Utilitzarem un servei d'emmagatzematge al núvol, com ara **Google Cloud**, per mantenir una còpia fora de les instal·lacions.

- Les dades viatjaran xifrades entre l'empresa i el proveïdor.
- Els comptes tindran autenticació robusta i contrasenyes segudes.
- S'aplicaran permisos restringits als administradors autoritzats.
- El proveïdor conservarà còpies en una infraestructura ubicada fora de la nostra oficina.
- El responsable tècnic supervisarà les còpies i les possibles incidències.

#### Còpia addicional — Disc dur extern

També utilitzarem un **disc dur extern** com a còpia addicional davant d'esdeveniments de baixa escala, però no substituirà el Cloud.

- Després de la còpia, el disc es desconnectarà.
- Quan torni a connectar-se, se'n verificarà la integritat.
- Es conservarà en un lloc físicament segur.
- S'intercanviarà periòdicament per evitar que una única unitat sigui l'únic punt de recuperació.

### 3.4. Aplicació de la regla 3-2-1

La regla 3-2-1 es completarà amb les dades originals i les còpies dels diferents mitjans:

| Regla | Aplicació en la nostra proposta | Finalitat |
|---|---|---|
| **3 còpies** | 1. Dades originals al servidor. 2. Còpia al NAS. 3. Còpia al Cloud. | Disposa de diverses opcions de recuperació si falla una còpia. |
| **2 mitjans diferents** | NAS dins de l'empresa i emmagatzematge al Cloud. | Evita que un mateix tipus d'avaria afecti totes les còpies. |
| **1 còpia fora de lloc** | Còpia al Cloud, protegida fora de les instal·lacions. | Permet recuperar les dades davant d'incendis, robatoris o desastres físics a la oficina. |

> Afegim el disc dur extern desconnectat com a reforç, però no el comptem com a substitut de la còpia Cloud perquè podria estar físicament al mateix lloc que els altres sistemes.

---

## 4. Estratègia de recuperació

La recuperació ha de permetre tornar a treballar en el menor temps possible després d'una avaria, un error humà o un atac informàtic.

| Objectiu | Requisit | Definició |
|---|---:|---|
| **RPO** — Recovery Point Objective | 4 hores | No es pot perdre més de quatre hores de dades en les bases de dades més crítiques. |
| **RTO** — Recovery Time Objective | 4 hores | El servei ha de tornar a estar disponible i operatiu en menys de quatre hores. |

### 4.1. Compliment del RPO

Per complir el RPO de quatre hores:

- Farem còpies incrementals de les bases de dades **cada quatre hores**.
- Les còpies es crearan mitjançant el sistema compatible amb el gestor de bases de dades.
- Verificarem que les còpies siguin consistents i no continguin transaccions incompletes.
- Comprovarem cada dia que la còpia més recent existeix i que té una mida raonable.
- Mantindrem registres que indiquin l'hora i el resultat de cada còpia.

D'aquesta manera, si el servidor falla, podrem restaurar una còpia amb una antiguitat màxima de quatre hores.

### 4.2. Compliment del RTO

Per intentar recuperar el servei en quatre hores, seguirem aquest procediment:

| Pas | Acció | Temps orientatiu |
|---|---|---:|
| 1 | Detectar i identificar l'avaria o l'incident. | 15 minuts |
| 2 | Comprovar si el NAS és accessible i identificar l'última còpia vàlida. | 20 minuts |
| 3 | Si el NAS falla, descarregar la còpia més recent del Cloud. | 30-60 minuts |
| 4 | Restaurar primer les bases de dades de Comptabilitat i Clients. | 60-90 minuts |
| 5 | Recuperar els documents de projectes i les carpetes dels usuaris. | 30-60 minuts |
| 6 | Comprovar els permisos, les connexions i l'accés dels treballadors. | 30 minuts |
| 7 | Confirmar que els serveis estan operatius i registrar la recuperació. | 15 minuts |

Aquest procés és orientatiu i pot variar segons el volum de dades i la velocitat de xarxa. Per assegurar que realment es compleixen els quatre hores, realitzarem proves periòdiques de restauració.

### 4.3. Proves i manteniment

- Farem una prova completa de restauració **almenys trimestralment**.
- Mesurarem el temps real necessari per recuperar les dades.
- Comprovarem la integritat i l'accessibilitat dels documents restaurats.
- Revisarem les contrasenyes, els permisos i els dispositius d'emmagatzematge.
- Actualitzarem el procediment quan canviïn els sistemes o les dimensions de les dades.
- Eliminarem còpies antigues segons la política de retenció, sense superar els períodes exigits.

---

## 5. Conclusió

Després de comparar les dues propostes individuals, hem elaborat una estratègia conjunta adequada per a les necessitats de **Muntatges i Serveis Tècnics SL**.

Hem prioritzat les bases de dades de **Comptabilitat** i **Clients**, perquè contenen la informació més important per al funcionament econòmic i administratiu de l'empresa. També protegem els documents de projectes, les carpetes personals i els arxius importants dels ordinadors Windows 11.

La combinació de **còpies incrementals i completes** permetrà mantenir les dades actualitzades sense ocupar massa espai. El conjunt format pel **NAS, el Cloud i el disc dur extern desconnectat** proporcionarà diferents nivells de recuperació davant d'avaries, esborraments o incidents a les instal·lacions.

Amb aquesta proposta, volem garantir que l'empresa pugui recuperar les seves dades, complir els objectius de RPO i RTO i continuar desenvolupant la seva activitat amb les mínimes interrupcions possibles.