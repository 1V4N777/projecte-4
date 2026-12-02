# Tasca 5 — Estratègia de còpies de seguretat

## Fase 1: Treball individual

### 1. Dades que cal protegir i priorització

Les dades més importants que cal protegir són les del **servidor Ubuntu**, ja que contenen la informació essencial perquè l'empresa pugui continuar treballant i prestant els seus serveis.

Es crearien còpies de seguretat dels següents elements:

- **Bases de dades de Comptabilitat i Clients:** són les dades més crítiques, perquè contenen informació sensible i es consulten o modifiquen durant el treball diari.
- **Documents de projectes:** inclouen plànols, especificacions tècniques i altres arxius necessaris per a l'execució dels treballs.
- **Carpetes personals dels usuaris:** contenen documents i fitxers de treball que pertanyen a cada treballador.
- **Documents importants dels ordinadors Windows 11:** es protegirien especialment els arxius que els tècnics tenen a la carpeta `Documents` i que no estiguin disponibles en una altra ubicació.

No seria necessari fer una còpia completa dels deu equips clients, ja que això duplicaria molta informació i ocuparia un espai considerable. Per tant, únicament es copiarien les carpetes que continguin informació rellevant i que no estigui guardada també al servidor.

### 2. Periodicitat i tipus de còpia

La freqüència i el tipus de còpia dependran de la importància de les dades i de la rapidesa amb què es modificaran. Així es podrà establir un equilibri entre la disponibilitat de punts de recuperació i l'espai d'emmagatzematge necessari.

| Dades protegides | Periodicitat | Tipus de còpia | Justificació |
|---|---|---|---|
| Bases de dades de Comptabilitat i Clients | Cada 4 hores | Incremental | Permet complir el RPO i recuperar els canvis més recents amb un ús moderat d'espai. |
| Documents de projectes i carpetes personals | Diària | Incremental | Les còpies incrementals només guarden els canvis nous o modificats respecte a l'última còpia. |
| Tot el contingut del servidor | Setmanal | Completa | Conserva una còpia independent amb tota la informació i facilita la recuperació d'una versió antiga. |
| Tot el contingut del servidor | Mensual | Completa | Manté un punt de recuperació a llarg termini i permet recuperar dades eliminades fa més temps. |

Les **còpies incrementals** cada quatre hores i diàriament permeten estalviar espai, ja que només enregistren els fitxers nous o modificats des de l'última còpia. Tanmateix, per a les bases de dades caldrà utilitzar una còpia consistent i compatible amb el sistema gestor, perquè no sempre és suficient copiar simplement els fitxers físics.

Les **còpies completes setmanals i mensuals** proporcionen punts de recuperació més fiables i independents. A més, permeten recuperar el sistema encara que s'hagin perdut diversos conjunts de còpies incrementals.

### 3. Mitjans i ubicació

Per emmagatzemar i protegir les còpies de seguretat utilitzaria tres elements principals:

- **Servidor Ubuntu:** conté les dades originals i constitueix l'origen dels processos de còpia.
- **NAS:** guarda còpies dins de l'empresa i permet recuperar ràpidament la informació en cas d'avaria o error.
- **Cloud:** conserva una còpia externa per protegir les dades davant robatoris, incendis, inundacions o altres incidents que afectin les instal·lacions.

L'estratègia seguiria la **regla 3-2-1**:

| Element de la regla | Aplicació a l'empresa |
|---|---|
| 3 còpies | Les dades originals, una còpia al NAS i una còpia al Cloud. |
| 2 mitjans diferents | Servidor i NAS dins de l'empresa, a més del mitjà extern al Cloud. |
| 1 còpia externa | Una còpia està ubicada fora de les instal·lacions de l'empresa. |

La còpia més recent es conservaria al NAS per facilitar una restauració ràpida. També es mantindria una còpia al Cloud, xifrada i protegida amb credencials segures i permisos restringits. A més, el Cloud hauria de disposar de protecció contra l'esborrat o la modificació accidental per evitar que un incident afecti tant les dades originals com la còpia externa.