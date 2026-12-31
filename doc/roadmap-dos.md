# Roadmap BOS — vers un mini-OS type DOS

> Cette roadmap remplace/clarifie la version précédente. Elle est alignée avec l'état réel du dépôt : **kernel 32-bit en mode protégé**, image floppy 1.44 Mo (`bos.img`), shell interne déjà présent.

## Principes

- **Incrémental et testable** : chaque jalon doit booter sous QEMU.
- **Dépendances explicites** : pas de multitâche avant timer/IDT/mémoire, pas de FS avant driver disque.
- **Réaliste pour BOS** : viser une API *style DOS* en 32-bit protégé, pas la compatibilité binaire DOS 16-bit.
- **Simplicité d'abord** : bump/bitmap avant buddy, FAT12 avant FAT32, binaire plat 32-bit avant ELF.

---

## État actuel (déjà fait)

- [x] Boot MBR 512 octets (`boot/boot.asm`) avec signature `0xAA55`.
- [x] Chargement du kernel depuis le disque (INT 13h, mode réel).
- [x] Mise en place d'une GDT minimale + passage en mode protégé 32-bit.
- [x] Entrée kernel 32-bit (`kernel/entry.asm`) → `kmain()`.
- [x] Drivers basiques : VGA texte 80x25, clavier PS/2 en polling.
- [x] Shell interactif + commandes internes (`help`, `ver`, `cls`, `echo`, `color`, `mem`, `dir`, `type`, `date`, `time`, `pause`, `gui`, `reboot`, `halt`).
- [x] Image disque bootable `bos.img` (2880 secteurs, 1.44 Mo).

---

## Phase 1 — CPU & interruptions (priorité haute)

**Objectif** : rendre le système stable et observable (exceptions + IRQ).

- [ ] Revoir/figer la GDT (code/data kernel, TSS plus tard).
- [ ] Implémenter l'IDT (`kernel/idt.c/h`, stubs ASM ISR/IRQ).
- [ ] Gérer les exceptions CPU (0..31) avec affichage d'état (panic lisible).
- [ ] Remapper le PIC (8259) pour éviter les conflits d'IRQ.
- [ ] Brancher le PIT (IRQ0) pour un tick horloge.
- [ ] Passer le clavier en IRQ1 (garder le polling en fallback/debug).

**Critère de done** : une division par zéro affiche une panic propre ; le timer incrémente un compteur ; une touche déclenche l'IRQ clavier.

**Fichiers pressentis** : `kernel/idt.c`, `kernel/idt.h`, `kernel/isr.asm`, `kernel/pic.c`, `kernel/pit.c`.

---

## Phase 2 — Mémoire A (fondations)

**Objectif** : pouvoir allouer des buffers/kernel objects.

- [ ] Définir la carte mémoire (zones kernel/réservées/libres).
- [ ] Allocateur physique de frames (bitmap simple).
- [ ] Heap kernel : `kmalloc`/`kfree` minimal (bump puis free-list simple).
- [ ] Fonctions utilitaires (`kmemcpy`, `kmemcmp`, etc.) si besoin.

**Critère de done** : le kernel peut allouer/libérer des blocs sans corrompre l'état.

**Fichiers pressentis** : `kernel/pmm.c`, `kernel/pmm.h`, `kernel/heap.c`, `kernel/heap.h`.

---

## Phase 3 — Stockage & système de fichiers

**Objectif** : lire des fichiers depuis l'image disque en mode protégé.

- [ ] Driver bloc ATA PIO (lecture secteurs) — nécessaire car BIOS INT 13h non utilisable en protected mode.
- [ ] FAT12 en lecture (BPB, FAT, répertoire racine, fichiers) — **format naturel pour une image 1.44 Mo**.
- [ ] Couche d'API minimale : `fs_open`, `fs_read`, `fs_close`, `fs_list`.
- [ ] Brancher `dir` / `type` sur le vrai FS.

**Pourquoi FAT12 avant FAT32 ?** `bos.img` fait 1.44 Mo (floppy). FAT12 est plus simple et correspond au média. FAT32 pourra venir plus tard avec une image plus grande et une abstraction FS.

**Critère de done** : `dir` liste le contenu réel de l'image ; `type README.TXT` affiche un fichier.

**Fichiers pressentis** : `drivers/ata.c`, `drivers/ata.h`, `fs/fat12.c`, `fs/fat12.h`, `fs/vfs.c` (optionnel).

---

## Phase 4 — Appels système style INT 21h

**Objectif** : une interface noyau stable pour le shell et les programmes.

- [ ] Définir l'ABI BOS (registres, codes d'erreur, conventions de chaînes/buffers).
- [ ] Dispatcher `INT 21h` (ou équivalent) côté kernel.
- [ ] Implémenter un sous-ensemble initial :
  - `AH=01h` lire un caractère
  - `AH=02h` écrire un caractère
  - `AH=09h` afficher une chaîne
  - `AH=3Dh/3Fh/3Eh` ouvrir/lire/fermer fichier
  - `AH=4Ch` terminer un programme (retour shell)

**Note** : c'est une API **inspirée de MS-DOS**, pas une compatibilité binaire DOS. Les programmes DOS réels (16-bit real mode) ne sont pas la cible.

**Critère de done** : une commande/programme utilisateur appelle les services via l'interruption.

**Fichiers pressentis** : `kernel/syscall.c`, `kernel/syscall.h`, handler dans `isr.asm`.

---

## Phase 5 — Chargement d'exécutables externes

**Objectif** : exécuter un programme chargé depuis le FS.

- [ ] Définir un format simple **binaire plat 32-bit** (ex. `.BIN`, point d'entrée fixe, convention de retour).
- [ ] Créer un loader (lit le fichier, copie en mémoire, prépare la pile/registre, saute).
- [ ] Gérer le retour au shell (`exit`).
- [ ] (Optionnel plus tard) ELF32 minimal.

**Décision importante** : ne pas viser les `.COM` DOS 16-bit tant que le noyau reste en 32-bit protégé (incompatibilité de mode CPU). Une émulation v8086 est possible mais coûteuse.

**Critère de done** : `run hello.bin` charge et exécute un programme depuis l'image disque.

**Fichiers pressentis** : `kernel/loader.c`, `kernel/loader.h`, `user/` (programmes exemples).

---

## Phase 6 — Mémoire B (pagination / mémoire virtuelle)

**Objectif** : isolation et bases solides pour le multitâche.

- [ ] Activer la pagination (identity mapping du kernel au départ).
- [ ] Gérer les page faults proprement (handler IDT).
- [ ] Séparer espaces kernel/utilisateur (préparation ring 3).
- [ ] TSS pour la future bascule ring 3.

**Critère de done** : le kernel tourne avec pagination active ; un page fault donne un diagnostic clair.

**Fichiers pressentis** : `kernel/paging.c`, `kernel/paging.h`, `kernel/tss.c`.

---

## Phase 7 — Multitâche basique

**Objectif** : plusieurs tâches kernel coopératives/préemptives simples.

- [ ] Structure PCB (PID, état, registres, pile, pointeur page directory).
- [ ] Ordonnanceur round-robin piloté par le PIT.
- [ ] Commutation de contexte (ASM).
- [ ] États : ready / running / blocked / terminated.
- [ ] Syscalls/process: `yield`, `exit`, `sleep` (optionnel).

**Modèle initial** : tâches kernel ring 0. Le passage en ring 3 viendra après pagination + TSS + syscalls robustes.

**Critère de done** : deux tâches alternent (ex. compteur + shell) sans corruption de pile.

**Fichiers pressentis** : `kernel/task.c`, `kernel/task.h`, `kernel/switch.asm`.

---

## Phase 8 — Shell & qualité (continu)

- [ ] Compléter `date/time` (RTC).
- [ ] Compléter `mem` (stats PMM/heap réelles).
- [ ] `dir/type` basés sur le FS réel.
- [ ] Commandes process (`ps`, `kill`) quand le multitâche existe.
- [ ] Meilleurs messages d'erreur, historique, auto-complétion (optionnel).
- [ ] Scripts de debug QEMU/GDB (`-s -S`, symboles).

---

## Backlog / plus tard

- FAT16/FAT32 (avec image disque plus grande).
- ELF32 loader.
- Ring 3 + isolation userland.
- Driver clavier plus complet (layouts, modifieurs).
- VFS, pipes, redirections.
- Mode v8086 (seulement si objectif de compatibilité DOS 16-bit).
- Réseau, PCI, USB, AHCI (hors scope court terme).

---

## Jalons recommandés (ordre d'implémentation)

```
IDT + ISR + PIC + PIT
        -> PMM + kmalloc
        -> ATA PIO + FAT12
        -> INT 21h minimal
        -> loader binaire 32-bit
        -> pagination
        -> multitâche round-robin
```

Cet ordre minimise les blocages : on obtient tôt un kernel déboggable, puis du stockage, puis des programmes, puis l'isolation/multitâche.
