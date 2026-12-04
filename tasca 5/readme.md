# Tasca 5 — Planificació de còpies de seguretat

> Aquesta pràctica proposa dissenyar una estratègia completa de còpies de seguretat basada en el cas pràctic i en la regla **3-2-1**.

## Objectiu de l'activitat

Analitzar les dades més importants del servidor, establir una política de còpies i acordar una proposta conjunta que garanteixi la recuperació ràpida davant d'incidents.

---

## Fase 1: Treball individual

De manera individual, heu de respondre les següents preguntes a partir del cas pràctic:

### 1. Dades a protegir i priorització

- Identifiqueu les dades més crítiques del servidor.
- Expliqueu si cal fer còpia dels 10 equips clients.
- Justifiqueu les decisions amb criteris de prioritat i necessitat de negoci.

### 2. Periodicitat i tipus de còpia

Proposeu un calendari setmanal i indiqueu la periodicitat i el tipus de còpia per a les dades crítiques:

- **Diària**
- **Setmanal**
- **Mensual**
- **Completa**
- **Diferencial**
- **Incremental**

### 3. Mitjans i ubicació

Escolliu els mitjans més adequats per emmagatzemar les còpies:

- Discs durs externs.
- NAS.
- Serveis al núvol.
- Cintes magnètiques.

Indiqueu també on s'haurà de guardar físicament la còpia més recent i com s'aplica la regla **3-2-1**.

---

## Fase 2: Treball en grup

### 1. Discussió i consens

Compareu les respostes individuals i consensueu els criteris que utilitzarà el grup per definir l'estratègia de còpies.

### 2. Proposta unificada

Elaboreu una proposta conjunta basada en l'esquema **3-2-1**:

- **Tres còpies** de les dades.
- **Dos mitjans** d'emmagatzematge diferents.
- **Una còpia fora de lloc**.

| Element proposat | Proposta unificada | Justificació |
|---|---|---|
| **Dades crítiques** | |  |
| **Periodicitat** | |  |
| **Tipus de còpia** | |  |
| **Mitjà 1 — local** | |  |
| **Mitjà 2 — extern** | |  |
| **Ubicació fora de lloc** | |  |

### 3. Proposta final

#### Dades objecte de còpia

Definiu quines dades es protegiran i amb quina freqüència. Diferencieu especialment les dades **crítiques** i les dades **no crítiques**.

#### Cronograma setmanal detallat

| Dia | Dades objecte de còpia | Tipus de còpia | Mitjà utilitzat |
|---|---|---|---|
| Dilluns | | | |
| Dimarts | | | |
| Dimecres | | | |
| Dijous | | | |
| Divendres | | | |
| Dissabte | | | |
| Diumenge | | | |

---

## 4. Elecció dels mitjans i ubicacions

### Mitjà 1: còpia local

Indiqueu el mitjà concret que utilitzarà l'organització, com ara un **disc dur USB** o un **NAS**.

- Característiques del mitjà.
- Capacitat disponible.
- Ubicació física.
- Accés i responsables.

### Mitjà 2: còpia externa

Indiqueu el mitjà extern i el proveïdor proposat, com ara:

- Cloud amb Azure o Google Cloud.
- Servei de còpies extern local.
- Cintes LTO.

Inclogueu el nom del proveïdor i les raons tècniques i econòmiques de la tria.

### Ubicació fora de lloc

- Indiqueu l'emplaçament segur de la còpia externa.
- Determineu qui serà responsable de gestionar-la.
- Expliqueu com es protegeix l'accés i com es controla la disponibilitat.

---

## Estratègia de recuperació

### RPO i RTO

Expliqueu com garantireu que les dades de **Comptabilitat** i **Clients** compleixin els següents objectius:

| Indicador | Requisit | Estratègia prevista |
|---|---:|---|
| **RPO** — Pèrdua màxima admissible | 4 hores | |
| **RTO** — Temps màxim de recuperació | 4 hores | |

La resposta ha d'incloure:

- La freqüència de les còpies.
- El procediment de restauració.
- Els responsables de la recuperació.
- Les proves periòdiques de recuperació.
- Les possibles contingències i el pla alternatiu.

---

## Fases de la tasca

- [Fase individual](fase%20individual.md)
- [Fase grupal](fasegrupal.md)

