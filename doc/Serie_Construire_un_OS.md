# Série : Construire un système d'exploitation de zéro

> **Objectif :** construire progressivement un petit OS capable de démarrer, gérer la mémoire, lancer plusieurs tâches et proposer un shell interactif.

Chaque article contient :

- 📖 Un cours
- 🔍 Des explications
- 💻 Du code
- 🧩 Un exercice
- ⭐ Un défi

---

# Blog #0 — Qu'est-ce qu'un système d'exploitation ?

## Le cours

Avant d'écrire une seule ligne de code, il faut comprendre ce qu'est réellement un OS.

Un système d'exploitation est un programme qui :

- démarre après le BIOS/UEFI
- contrôle le processeur
- gère la mémoire
- communique avec les périphériques
- lance des programmes
- protège les applications entre elles

Le noyau (Kernel) est le cœur du système.

```text
Applications
      ↑
     Shell
      ↑
Appels système
      ↑
+----------------------+
|      Kernel          |
|----------------------|
| Drivers              |
| Mémoire              |
| Processus            |
| Interruptions        |
| Système de fichiers  |
+----------------------+
      ↑
   Matériel
```

### Exercice

Dessinez cette architecture et expliquez pourquoi Windows, Linux et macOS possèdent tous un Kernel.

---

# Blog #1 — Le Bootloader

Le Bootloader ne fait **pas** partie du Kernel. Il est chargé par le BIOS puis charge le noyau.

```text
BIOS
 ↓
Bootloader
 ↓
Kernel
```

**Exercice :** créer un secteur de boot qui affiche **Hello OS**.

---

# Blog #2 — Le premier Kernel

Créer votre premier noyau :

```c
void kernel_main(void)
{
    while (1) {
    }
}
```

**Exercice :** afficher `Kernel loaded !`.

---

# Blog #3 — Les interruptions

Comprendre les interruptions, l'IDT, les IRQ et les exceptions.

```text
Instruction
↓
Instruction
↓
Interruption
↓
Routine
↓
Retour
```

**Exercice :** créer une interruption personnalisée.

---

# Blog #4 — Driver VGA

Découvrir la mémoire vidéo `0xB8000`.

**Exercice :** écrire une fonction `kprint("Bonjour");`.

---

# Blog #5 — Driver clavier

Comprendre les scancodes, IRQ1 et le buffer clavier.

**Exercice :** afficher chaque touche pressée.

---

# Blog #6 — Gestion de la mémoire

Découvrir la mémoire physique, virtuelle, la pagination et l'allocation.

**Exercice :** créer un mini `malloc`.

---

# Blog #7 — Les processus

Créer une structure PCB contenant les registres, le PID et l'état.

**Exercice :** créer trois processus A, B et C.

---

# Blog #8 — L'ordonnanceur

Implémenter un ordonnanceur Round Robin.

```text
A → B → C → A → B
```

**Exercice :** simuler un quantum de 10 ms.

---

# Blog #9 — Les appels système

Créer une interface entre les applications et le noyau.

```text
Application
↓
sys_write()
↓
Kernel
↓
Driver VGA
```

**Exercice :** implémenter `sys_print()`.

---

# Blog #10 — Le Shell

Le Shell utilise les drivers, les appels système et les processus.

**Exercice :** implémenter les commandes :

- help
- ver
- clear
- mem
- reboot

---

# Blog #11 — Le système de fichiers

Comprendre secteurs, clusters et FAT.

**Exercice :** créer la commande `ls`.

---

# Blog #12 — Lancer un programme

Le Shell charge un exécutable, crée un processus, alloue la mémoire et démarre son exécution.

Commande :

```text
run hello.bin
```

---

# Blog #13 — Aller plus loin

- Multitâche préemptif
- ELF Loader
- FAT32
- PIT
- Ring 3
- PCI
- AHCI
- USB
- Réseau

---

# Progression complète

```text
BIOS
 ↓
Bootloader
 ↓
Premier Kernel
 ↓
Interruptions
 ↓
Drivers (VGA, clavier)
 ↓
Gestion mémoire
 ↓
Processus
 ↓
Ordonnancement
 ↓
Appels système
 ↓
Shell
 ↓
Système de fichiers
 ↓
Applications
```
