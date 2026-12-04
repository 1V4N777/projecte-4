# Tasca 4 — Alta disponibilitat i gestió d'emmagatzematge

## Enunciat de l'activitat

### 1. LVM amb Zorin OS

S'ha d'utilitzar la distribució Zorin OS —o una alternativa Linux compatible— per demostrar la utilitat del **Logical Volume Manager (LVM)**.

#### Requisits de la implementació i demostració

- **Configuració inicial:** crear un grup de volums (**VG**) i un volum lògic (**LV**) utilitzant inicialment un mínim de dos discs durs de 10 GB. Aquest volum haurà d'estar formatat i muntat automàticament mitjançant l'arxiu `/etc/fstab`.

- **Alta disponibilitat:** implementar la configuració d'un mirall (`lvm_mirror`) que protegeixi la informació davant la fallada d'un disc.

- **Instantànies (*snapshots*):** crear i afegir dos discs de 10 GB al grup de volums. Crear un volum (`lvm_dades`) amb el primer disc afegit, formatar-lo i muntar-lo. A continuació, afegir-hi arxius —poden ser imatges d'Internet—. Utilitzar el segon disc afegit per crear un instantània (`lv_snapshot`) i documentar com es pot restaurar, per exemple, si la informació del volum original es malmetés.

- **Escalabilitat:** demostrar el procés d'ampliació. Utilitzar l'espai que quedi lliure dins el grup de volums per ampliar el volum `lv_dades`.

---

### 2. Espais d'emmagatzematge a Windows 11

S'ha d'utilitzar Windows 11 per demostrar les configuracions possibles mitjançant els **Espais d'Emmagatzematge** (*Storage Spaces*).

#### Requisits de la implementació i demostració

- **Configuració inicial:** crear un grup d'emmagatzematge (*Storage Pool*) amb tres discos de 10 GB simulats.

- **Estudi de configuracions:** demostrar i documentar la creació d'un Espai d'Emmagatzematge utilitzant:
  - **Resiliència de mirall (*Mirroring*):** utilitzar dos dels discos i comprovar que ofereix alta disponibilitat.
  - **Resiliència de paritat (*Parity*):** explicar-ne l'eficiència d'espai en comparació amb el mirall i utilitzar-hi els tres discos.
  - **Resiliència de mirall triple:** afegir els discos de 10 GB que siguin necessaris.

- **Demostració de la gestió:** mostrar com es visualitza l'estat dels discos i del grup d'emmagatzematge des de la consola de gestió de Windows, simulant la facilitat de manteniment.

---

## Solució

- [Consulta la solució de la part 1](soluciopart1.md)