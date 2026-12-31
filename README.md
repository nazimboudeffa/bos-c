# BOS — Basic Operating System

Mini OS en C et assembleur, inspiré de MS-DOS, bootable sur QEMU.

> **État actuel (déc. 2026)** : boot MBR → mode protégé 32-bit → kernel C → shell interactif.  
> Pas encore d'IDT, de gestion mémoire dynamique, de driver disque en mode protégé, ni de multitâche.

---

## Prérequis & Installation

### 🐳 Docker (le plus simple — Windows, macOS, Linux)

Une seule commande, aucun outil à installer manuellement (hormis Docker).

**1.** Installe Docker Desktop : [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)

**2.** Clone le dépôt :
```bash
git clone https://github.com/nazimboudeffa/bos-c.git
cd bos-c
```

**3.** Compile (produit `bos.img` directement dans le dossier courant) :
```bash
docker compose run --rm build
```

**4.** Lance avec QEMU (installé séparément) :
```bash
qemu-system-x86_64 -drive format=raw,file=bos.img
```
> 💡 QEMU for Windows : [https://www.qemu.org/download/#windows](https://www.qemu.org/download/#windows)

**5.** Nettoie les artefacts :
```bash
docker compose run --rm clean
```

**6.** VirtualBox : convertir le `.img` en `.vdi`
```bash
& 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe' convertfromraw bos.img bos.vdi --format VDI
```

---

### Pourquoi `bos.img` reste-t-il dans le conteneur avec `docker build` ?

`docker build` compile tout dans une **image immuable** : `bos.img` y est créé mais reste enfermé à l'intérieur. C'est différent de `docker compose run --rm build` qui monte ton dossier courant en volume (`- .:/bos`) et écrit directement `bos.img` sur ta machine.

| Commande | `bos.img` produit sur l'hôte ? |
|---|---|
| `docker compose run --rm build` | ✅ Oui (via le volume monté) |
| `docker build -t bos-c-build-test .` | ❌ Non (reste dans l'image) |

Si tu utilises `docker build` et veux récupérer `bos.img` sur l'hôte :
```bash
# 1. Créer un conteneur temporaire sans le démarrer
docker create --name bos-extract bos-c-build-test

# 2. Copier bos.img vers le dossier courant
docker cp bos-extract:/bos/bos.img .

# 3. Supprimer le conteneur temporaire
docker rm bos-extract
```
Puis lancer normalement :
```bash
qemu-system-x86_64 -drive format=raw,file=bos.img
```

---

### Linux / macOS

```bash
sudo apt install nasm gcc binutils qemu-system-x86
make
make run-gui
```

### Windows — MSYS2

**1.** Installe MSYS2 : [https://www.msys2.org](https://www.msys2.org)

**2.** Dans le terminal MSYS2 :
```bash
pacman -S nasm mingw-w64-x86_64-gcc mingw-w64-x86_64-binutils make
```

**3.** Installe QEMU for Windows : [https://www.qemu.org/download/#windows](https://www.qemu.org/download/#windows)

**4.** Ajoute QEMU au PATH :
```bash
export PATH=$PATH:"/c/Program Files/qemu"
```

### Windows — WSL2

```powershell
# Dans PowerShell en admin
wsl --install
```
Puis dans le terminal Ubuntu :
```bash
sudo apt install nasm gcc binutils qemu-system-x86
```
> Sur Windows 11, WSLg gère l'affichage graphique automatiquement.  
> Sur Windows 10, installe [VcXsrv](https://sourceforge.net/projects/vcxsrv/) et ajoute `export DISPLAY=:0` dans ton `~/.bashrc`.

---

## Compilation & démarrage

```bash
git clone https://github.com/nazimboudeffa/bos-c.git
cd bos-c

# Compiler
make

# Lancer (fenêtre graphique VGA)
make run-gui

# Lancer (mode texte terminal)
make run
```

---

## Commandes du shell BOS

| Commande | Description |
|---|---|
| `help` | Liste des commandes disponibles |
| `ver` | Version du système |
| `cls` | Efface l'écran |
| `echo <texte>` | Affiche un texte |
| `color <fg> <bg>` | Change la couleur (0-15) |
| `mem` | Infos mémoire (affichage basique) |
| `dir` | Liste le répertoire (placeholder tant que le FS n'est pas implémenté) |
| `type <nom>` | Affiche un fichier (placeholder) |
| `date` | Affiche la date (placeholder) |
| `time` | Affiche l'heure (placeholder) |
| `pause` | Attend une touche |
| `gui` | Mode/démo graphique (expérimental) |
| `reboot` | Redémarre le système |
| `halt` | Arrêt complet |

> Remarque : `dir/type/date/time` sont des stubs en attendant le driver disque + le système de fichiers.

---

## Architecture actuelle

```
boot/boot.asm       → MBR 512 octets : charge le kernel (secteurs 2..64), GDT, passage en mode protégé 32-bit
kernel/entry.asm    → Point d'entrée 32-bit, appelle kmain()
kernel/kernel.c     → kmain(), utilitaires string/mémoire (sans libc)
shell/shell.c       → Shell interactif, découpe des arguments, dispatch des commandes
commands/*.c        → Commandes internes du shell
drivers/vga.c       → Texte VGA 80x25, scroll, couleurs, curseur
drivers/keyboard.c  → Clavier PS/2 (polling port 0x60)
linker.ld           → Kernel lié/chargé à l'adresse physique 0x10000
Makefile            → Construit boot.bin + kernel.bin → bos.img (image floppy 1.44 Mo)
```

### Limites connues (intentionnelles à ce stade)
- Pas d'**IDT** : pas d'exceptions/IRQ gérées proprement (pas de PIT, clavier en polling).
- Pas d'**allocateur mémoire** (`kmalloc`) ni de **pagination**.
- Pas de **driver disque** en mode protégé (le boot utilise le BIOS INT 13h en mode réel uniquement).
- Pas de **système de fichiers** ni de chargement d'exécutables.
- Pas de **multitâche** / appels système.

---

## Feuille de route

La feuille de route détaillée est dans [`doc/roadmap-dos.md`](doc/roadmap-dos.md).  
Vue d'architecture : [`doc/ARCHITECTURE_OVERVIEW.md`](doc/ARCHITECTURE_OVERVIEW.md).

Résumé des phases :

1. **CPU & interruptions** : GDT stabilisée, IDT, ISR/exceptions, PIC, PIT, clavier IRQ.
2. **Mémoire (A)** : allocateur physique (bitmap) + heap kernel (`kmalloc`/`kfree`).
3. **Stockage** : driver ATA PIO + FAT12 (prioritaire sur FAT32, image 1.44 Mo).
4. **Appels système** : interface style `INT 21h` (ABI 32-bit protégée, définie explicitement).
5. **Exécutables** : format binaire 32-bit simple + loader + retour shell.
6. **Mémoire (B)** : pagination / mémoire virtuelle.
7. **Multitâche** : PCB, scheduler round-robin, commutation de contexte.
8. **Shell & DX** : commandes branchées sur le FS/processus, amélioration debug.

---

## Inspiré de MS-DOS

- **Bootloader MBR 512 octets** → similaire au boot sector DOS.
- **Shell avec dispatch de commandes** → esprit `COMMAND.COM`.
- **API cible style INT 21h** → compatibilité conceptuelle (pas binaire DOS 16-bit).
- **Cible technique BOS** : noyau 32-bit protégé (contrairement aux programmes DOS réels en mode réel 16-bit).

## Licence

Voir [LICENSE](LICENSE).
