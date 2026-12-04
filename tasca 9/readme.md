# Tasca 9 — Infraestructura DNS

> **Mòdul 0227:** desplegament i validació d'un servidor DNS amb **BIND9** i un equip client.

## Enunciat de l'activitat

Com a administradors de l'empresa **ServeisXX**, heu de desplegar i validar un servidor DNS sota Linux i configurar un equip client segons els requisits següents:

---

### 1. Preparació i reenviament absolut

- Comprovar el nom del servidor amb `hostname` i `hostname -f`.
- Configurar la xarxa perquè el servidor utilitzi la seva pròpia adreça DNS.
- Activar el reenviament al fitxer `named.conf.options`.
- Provar el funcionament del servei amb el domini `google.com`.

### 2. Zona primària: `serveisXX.test`

- Crear les zones **directa** i **inversa**.
- Afegir els registres DNS següents:
  - Servidor i àlies `server`.
  - Gateway (`gw`).
  - Equip client (`client`).
- Validar les resolucions mitjançant `dig` i `dig -x`.

### 3. Zona secundària i transferència

- Configurar la zona secundària `waytoit.test`.
- Utilitzar com a mestre l'adreça `192.168.(2 o 4).253`.
- Comprovar que la zona secundària genera automàticament el seu fitxer.
- Permetre la transferència de la vostra zona a `192.168.2.253` o `192.168.4.254`.

### 4. Reenviador condicional

- Redirigir les consultes del domini `escolapia.cat` cap al servidor DNS `81.88.57.102`.
- Comprovar el reenviament mitjançant `nslookup`.

### 5. Configuració del client

- Configurar la xarxa d'un client Windows o Linux.
- Establir el servidor DNS desplegat com a **únic DNS** del client.
- Verificar totes les resolucions indicades en els apartats anteriors.

---

## Lliurament i auditoria

### Documentació

S'ha de lliurar un **PDF** que inclogui:

- El fitxer `named.conf.options`.
- El fitxer `named.conf.local`.
- Els fitxers de les zones DNS.
- Les captures de les comprovacions requerides a la rúbrica.

### Auditoria en directe

> La pràctica inclou una auditoria pràctica independent del document lliurat. El professor verificarà el funcionament real del servei.

Si el sistema no funciona o no compleix aproximadament els requisits establerts, **l'activitat quedarà suspesa**.

---

## Solució

- [Consulta la solució de la Tasca 9](solucio%20tasca%209.md)