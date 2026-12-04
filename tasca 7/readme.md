# Tasca 7 — Anàlisi i monitoratge del sistema Linux

## Objectiu de la tasca

En aquesta pràctica aprendràs a:

- consultar les característiques i l'estat del sistema;
- supervisar recursos com la CPU, la memòria i el disc;
- analitzar la configuració i les connexions de xarxa;
- revisar els registres i els esdeveniments del sistema;
- automatitzar tasques de manteniment amb `cron`.

> **Requisit inicial:** utilitzar el servidor Ubuntu configurat en la tasca anterior i tenir instal·lat i accessible el gestor web escollit (Cockpit, Webmin o Ajenti).

---

## Part 1 — Monitoratge i informació del sistema

### 1. Característiques del maquinari

Executa i documenta els resultats de les ordres següents:

```bash
sudo dmidecode
sudo lshw
lscpu
```

Inclou al teu informe una breu explicació de la informació més important de cada ordre.

### 2. Monitoratge en temps real

Prova i compara les eines següents:

| Eina | Ordre o acció | Aspectes a observar |
|---|---|---|
| Top | `top` | CPU, processos i memòria |
| Htop | `htop` | Visualització dels recursos i processos |
| Memòria | `free -h` | Memòria RAM i espai d'intercanvi |
| Estadístiques | `vmstat 1 5` | Memòria, swap, I/O i CPU |
| Btop | `btop` | Ús visual integrat de recursos |

Per a `free -h` i `vmstat`, explica els resultats i assenyala les diferències entre ambdues ordres.

Instal·la i executa `btop` si encara no està disponible:

```bash
sudo apt install btop
btop
```

Documenta les principals diferències entre `btop`, `top` i `htop`.

### 3. Gestor web

Accedeix al gestor web instal·lat a l'activitat anterior i localitza les seccions relacionades amb:

- l'ús de CPU;
- la memòria RAM i la memòria d'intercanvi;
- els processos actius;
- altres recursos disponibles.

Documenta les funcionalitats trobades i compara-les amb les eines de línia d'ordres.

### 4. Configuració de xarxa

Executa les ordres següents:

```bash
ip addr
ss
```

Amb `ss`, identifica:

- els sockets actius;
- les connexions establertes;
- els ports en escolta;
- els serveis que poden estar accessibles des de la xarxa.

Per obtenir només els ports TCP i UDP en escolta, pots utilitzar:

```bash
sudo ss -tulpn
```

Documenta almenys una connexió i els ports escoltats pel servidor.

---

## Part 2 — Monitorització i emmagatzematge

### 1. Espai de disc

Executa i comenta els resultats:

```bash
df -h
sudo du -sh /var/log
```

### 2. Anàlisi visual de l'ús del disc

Instal·la i prova `ncdu`:

```bash
sudo apt install ncdu
sudo ncdu /
```

Amb aquesta eina, localitza els fitxers o carpetes que ocupen més espai i explica com navegar per la seva interfície.

### 3. Rendiment d'E/S

Instal·la les eines de rendiment i executa l'estudi:

```bash
sudo apt install sysstat
iostat -xz 1
```

Refresca els resultats cada segon i observa les mètriques següents:

| Mètrica | Significat |
|---|---|
| `r/s` | Lectures completades per segon |
| `w/s` | Escriptures completades per segon |
| `rkB/s` | Kilobytes llegits per segon |
| `wkB/s` | Kilobytes escrits per segon |
| `%util` | Percentatge d'utilització del dispositiu |
| `await` | Temps mitjà d'espera per a les operacions d'E/S |

Explica si el sistema presenta molta o poca càrrega d'E/S i justifica la resposta amb les dades obtingudes.

---

## Part 3 — Registres del sistema

### 1. Consulta de logs amb `journalctl`

Executa i documenta el funcionament d'aquestes ordres:

```bash
journalctl
journalctl -u ssh
journalctl -f
journalctl -p err
```

A partir d'altres proves:

1. Obre un terminal nou.
2. Des d'un altre equip, intenta iniciar una connexió SSH al servidor.
3. Introduïu deliberadament una contrasenya incorrecta.
4. Localitza l'error generat amb:

```bash
sudo journalctl -u ssh
```

Descriu la línia de registre i identifica l'adreça de l'equip que ha fet l'intent.

### 2. Consulta des del gestor web

Accedeix a la secció de logs del gestor web i comprova si permet:

- cercar text;
- filtrar per data;
- filtrar per servei;
- filtrar per nivell o gravetat;
- veure logs d'autenticació;
- mostrar intents d'accés fallits.

Documenta les opcions disponibles i compara-les amb `journalctl`.

---

## Part 4 — Automatització amb `cron`

El fitxer `crontab` permet executar ordres de manteniment de manera automàtica.

### Tasques a realitzar

1. Obre el crontab del superusuari:

   ```bash
   sudo crontab -e
   ```

2. Afegeix una tasca perquè cada dia a les 20:00 s'actualitzi el sistema:

   ```cron
   0 20 * * * apt update && apt upgrade -y
   ```

3. Guarda i surt de l'editor.

4. Comprova que la tasca s'ha afegit:

   ```bash
   sudo crontab -l
   ```

Documenta els passos realitzats i inclou una captura del contingut del crontab.

> **Nota:** per provar altres ordres de manteniment abans d'utilitzar-les en producció, consulta primer la documentació i evita executar actualitzacions o processos que modifiquin dades sense autorització.

---

## Format de l'informe

Per a cada apartat:

- explica l'objectiu de l'acció;
- indica l'ordre o el procediment utilitzat;
- inclou una captura o una sortida representativa;
- interpreta els resultats obtinguts;
- compara les eines quan s'indiqui expressament.

## Entrega

Finalitza el document amb una conclusió personal que resumisca les eines més útils i les diferències trobades entre la línia d'ordres i el gestor web.

[Consulta la solució de la Tasca 7](solucio.md)