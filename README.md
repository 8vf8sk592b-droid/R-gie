# Showdesk · bêta publique

**Toute la régie son dans une seule appli** : préparation du patch et des consoles, pilotage du spectacle depuis un iPad, musique d'entracte, QLab, Smaart, HF, OSC…

> 🎛️ **La bêta publique est ouverte !** Showdesk est gratuite pendant la bêta. Tu es technicien·ne son, lumière ou régisseur·se ? Télécharge-la, essaie-la en répétition ou en concert, et dis-moi ce qui marche, ce qui coince et ce qui manque. Chaque retour fait avancer l'appli.

## Ce que fait Showdesk

- **Préparation** : patch commun façon tableur (micros, pieds, entrées/sorties), import des fiches techniques, impression par groupe, envoi des voies vers la console (Yamaha DM7, Behringer Wing, Allen & Heath dLive…).
- **Spectacle** : une page sur iPad avec QLab, la musique (Musique ou Spotify), Smaart, les micros HF, des boutons OSC, un minuteur de show.
- **Outils** : calcul délai / distance / fréquence, sauvegarde complète sur clé USB (Cmd+S).

## C'est une bêta

- Certaines fonctions n'ont pas encore été essayées sur tout le matériel : **teste en répétition avant de t'en servir en spectacle.**
- L'appli n'est pas signée par Apple ni par Microsoft (développeur indépendant) : ton ordinateur te demandera une confirmation au premier lancement (voir Installer).
- Les mises à jour arrivent souvent. Showdesk les cherche **uniquement à son ouverture**, jamais pendant un spectacle.

## Télécharger

Les versions sont dans **[Releases](../../releases)** :

| Ordinateur | Fichier |
|---|---|
| Mac avec puce Apple (M1, M2, M3, M4…) | `Showdesk-…-Mac-AppleSilicon.zip` |
| Mac Intel | `Showdesk-…-Mac-Intel.zip` |
| PC Windows 10 / 11 | `Showdesk-…-Windows-x64.zip` |

Showdesk s'appelait **Régie** jusqu'en décembre 2026 : les fichiers de la 0.6 sont encore nommés `Regie-…`. Si tu as déjà Régie, rien à refaire : la mise à jour automatique la renomme en Showdesk et garde tous tes réglages.

L'iPad n'a rien à installer : il se lie à l'ordinateur par un QR code (menu **Showdesk › Lier un iPad**), puis **Partager › Sur l'écran d'accueil** dans Safari.

**Mises à jour automatiques** : à son ouverture, Showdesk regarde s'il existe une nouvelle version, la télécharge et propose de redémarrer (ou de l'installer en quittant). Pendant qu'elle tourne, elle ne vérifie rien. Sans internet, elle fonctionne normalement.

## Installer

### Mac
1. Double-clique le zip, puis glisse **Showdesk** dans le dossier **Applications**.
2. Premier lancement : l'appli n'est pas signée par Apple, macOS la bloque une fois. Ouvre **Réglages Système › Confidentialité et sécurité**, puis tout en bas **Ouvrir quand même**.
3. Si macOS dit que l'appli est « endommagée », tape dans le Terminal : `xattr -dr com.apple.quarantine /Applications/Showdesk.app`, puis rouvre-la.
4. Autorise l'accès au **réseau local** (consoles, iPads).

### Windows
1. Clic droit sur le zip › **Extraire tout…**, dans un dossier à toi (par exemple `Documents\Showdesk`).
2. Lance **Showdesk.exe**. Si Windows SmartScreen s'affiche : **Informations complémentaires › Exécuter quand même**.
3. Autorise Showdesk sur les **réseaux privés** quand le pare-feu le demande.

Tes réglages et tes données restent sur ton ordinateur. Seule exception : à l'ouverture, Showdesk lit le numéro de la dernière version sur GitHub (voir [Confidentialité](CONDITIONS.md#confidentialité)). **Cmd+S** (Ctrl+S sur PC) enregistre à tout moment une sauvegarde complète `.regie`, par exemple sur une clé USB.

## Donner un retour

👉 **[Ouvrir un retour](../../issues/new)** (il faut un compte GitHub, gratuit).

Le plus utile :
- ce que tu faisais, sur quel matériel (console, Mac/PC, iPad…) ;
- ce qui s'est passé, et ce que tu attendais ;
- une capture d'écran si possible ;
- la version de Showdesk (menu **Showdesk › À propos de Showdesk**).

Les idées de fonctions sont aussi les bienvenues, et les questions vont dans **[Discussions](../../discussions)**.

---

Ce dépôt contient seulement les versions prêtes à installer ; le code source n'est pas public. En téléchargeant Showdesk, tu acceptes les [conditions de la bêta](CONDITIONS.md). © Gabin.
