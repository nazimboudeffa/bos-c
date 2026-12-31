# BOS — Vue d'architecture

**BOS (Basic Operating System)** est un mini-système d'exploitation x86 écrit en C et assembleur, inspiré de MS-DOS, conçu pour booter sous QEMU.

## Objectif technique

Construire un noyau 32-bit protégé, simple mais cohérent, avec :
- boot maison (MBR),
- drivers de base (écran/clavier),
- shell interactif,
- puis progressivement : interruptions, mémoire, FS, syscalls, exécutables, multitâche.

> Important : BOS vise une **API style DOS** (ex. `INT 21h`) en **mode protégé 32-bit**. Ce n'est pas un objectif de compatibilité binaire avec les programmes DOS 16-bit réels.

---

## Structure du dépôt

```
boot/        Bootloader MBR (assembleur 16-bit)
kernel/      Point d'entrée 32-bit + noyau C
shell/       Boucle REPL du shell
commands/    Commandes internes (une fonction par commande)
drivers/     VGA texte et clavier PS/2
doc/         Documentation et feuille de route
linker.ld    Layout mémoire du kernel
Makefile     Build de bos.img
```

---

## État actuel (implémenté)

### Boot (`boot/boot.asm`)
- Exécuté en mode réel (BIOS), chargé à `0x7C00`.
- Affiche un message de boot.
- Charge le kernel depuis le disque via BIOS `INT 13h` (secteurs 2..64) vers `0x10000`.
- Installe une GDT minimale (code/data).
- Active le mode protégé (bit PE de CR0) puis saute en 32-bit.
- MBR signé `0xAA55`.

### Entrée kernel (`kernel/entry.asm`)
- Code 32-bit.
- Appelle `kmain()` puis halt en boucle si retour.

### Noyau (`kernel/kernel.c`)
- Initialise VGA et clavier.
- Affiche la bannière BOS.
- Lance `shell_run()`.
- Fournit des utilitaires sans libc : `kstrlen`, `kstrcmp`, `kstrncmp`, `kstrcpy`, `kmemset`, `kputs`, `kputchar`.

### Shell (`shell/shell.c`) et commandes (`commands/`)
- Prompt `BOS>`.
- Lecture ligne (buffer 128 chars), découpe argv/argc.
- Dispatch vers une table de commandes.
- Commandes présentes : `help`, `ver`, `cls`, `echo`, `color`, `mem`, `dir`, `type`, `date`, `time`, `pause`, `gui`, `reboot`, `halt`.
- Certaines commandes sont des placeholders (FS/RTC non implémentés).

### Drivers
- `drivers/vga.c` : affichage texte 80x25 en mémoire `0xB8000`, couleurs, scroll, curseur.
- `drivers/keyboard.c` : lecture PS/2 par polling (`port 0x60`).

### Build / exécution
- `Makefile` produit `boot/boot.bin` + `kernel.bin` puis une image floppy `bos.img` (1.44 Mo).
- `linker.ld` place le kernel à l'adresse physique `0x10000`.

---

## Carte mémoire (actuelle, simplifiée)

```
0x00007C00  Bootloader (512 octets, chargé par le BIOS)
0x00010000  Kernel (code + données + BSS) chargé par le bootloader
0x00090000  Sommet de pile initiale (ESP au passage en mode protégé)
0x000B8000  Mémoire vidéo texte VGA
```

> Cette carte est provisoire. L'introduction d'un allocateur, puis de la pagination, demandera une carte mémoire explicite (zones réservées/libres).

---

## Flux d'exécution

```text
BIOS
  -> boot/boot.asm (mode réel, MBR)
      -> charge kernel via INT 13h
      -> configure GDT
      -> passe en mode protégé
  -> kernel/entry.asm (_start, 32-bit)
      -> kernel/kernel.c (kmain)
          -> init VGA + clavier
          -> shell_run()
              -> lecture commande
              -> dispatch commands/*
```

---

## Limites actuelles

- Pas d'IDT / gestion d'exceptions / IRQ (PIC/PIT non configurés).
- Clavier en polling (pas d'IRQ1).
- Pas d'allocateur mémoire (`kmalloc`) ni de pagination.
- Pas de driver disque en mode protégé (ATA PIO absent).
- Pas de système de fichiers (FAT12 non implémenté).
- Pas d'appels système ni de loader d'exécutables.
- Pas de multitâche.

Ces limites sont normales pour ce stade ; elles définissent la suite du travail.

---

## Architecture cible (incrémentale)

```text
Applications / commandes externes (32-bit)
              |
          INT 21h (ABI BOS)
              |
+------------------------------+
|            Kernel            |
|  shell | loader | syscalls   |
|  task/scheduler | memory     |
|  VFS/FAT12 | drivers         |
|  IDT/ISR/IRQ | PMM/paging    |
+------------------------------+
              |
           Matériel (QEMU/PC)
```

### Cibles par sous-système
- **Interruptions** : IDT + exceptions CPU + PIC remappé + PIT + IRQ clavier.
- **Mémoire** : PMM bitmap + heap kernel, puis pagination (identity map puis isolation).
- **Stockage** : ATA PIO + FAT12 (adapté à l'image 1.44 Mo), abstraction FS.
- **Syscalls** : dispatcher `INT 21h` avec ABI 32-bit définie.
- **Exécutables** : format binaire plat 32-bit (pas `.COM` DOS 16-bit).
- **Multitâche** : PCB + round-robin + context switch (d'abord ring 0).

Voir la feuille de route détaillée : [`doc/roadmap-dos.md`](roadmap-dos.md).
