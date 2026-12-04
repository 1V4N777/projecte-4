# Tasca 3 — Prova de validació Git i GitHub

**Projecte:** Projecte 4: prova validació Git i GitHub  
**Dossier de treball:** `tasca 3/`  
**Puntuació total:** **10 punts**

> Aquesta tasca avalua la teva capacitat per crear un repositori, treballar localment amb Git, documentar el procés i publicar els resultats a GitHub.

---

## Índex

1. [Bloc 1 — Inicialització i flux de treball local](#bloc-1--inicialització-i-flux-de-treball-local)
2. [Bloc 2 — Edició en format Markdown](#bloc-2--edició-en-format-markdown)
3. [Bloc 3 — Gestió de l'historial i canvis locals](#bloc-3--gestió-de-lhistorial-i-canvis-locals)
4. [Bloc 4 — Publicació a GitHub](#bloc-4--publicació-a-github)
5. [Lliurament](#lliurament)

---

# Bloc 1 — Inicialització i flux de treball local

**Puntuació: 3 punts**

## 1.1 Creació i clonació del repositori remot

**Puntuació: 1 punt**

### Passos

- [ ] Crea un nou repositori anomenat **`prova-git`**.
- [ ] Configura'n la visibilitat com a **Private**.
- [ ] Fes una captura de la configuració del repositori, on es vegin el nom i la visibilitat.
- [ ] Desa la captura dins la carpeta **`img`** del repositori.
- [ ] Afegeix els següents docents com a col·laboradors:

### Professors col·laboradors

| Classe | Usuaris de GitHub |
|---|---|
| **SMX 2n A** | `cfugarolas`, `iboschmi` |
| **SMX 2n B** | `carlesalonso`, `CR1stiancom` |

- [ ] Clona el repositori al teu ordinador.
- [ ] Obre la carpeta clonada amb Visual Studio Code.

### Evidència obligatòria

> Captura de pantalla amb el nom i la visibilitat privada del repositori.

---

## 1.2 Configuració de la identitat local

**Puntuació: 0,5 punts**

Configura les dades personals de Git:

```powershell
git config --global user.name "Nom i Cognoms"
git config --global user.email "el-teu-correu@mataro.epiaedu.cat"
```

Comprova la configuració des del terminal:

```powershell
git config --list | Select-String "user"
```

### Comprovació

- [ ] El nom i els cognoms són correctes.
- [ ] El correu pertany al domini `@mataro.epiaedu.cat`.
- [ ] La captura mostra tant la comanda com el resultat.

### Evidència obligatòria

> Captura de pantalla del terminal amb la comanda i el resultat.

---

## 1.3 Estructuració de la documentació i carpetes

**Puntuació: 1 punt**

Crea o edita l'arxiu `README.md` amb aquesta estructura exacta:

```markdown
# Projecte 4: prova validació Git i GitHub

Nom: Nom i Cognoms

## Bloc 1: Inicialització i flux de treball local

## Bloc 2: Edició en format Markdown

## Bloc 3: Gestió de l'historial i canvis locals

## Bloc 4: Publicació a GitHub
```

A més:

- [ ] Crea una carpeta anomenada **`img`** dins del repositori.
- [ ] Guarda-hi totes les captures de pantalla requerides al llarg de la prova.

### Important

Conserva els títols i la mateixa estructura del document. El nom i els cognoms han de ser els teus.

---

## 1.4 Cicle de treball local

**Puntuació: 0,5 punts**

Fes el primer commit del repositori:

```powershell
git add README.md
git commit -m "Inicialització del repositori"
```

- [ ] El commit és descriptiu.
- [ ] El commit indica que correspon a la inicialització del repositori.

---

# Bloc 2 — Edició en format Markdown

**Puntuació: 2,5 punts**

## 2.1 Contingut Markdown

**Puntuació: 2 punts**

Edita el Bloc 2 del `README.md` i replica el següent contingut conservant-ne el format:

---

# Demostració de Markdown

| Eina | Funció |
|---|---|
| Git | Gestionar versions |
| GitHub | Compartir repositoris |

```text
git status
git log --oneline
```

Git permet fer seguiment dels canvis d'un projecte.

> El repositori és privat i el codi està en desenvolupament.

---

## 2.2 Commit del Bloc 2

**Puntuació: 0,5 punts**

Fes un commit indicant que has completat el Bloc 2:

```powershell
git add README.md
git commit -m "Completat el Bloc 2: edició Markdown"
```

- [ ] El missatge és descriptiu i fàcil d'identificar.
- [ ] Els canvis del Bloc 2 queden enregistrats en un commit independent.

---

# Bloc 3 — Gestió de l'historial i canvis locals

**Puntuació: 3,5 punts**

## 3.1 Exploració temporal de l'historial

**Puntuació: 0,5 punts**

1. Obre la vista **Git Graph**.
2. Localitza i selecciona el commit inicial.
3. Consulta els fitxers i els canvis d'aquell commit.
4. Mantingues la versió actual de treball sense tornar a una versió anterior.

### Evidència recomanada

> Captura de pantalla de Git Graph amb el commit inicial seleccionat i els fitxers visibles.

---

## 3.2 Registre d'un canvi local

**Puntuació: 1 punt**

Edita la línia del `README.md` corresponent al subtítol del **Bloc 2** i afegeix-hi, al final de la línia, el text:

```markdown
en format Markdown
```

Després:

- [ ] Revisa el canvi a **Source Control**.
- [ ] Selecciona el fitxer per obrir la comparació visual.
- [ ] Comprova les línies eliminades i afegides.
- [ ] Fes una captura de la comparació.
- [ ] Escriu un missatge descriptiu i crea el commit.

### Evidència obligatòria

> Captura de pantalla on es vegin clarament les diferències entre les dues versions.

---

## 3.3 Creació d'un canvi temporal local

**Puntuació: 1 punt**

Al final del `README.md`, afegeix exactament aquesta línia:

```markdown
Canvi temporal per practicar git revert
```

Després:

- [ ] Escriu un missatge de commit descriptiu.
- [ ] Crea el commit.
- [ ] Fes una captura de Git Graph on es vegi el nou commit temporal.

### Evidència obligatòria

> Git Graph ha de mostrar el commit temporal afegit.

---

## 3.4 Inversió segura de canvis

**Puntuació: 1 punt**

Considera que l'última modificació és errònia i cal eliminar-ne els efectes sense perdre l'historial.

### Procediment

1. Identifica el commit temporal a **Git Graph**.
2. Utilitza l'opció de revertir el commit de manera segura.
3. Comprova que s'ha creat un nou commit d'inversió.
4. Verifica que el README ha tornat a l'estat anterior al canvi temporal.
5. Confirma que els commits antics continuen visibles a l'historial.

> Utilitza `git revert` o l'opció equivalent de la teva extensió o eina de Git. No utilitzis `git reset` per perdre l'historial.

### Evidència obligatòria

> Captura de Git Graph amb el commit temporal i el commit posterior d'inversió.

---

# Bloc 4 — Publicació a GitHub

**Puntuació: 1 punt**

## 4.1 Publicació i verificació

- [ ] Tanca i inicia de nou la sessió de GitHub a Visual Studio Code si cal.
- [ ] Publica tots els commits locals al repositori remot.
- [ ] Comprova que el repositori privat està actualitzat a GitHub.
- [ ] Verifica que el document i les captures estan disponibles.
- [ ] Fes una captura del repositori a GitHub.

### Evidència obligatòria

> Captura del repositori remot on es vegin el contingut i els commits o la branca actualitzada.

---

# Lliurament

En acabar la prova:

- [ ] Comprova que el repositori es diu **`prova-git`**.
- [ ] Comprova que la visibilitat és **Private**.
- [ ] Comprova que els quatre docents corresponents han estat afegits com a col·laboradors.
- [ ] Comprova que totes les captures estan dins la carpeta **`img`**.
- [ ] Publica els commits locals al remot.
- [ ] Copia l'enllaç URL complet del repositori de GitHub.
- [ ] Lliura l'enllaç a la plataforma **Moodle**.

> Abans d'entregar, comprova que Moodle i els docents poden accedir mitjançant els permisos de col·laborador corresponents.