# Lab 11 — Instrumentation dynamique avec Frida sur Android

## Objectif

Ce TP couvre l'installation, le déploiement et l'utilisation de Frida pour analyser et contourner les mécanismes de détection root dans une application Android. L'application cible est **OWASP MAS Uncrackable Level 2** (`owasp.mstg.uncrackable2`), une application volontairement vulnérable conçue pour la formation en sécurité mobile.

---

## Environnement

| Composant | Détails |
|---|---|
| Système hôte | Windows (PowerShell) |
| Émulateur Android | AVD via Android Studio |
| ADB | Android Debug Bridge |
| Frida (client) | Installé sur l'hôte via pip |
| frida-server | Déployé sur l'émulateur Android |
| Application cible | owasp.mstg.uncrackable2 (Uncrackable Level 2) |

---

## Architecture du lab

```
[Hôte Windows]
    │
    ├── frida (client Python)
    ├── frida-trace
    └── ADB
         │
         └──> [Émulateur Android]
                   │
                   ├── frida-server (exécuté en root)
                   └── owasp.mstg.uncrackable2 (application cible)
```

Frida communique avec frida-server via USB/ADB. Le serveur tourne sur l'émulateur avec des privilèges élevés, permettant à Frida d'intercepter les couches Java et native de l'application cible en temps réel.

---

## Partie 1 — Installation et vérification

### Commandes

```powershell
frida --version
python -c "import frida; print(frida.__version__)"
adb devices
```

### frida --version

<p align="center">
  <img width="709" height="80" alt="image" src="https://github.com/user-attachments/assets/c121332f-de6a-4236-8bf8-4ec33804b8a3" />

</p>

<p align="center">
  <em>Figure 1 — Vérification de la version Frida CLI installée.</em>
</p>


### Détection de l'appareil via ADB

<p align="center">
  <img width="713" height="68" alt="image" src="https://github.com/user-attachments/assets/5eb4d491-d8da-4836-8bc7-f4ca5bd4f4fa" />

</p>

<p align="center">
  <em>Figure 3 — ADB confirme que l'émulateur Android est connecté et accessible.</em>
</p>

---

## Partie 2 — Déploiement de frida-server et visibilité des applications

### Objectif

Déployer frida-server sur l'émulateur et vérifier que Frida peut lister les applications en cours d'exécution, dont l'application cible.

### Commandes

```powershell
# Sur l'émulateur via ADB shell (en root)
adb shell
su
./frida-server &

# Sur l'hôte
frida-ps -Uai
frida-ps -Uai | Select-String -Pattern "root,beer,checker"
```

### frida-server en cours d'exécution sur l'émulateur

<p align="center">
 <img width="841" height="44" alt="image" src="https://github.com/user-attachments/assets/f181d162-ac72-4c4c-829d-89963e7a7760" />

</p>

<p align="center">
  <em>Figure 4 — frida-server démarré sur l'émulateur Android avec les privilèges root.</em>
</p>

### Liste des applications via frida-ps

<p align="center">
   <img width="682" height="195" alt="image" src="https://github.com/user-attachments/assets/27ee6e4f-2bec-4a06-8175-96f97069afc2" />

</p>

<p align="center">
  <em>Figure 5 — frida-ps -Uai listant les applications actives, dont la cible owasp.mstg.uncrackable2.</em>
</p>

`frida-ps -Uai` se connecte à l'appareil USB et liste toutes les applications installées avec leurs PIDs. Le paquet cible `owasp.mstg.uncrackable2` est identifié dans la sortie.

---

## Partie 3 — Bypass Java

### Objectif

Neutraliser la détection root au niveau Java dans Uncrackable Level 2 à l'aide d'un script Frida qui intercepte les méthodes concernées et force leurs valeurs de retour.

### Méthodes de détection root ciblées

- `android.os.Build.TAGS` — vérifie la présence de `test-keys` indiquant une ROM personnalisée
- `java.io.File.exists()` — vérifie la présence des binaires su
- `java.lang.Runtime.exec()` — tente d'exécuter su
- `sg.vantagepoint.a.c` — classe de détection root spécifique à l'application

### Commandes

```powershell
adb shell am force-stop owasp.mstg.uncrackable2
frida -U -f owasp.mstg.uncrackable2 -l bypass_uncrackable2.js
```

### État avant bypass — dialog "Root detected!"

<p align="center">
  <img width="438" height="795" alt="image" src="https://github.com/user-attachments/assets/dc59c033-5d8e-4e9b-a9d1-650713b96bf6" />

</p>

<p align="center">
  <em>Figure 6 — L'application détecte l'environnement rooté et affiche une alerte avant le bypass.</em>
</p>

### Logs Frida et état après bypass

<p align="center">
  <img width="945" height="880" alt="image" src="https://github.com/user-attachments/assets/38beb1b7-917f-43da-9492-0ed21c972b80" />

</p>

<p align="center">
  <em>Figure 7 — Logs Frida confirmant que les hooks de détection root sont actifs et que le bypass est opérationnel.</em>
</p>

Le script intercepte les méthodes Java responsables de la détection root et remplace leurs valeurs de retour. Les entrées `[+]` dans la console Frida confirment que chaque hook est déclenché à l'exécution. 
<img width="442" height="942" alt="image" src="https://github.com/user-attachments/assets/d98729e0-8936-440a-8be4-0fc63edff824" />

Après injection, le dialog "Root detected!" n'apparaît plus.

---

## Partie 4 — Analyse native avec frida-trace

### Objectif

Utiliser `frida-trace` pour identifier les appels système natifs invoqués lors de la détection root au niveau C/libc.

### Commande

```powershell
frida-trace -U -f owasp.mstg.uncrackable2 -i "access" -i "open" -i "openat" -i "stat" -i "lstat" -i "fopen"
```

### Sortie de frida-trace

<p align="center">
  <img width="945" height="657" alt="image" src="https://github.com/user-attachments/assets/108b9b57-5a7c-4081-8507-8f7f959309ea" />

</p>

<p align="center">
  <em>Figure 8 — frida-trace capturant les appels natifs effectués par l'application lors du root check.</em>
</p>

`frida-trace` génère automatiquement des stubs JavaScript pour chaque fonction interceptée. La trace révèle quels appels natifs sont utilisés par l'application pour sonder le système de fichiers à la recherche d'indicateurs root (ex. `/system/bin/su`, `/system/xbin/su`, `/proc/mounts`).

---

## Partie 5 — Adaptation de bypass_native.js

### Objectif

Adapter les stubs générés par `frida-trace` dans `bypass_native.js` pour intercepter les appels natifs et bloquer l'accès aux chemins suspects liés au root.

### Chemins bloqués

```
/system/bin/su
/system/xbin/su
/sbin/su
/system/bin/busybox
/system/xbin/busybox
/proc/mounts
/proc/self/mounts
```

### Commande

```powershell
frida -U -f owasp.mstg.uncrackable2 -l bypass_uncrackable2.js -l bypass_native.js
```

### Logs de blocage natif

<p align="center">
  <img width="945" height="938" alt="image" src="https://github.com/user-attachments/assets/dde711e2-e714-4dcb-b5f1-60a6d7455a1c" />

</p>

<p align="center">
  <em>Figure 9 — Logs du bypass natif montrant les tentatives d'accès bloquées sur les chemins liés au root.</em>
</p>

Le script adapté intercepte les appels à `access()`, `open()`, `openat()`, `stat()`, `lstat()` et `fopen()`. Lorsque le chemin cible correspond à un indicateur root connu, l'appel est bloqué et un message `[+] Blocked` est journalisé.

---
Masquer quelques anti‑Frida basiques (optionnel)

<img width="945" height="931" alt="image" src="https://github.com/user-attachments/assets/ed8c7e2c-c64a-495f-94a3-a55828d92ddc" />


## Récapitulatif des résultats

| Partie | Éléments demandés | Statut |
|---|---|---|
| Installation et vérification | frida --version, module Python Frida, adb devices | Validé |
| Déploiement et visibilité | frida-server, frida-ps -Uai, au moins 3 applications identifiées | Validé |
| Bypass Java | État avant/après, logs Frida, neutralisation du root check | Validé |
| Trace native | frida-trace, appels natifs identifiés, bypass_native.js, logs [+] Blocked | Validé |

---

## Conclusion

Ce TP a démontré le workflow complet d'instrumentation dynamique d'une application Android avec Frida. En partant de la configuration de l'environnement et du déploiement de frida-server, le lab a couvert le bypass de la détection root aussi bien au niveau Java qu'au niveau natif dans OWASP Uncrackable Level 2.

Points clés retenus :

- Frida permet d'intercepter en temps réel les méthodes Java et les fonctions libc natives sans modifier l'APK.
- Les vérifications root Java peuvent être neutralisées en remplaçant les valeurs de retour des méthodes via `Java.use()`.
- Les vérifications root natives reposent sur des appels au système de fichiers via des fonctions comme `access()` et `stat()`, interceptables avec `Interceptor.attach()`.
- `frida-trace` est un outil efficace pour cartographier rapidement la surface d'attaque native d'une application.
