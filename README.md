# Régie

**Toute la régie son dans une seule appli** : préparation du patch et des consoles, pilotage du spectacle depuis un iPad, musique d'entracte, QLab, Smaart, HF, OSC…

> 🎛️ **Je cherche des testeurs !** Régie est en cours de développement. Si tu es technicien·ne son (ou lumière, ou régie générale) et que tu veux l'essayer en vrai, en répétition ou en concert, télécharge-la et dis-moi ce qui marche, ce qui coince et ce qui manque. Chaque retour compte.

## Télécharger

Les versions sont dans **[Releases](../../releases)** :

| Ordinateur | Fichier |
|---|---|
| Mac avec puce Apple (M1, M2, M3, M4…) | `Regie-…-Mac-AppleSilicon.zip` |
| Mac Intel | `Regie-…-Mac-Intel.zip` |
| PC Windows 10 / 11 | `Regie-…-Windows-x64.zip` |

L'iPad n'a rien à installer : il se lie à l'ordinateur par un QR code (menu **Régie › Lier un iPad**), puis **Partager › Sur l'écran d'accueil** dans Safari.

**Mises à jour automatiques** : une fois installée, Régie vérifie à chaque lancement s'il existe une nouvelle version, la télécharge en arrière-plan et propose de redémarrer. Pendant un spectacle, choisis « À la fermeture de Régie » : rien ne change avant que tu quittes l'appli. Sans internet, Régie fonctionne normalement.

## Installer

### Mac
1. Double-clique le zip, puis glisse **Régie** dans le dossier **Applications**.
2. Premier lancement : l'appli n'est pas signée par Apple, macOS la bloque une fois. Ouvre **Réglages Système › Confidentialité et sécurité**, puis tout en bas **Ouvrir quand même**.
3. Si macOS dit que l'appli est « endommagée », tape dans le Terminal : `xattr -dr com.apple.quarantine /Applications/Regie.app`, puis rouvre-la.
4. Autorise l'accès au **réseau local** (consoles, iPads).

### Windows
1. Clic droit sur le zip › **Extraire tout…**, dans un dossier à toi (par exemple `Documents\Régie`).
2. Lance **Regie.exe**. Si Windows SmartScreen s'affiche : **Informations complémentaires › Exécuter quand même**.
3. Autorise Régie sur les **réseaux privés** quand le pare-feu le demande.

Tes réglages et tes données restent sur ton ordinateur (rien n'est envoyé en ligne). **Cmd+S** (Ctrl+S sur PC) enregistre à tout moment une sauvegarde complète `.regie`, par exemple sur une clé USB.

## Donner un retour

👉 **[Ouvrir un retour](../../issues/new)** (il faut un compte GitHub, gratuit).

Le plus utile :
- ce que tu faisais, sur quel matériel (console, Mac/PC, iPad…) ;
- ce qui s'est passé, et ce que tu attendais ;
- une capture d'écran si possible ;
- la version de Régie (menu **Régie › À propos de Régie**).

Les idées de fonctions sont aussi les bienvenues.

---

Ce dépôt contient seulement les versions prêtes à installer. Le code source n'est pas public. Régie est gratuite pendant la phase de test. © Gabin.
