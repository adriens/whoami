---
name: bsms
url: https://github.com/adriens/bsms
description: "Un PC Linux, un téléphone : ta passerelle SMS."
language: Go
topics: []
stars: 0
created_at: 2026-12-30
updated_at: 2027-01-01
archived: false
has_readme: true
---

# bsms

[![Release](https://img.shields.io/github/v/release/adriens/bsms)](https://github.com/adriens/bsms/releases)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/adriens/bsms/badge)](https://scorecard.dev/viewer/?uri=github.com/adriens/bsms)
[![Docker Pulls](https://img.shields.io/docker/pulls/rastadidi/bsms?logo=docker)](https://hub.docker.com/r/rastadidi/bsms)
[![Docker Image Size](https://img.shields.io/docker/image-size/rastadidi/bsms/latest?logo=docker)](https://hub.docker.com/r/rastadidi/bsms)
[![Spec Kit](https://img.shields.io/badge/Spec%20Kit-spec--driven-6E40C9?logo=github&logoColor=white)](https://github.com/github/spec-kit)

[![Linux](https://img.shields.io/badge/Linux-uniquement-FCC624?logo=linux&logoColor=black)](#installation)
[![BlueZ](https://img.shields.io/badge/BlueZ-requis-0082FC?logo=bluetooth&logoColor=white)](https://github.com/bluez/bluez)
[![obexd](https://img.shields.io/badge/obexd-requis-0082FC?logo=bluetooth&logoColor=white)](https://github.com/bluez/bluez/tree/master/obexd)
[![Bluetooth MAP](https://img.shields.io/badge/Bluetooth%20MAP-profil%20requis-0082FC?logo=bluetooth&logoColor=white)](https://www.bluetooth.com/specifications/specs/message-access-profile-1-4-2/)
[![D-Bus](https://img.shields.io/badge/D--Bus-requis-555555?logo=freedesktop.org&logoColor=white)](https://www.freedesktop.org/wiki/Software/dbus/)
[![godbus](https://img.shields.io/badge/godbus%2Fdbus-v5-00ADD8?logo=go&logoColor=white)](https://github.com/godbus/dbus)
[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](COMPATIBILITE.md)

**Un PC Linux, un téléphone : ta passerelle SMS.**

*Pur Go · Bluetooth · API compatible [SMS Gateway](https://docs.sms-gate.app/)*

bsms envoie et lit les SMS d'un téléphone Android appairé en **Bluetooth** :
ni câble, ni Wi-Fi, ni cloud. Les SMS partent avec la SIM du téléphone.

    bsms → D-Bus → obexd (BlueZ) → Bluetooth MAP → téléphone → SMS

**Linux uniquement** (toute distribution : binaire statique) : bsms s'appuie sur
BlueZ et obexd, absents de macOS, Windows et WSL.

**Téléphones compatibles** : voir [COMPATIBILITE.md](COMPATIBILITE.md) (testé
avec un Samsung Galaxy S23 ; Android 10+ recommandé). Vos retours, même
négatifs, sont les bienvenus.

## Installation

Paquets `.deb` et `.rpm` et archives pour Linux amd64, arm64 et armv7 dans
les [releases GitHub](https://github.com/adriens/bsms/releases) (avec
`checksums.txt`). Les releases sont **immuables** : une version publiée n'est
jamais modifiée ; une correction donne une nouvelle version. Chaque fichier a
une attestation de provenance (SLSA) : il a été construit par le workflow de
release de ce dépôt, à partir du tag.

```bash
gh attestation verify bsms_X.Y.Z_linux_amd64.tar.gz --repo adriens/bsms
```

```bash
sudo apt install ./bsms_X.Y.Z_linux_amd64.deb      # Debian, Ubuntu, Raspberry Pi OS
sudo dnf install ./bsms_X.Y.Z_linux_amd64.rpm      # Fedora, RHEL
```

Les paquets installent `/usr/bin/bsms`, tirent `bluez` et `bluez-obexd`, et
fournissent l'unité utilisateur `bsms-serve.service`
(voir [Service systemd](#service-systemd-utilisateur)).

Avec [Homebrew](https://brew.sh) sur Linux (installer BlueZ et obexd à
part, voir [Appairer le téléphone](#appairer-le-téléphone)) :

```bash
brew install adriens/tap/bsms
brew update && brew upgrade --cask bsms   # mettre à jour
brew uninstall --cask bsms                # désinstaller (la base ~/.config/bsms reste)
```

Image conteneur multi-arch (`bsms serve` par défaut) :
[`docker.io/rastadidi/bsms`](https://hub.docker.com/r/rastadidi/bsms)
(voir [Conteneur](#conteneur-podmanquadlet)).

Depuis les sources (Go et [go-task](https://taskfile.dev)) :

```bash
task install        # ou : task build → bin/bsms
```

## Appairer le téléphone

### 1. Installer BlueZ et obexd

| Distribution | Commande |
|---|---|
| Debian, Ubuntu | `sudo apt install bluez bluez-obexd` |
| Fedora | `sudo dnf install bluez bluez-obexd` |
| Arch | `sudo pacman -S bluez bluez-utils` (obexd est dans `bluez`) |
| NixOS | `hardware.bluetooth.enable = true;` dans `configuration.nix` |

Puis `sudo systemctl enable --now bluetooth`. Le service utilisateur `obex`
démarre à la demande ; `systemctl --user status obex` permet de le vérifier.

### 2. Lancer l'assistant `bsms setup`

Téléphone visible (Réglages → Bluetooth ouvert), puis `bsms setup`. L'assistant
vérifie chaque condition dans l'ordre et guide jusqu'au premier envoi, sans
`sudo` et sous n'importe quel bureau (GNOME, KDE, XFCE…) ou sans bureau :

```text
✓ Service Bluetooth
✓ Service de transfert (obexd)
✓ Adaptateur hci0
✓ Adaptateur allumé
✓ Téléphone : Téléphone de test (AA:BB:CC:••:••:••)
✓ Accès aux messages annoncé
✓ Appareil de confiance
✓ Connecté
✓ Accès aux messages (dossiers : inbox, outbox, sent)
✓ Réseau du téléphone (Démo Télécom, 4/5)

Installation terminée.

Envoyer un SMS de test à +687 00.00.01 ? [O/n]
✓ SMS de test accepté par le téléphone
✓ Réception du SMS de test (7 s)

Essaie :
  bsms inbox
```

- Il allume l'adaptateur, recherche les téléphones proches (`--scan`, 30s par
  défaut ; taper le numéro dès que le téléphone apparaît), appaire en affichant
  le code à comparer, marque le téléphone de confiance, le connecte et teste
  l'accès aux messages. Pendant l'appairage, bsms est l'agent Bluetooth par
  défaut ; celui du bureau reprend la main ensuite.
- Ce qui demande des droits (paquet manquant, service arrêté, Bluetooth
  bloqué) est expliqué avec la commande à lancer pour sa distribution ; Entrée
  revérifie, « n » abandonne.
- Les questions `[o/N]` et `[O/n]` se répondent d'une seule touche, sans
  Entrée (Entrée donne la réponse en majuscule) ; hors terminal, une ligne est
  lue. Les confirmations qui effacent, envoient à un groupe ou valident un code
  d'appairage demandent toujours de taper `o` puis Entrée.
- La fin de l'adresse Bluetooth est toujours masquée (`AA:BB:CC:••:••:••`),
  pour partager la sortie sans l'identifiant du téléphone ; seule la ligne
  `export BSMS_DEVICE=…`, faite pour être copiée, la montre entière (`bsms
  devices` aussi).
- Si l'indicatif du pays (`country`) n'est pas réglé, `setup` le propose
  d'après le réseau du téléphone (hors itinérance), sinon d'après le fuseau
  horaire du poste : `Indicatif du pays, pour les numéros locaux : +33
  (réseau du téléphone). Le garder ? [O/n]`. « n » permet d'en saisir un
  autre (Entrée pour passer) ; `bsms config set country` le change ensuite.
- Si `phone.number` n'est pas réglé, `setup` propose le numéro que donne le
  téléphone (`Numéro de ce téléphone : +687 00.00.01. Le garder ? [O/n]`) ;
  sinon, ou après « n », il le demande (Entrée pour passer, redemandé tant
  qu'il est invalide). Il l'enregistre au format international dans
  `phone.number` (`bsms config set phone.number +687…` pour le changer).
  Passé, une ligne `! Numéro du téléphone : non réglé` le rappelle et la
  question revient au prochain `setup`. Ce numéro n'apparaît ni dans le
  journal, ni dans l'API, ni dans `--json` ; `--mask` et `config get --mask`
  le masquent.
- Installation complète et numéro connu, il propose d'envoyer un SMS de test
  au téléphone lui-même, puis attend sa réception (60 s au plus, sans rien
  écrire dans l'historique : `bsms inbox fetch` le stocke ensuite si la boîte
  est activée). Un résultat inconnu n'est jamais renvoyé. Refusé, l'exemple
  `bsms send "Test appairage bsms"` (ou `bsms send <numéro> …` si le numéro
  n'est pas enregistré) reste dans « Essaie : ».
- Dans un terminal, chaque étape longue (vérification, connexion, test
  d'accès, lecture du réseau, envoi et attente du SMS de test) s'anime ;
  jamais pendant une question, ni hors terminal, ni avec `--json`.
- Il lit enfin le réseau du téléphone : condition facultative, qui ne rend
  jamais l'installation incomplète. Si le service audio réserve le profil
  mains-libres, il propose de le libérer puis reconnecte le téléphone (voir
  [Réseau du téléphone](#réseau-du-téléphone)).
- Relancer `bsms setup` reprend là où il s'était arrêté ; déjà prêt, il se
  contente de le confirmer. Un appairage n'est supprimé qu'après confirmation.
- Hors terminal (ou avec `--json`), il ne pose aucune question et ne modifie
  rien : il indique la première condition manquante (code 1) ou confirme
  l'installation (code 0). `--device MAC` vérifie directement un téléphone
  appairé.

### 3. Ou appairer à la main avec `bluetoothctl`

Téléphone visible (Réglages → Bluetooth ouvert), puis :

```text
$ bluetoothctl
[bluetooth]# power on
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan on
            ... repérer la ligne « Device AA:BB:CC:DD:EE:FF NomDuTéléphone »
[bluetooth]# scan off
[bluetooth]# pair AA:BB:CC:DD:EE:FF      # confirmer le même code sur les deux écrans
[bluetooth]# trust AA:BB:CC:DD:EE:FF
[bluetooth]# connect AA:BB:CC:DD:EE:FF
[bluetooth]# quit
```

### 4. Autoriser l'accès aux messages (Android)

Réglages → Bluetooth → ⚙ à côté du PC → activer **Accès aux messages** (selon
les marques : « Partage des SMS », « Accès aux messages SIM »…). Au premier
`bsms setup` ou `bsms check`, accepter la demande qui s'affiche sur le téléphone. Le nom du
réglage selon les téléphones est recensé dans [COMPATIBILITE.md](COMPATIBILITE.md).

### 5. Vérifier

```bash
bsms devices   # AA:BB:CC:DD:EE:FF  NomDuTéléphone  connecté
bsms check     # AA:BB:CC:DD:EE:FF : accès aux messages OK (dossiers : inbox, outbox, …)
```

### Dépannage

- Téléphone absent de `bsms devices` : il n'annonce pas l'accès aux messages
  (MAP). Activer l'option ci-dessus, puis `remove AA:BB:CC:DD:EE:FF` dans
  `bluetoothctl` et réappairer.
- `bsms check` en échec : autorisation refusée sur le téléphone, téléphone hors
  de portée ou obexd arrêté (`systemctl --user status obex`).
- Détails : `bsms check --verbose` (étapes et trace D-Bus) et
  `journalctl --user -u obex -f`.

## Utilisation

```bash
bsms setup                                # installation guidée et appairage
bsms devices                              # téléphones compatibles
bsms check                                # teste l'accès, sans rien envoyer
bsms send +687XXXXXX "hello"              # numéro local ou international
bsms send +33639980001 "Bonjour"          # tout pays, au format international
bsms send "+44 7700 900001" "Hello"       # espaces, points, tirets, () acceptés
bsms send --dry-run +687XXXXXX "test"     # affiche le bMessage, sans l'envoyer
uptime | bsms send +687XXXXXX             # texte lu sur l'entrée standard
uptime | bsms send                        # sans destinataire : à toi-même
bsms send +687XXXXXX - < message.txt      # « - » : entrée standard
bsms send +687XXXXXX -- "-1 °C ce matin"  # « -- » termine les options
bsms send "Réunion à 14 h"                # à toi-même (phone.number)
```

- **Tout envoi passe par la file d'attente** (voir [File d'attente](#file-dattente)) :
  le SMS est enregistré en base, puis une passe part aussitôt. Il apparaît donc
  dans `bsms queue history`, `bsms events`, le tableau de bord et les journaux
  de `bsms serve`. Sortie :

  ```text
  en file #12 (file default, priorité low) pour +687XXXXXX, échéance 2027-01-02 09:30
  file default : 1 envoyé, 0 rejeté, 0 inconnu, 0 expiré, 0 en attente
  ✓ #12 accepté par le téléphone pour +687XXXXXX (livraison non garantie)
  ```

  Codes : 0 envoyé, 4 encore en attente (téléphone injoignable : il partira à la
  passe suivante), 1 rejeté, 3 inconnu. `--queue` reste accepté et ne change
  rien ; `--no-poll`, `--priority` et `--ttl` s'utilisent directement.
  Depuis la v0.27.0, l'ancien envoi direct (sans trace en base) et sa sortie
  « accepté par le téléphone pour … » / JSON `{"result":"accepted",…}`
  n'existent plus.

- Forme courte : `bsms send "texte"` t'envoie le SMS, au numéro `phone.number`
  (réglé par `bsms setup` ou `bsms config set phone.number <numéro>`). Elle
  s'applique seulement avec un seul argument, au terminal, qui n'est ni un
  numéro ni l'alias d'un contact ou d'un groupe ; sinon `send` garde son
  comportement habituel. Une ligne `→ à toi-même (<numéro>)` le rappelle sur
  stderr (masquée avec `--mask`, absente avec `--json`). Toutes les options
  d'envoi (`--priority`, `--dry-run`…) s'y appliquent. Sans `phone.number`, le
  message d'erreur indique comment le régler (code 2).
- Sans aucun argument, `commande | bsms send` t'envoie de même le texte lu sur
  le pipe (ex. `uptime | bsms send`) ; au terminal, `bsms send` seul explique
  qu'il manque le destinataire (code 2).

- Options à n'importe quelle position. Plusieurs téléphones : `--device MAC` ou
  variable `BSMS_DEVICE`. Délai maximal : `--timeout` (30s par défaut).
- Un texte de 2 ou 3 SMS est envoyé avec un avertissement ; au-delà de 3 SMS,
  il est refusé (code 2).
- `--json` : un objet JSON sur stdout, erreurs comprises (ex.
  `bsms send --json` donne `{"queued":true,"sms":{"id":12,…},"poll":{"sent":1,…}}`).
  Indenté dans un terminal, sur une ligne quand la sortie est redirigée ; les
  flux (`queue poll --watch`, `serve`) restent en JSON Lines (un objet par ligne).
- `--verbose` : étapes et trace D-Bus sur stderr.
- `bsms` seul affiche l'aide. `bsms --version` donne le numéro ; `bsms version`
  détaille le build à la manière des outils Go (commit, arbre propre ou modifié,
  date du commit, outil de build, version de Go, plateforme ; tout en `--json`) ;
  `bsms about` présente bsms façon fastfetch : grand logo ᛒ et une ligne par
  information locale (version, distribution et noyau, bureau et session
  Wayland/X11/SSH, BlueZ et adaptateur, obexd, bus D-Bus,
  godbus, téléphone avec jauge de batterie, numéro, réseau du téléphone, audio,
  base, file, reçus, service, journal, licence, liens). La ligne `numéro` donne
  l'indicatif, le pays (code ISO 3166-1 alpha-3) et le numéro du téléphone
  (`phone.number`) au format de son pays, toujours masqué après ses 2 premiers
  chiffres : `+687 · NCL · +687 00.••.••`, `+33 · FRA · +33 6 3• •• •• ••` ;
  `--mask` ne garde que l'indicatif et le pays. Tout est lu localement en moins d'une seconde, sans contacter
  le téléphone ni créer de base ; une information manquante affiche « — » ou un
  conseil. Ni login ni nom de machine (en-tête `bsms@<distribution>`) : la
  sortie se partage telle quelle, pour signaler un souci ou montrer son
  installation. Dans un terminal, une courte animation joue pendant la collecte (une
  touche la passe) ; `--json` ajoute une partie par domaine aux champs de
  `bsms version`.
- `bsms compat` prépare un retour pour [COMPATIBILITE.md](COMPATIBILITE.md), sans
  envoyer de SMS ni en marquer comme lu : il vérifie le téléphone (`devices`,
  `check`, lecture de la boîte de réception), relève ce qui est déjà connu
  (marque selon l'identifiant constructeur Bluetooth, type, profils, batterie,
  versions de bsms et BlueZ, distribution, bureau), demande le modèle et la
  version d'Android (options `--brand`, `--model`, `--android` ; aucune
  question hors terminal), puis affiche un rapport sans donnée personnelle et un
  lien vers une issue pré-remplie. Rien ne part sur le réseau : le lien est
  seulement affiché. Code 0 même si une vérification échoue ; `--json` disponible.
- `bsms help`, `man bsms` (installée par Homebrew et les paquets .deb/.rpm ; sinon
  `bsms man > ~/.local/share/man/man1/bsms.1`), `bsms completion bash|zsh|fish|powershell|nushell`.
- Couleurs uniquement sur un terminal ; désactivées par `NO_COLOR=1`.

## Carnet d'adresses

Les contacts et groupes sont enregistrés dans la base (voir plus bas) ; `send`
accepte un alias à la place du numéro.

```bash
bsms config set country +687                  # indicatif des numéros locaux
bsms contact add rastadidi +687000001 --display-name "Rastadidi"
bsms contact add jeanne +687000002 --first-name Jeanne --last-name Fictive \
  --client-id CRM-0001 --email jeanne@example.nc --organization "Example SARL" \
  --title Gérante --birthday=--12-31 --language fr-NC
bsms contact add paul "+33 6 39 98 00 01"     # contact à l'étranger
bsms contact add                              # assistant interactif (terminal)
bsms contact list rasta                       # filtre sur alias, noms, organisation, numéro, identifiant client
bsms contact show rastadidi --json
bsms contact show --client-id CRM-0001        # retrouver la fiche liée au CRM
bsms contact edit rastadidi --number +687000003
bsms contact edit jeanne --email ""           # "" efface un champ
bsms contact rm rastadidi
bsms send rastadidi "À ce soir"               # alias au lieu du numéro
```

- **Alias** : une lettre d'abord, puis lettres, chiffres, `-`, `_` ou `.`
  (32 caractères au plus). Unique sans tenir compte de la casse, et partagé
  avec les noms de groupe. Un alias inconnu propose les plus proches
  (`vouliez-vous dire : rastadidi ?`, code 2).
- **Numéros** : `+` international, `00…` converti en `+…`, sinon l'indicatif
  `country` est ajouté (un `0` initial est retiré).
- **Fiche** : prénom, nom de famille, nom affiché, identifiant client (CRM,
  unique, 64 caractères, casse conservée), e-mail, organisation, fonction,
  anniversaire (`AAAA-MM-JJ` ou `--MM-JJ` sans l'année, à écrire
  `--birthday=--12-31`), langue (`fr`, `fr-NC`…), note. Le **nom affiché**
  vaut `--display-name` s'il est donné, sinon « Prénom Nom », sinon l'alias ;
  `--name` reste accepté comme synonyme de `--display-name`.
- Modifier un contact ne change pas les SMS déjà en file.

### Refus des SMS (opt-out)

```bash
bsms contact edit jeanne --sms-opt-out        # refus daté
bsms contact edit jeanne --sms-opt-out=false  # levée
bsms send jeanne "Promo"                      # refusé (code 1), rien en file
bsms send --ignore-opt-out jeanne "Coupure"   # dérogation pour cet envoi seulement
```

- Un envoi par alias **ou par numéro** à un contact en refus est refusé
  (code 1), sans rien mettre en file.
- Dans un groupe, les membres en refus sont **exclus** et listés
  (confirmation, `--dry-run`, rapport, `excluded` en JSON) ; tout le groupe
  exclu → code 1.
- Un SMS déjà en file dont le destinataire passe en refus est **annulé** avant
  l'envoi (cause « refus des SMS du destinataire ») ; un SMS envoyé avec
  `--ignore-opt-out` part quand même, un rejeu ne reprend pas la dérogation.
- La colonne `REFUS` de `contact list` montre l'état ; la fiche donne aussi sa date.

### Groupes

```bash
bsms group create famille rastadidi paul       # ou sans membre, puis :
bsms group add famille zoe
bsms group remove famille paul
bsms group rename famille proches
bsms group list && bsms group show proches
bsms send proches "Dîner à 19h"               # liste, puis [o/N]
bsms send --force proches "Dîner à 19h"       # sans confirmation (scripts)
```

- Hors terminal, un envoi à un groupe exige `--force` (ou `--dry-run`).
- Un numéro présent plusieurs fois dans le groupe reçoit un seul SMS.
- Envoi immédiat : une connexion pour tout le groupe, puis un rapport par
  destinataire ; le code de sortie est le pire résultat. Avec `--queue`, un SMS
  par destinataire.

### Import vCard

Exportez les contacts depuis le téléphone (Android : *Contacts › Exporter* en
`.vcf`), puis :

```bash
bsms contact import contacts.vcf --dry-run    # résumé, rien d'écrit
bsms contact import contacts.vcf              # ajoute, ignore les doublons
bsms contact import contacts.vcf --replace    # remplace les alias existants
```

vCard 2.1, 3.0 et 4.0. L'alias vient du surnom, sinon du nom ; le mobile est
préféré s'il y a plusieurs numéros. Sont repris prénom et nom (`N`), nom
affiché (`FN`, seulement s'il diffère de « Prénom Nom »), e-mail (le préféré,
sinon le premier), organisation, fonction et anniversaire ; un champ invalide
est ignoré avec une note (« anniversaire illisible ignoré »), sans bloquer la
fiche. `--replace` ne touche ni à l'identifiant client, ni à la langue, ni au
refus des SMS, ni à la note, ni aux groupes. Tout l'import tient en une
transaction.

### Complétion

`source <(bsms completion bash)` (ou zsh, fish…) complète les alias et les
groupes après `send`, `contact` et `group`. Les journaux (`--verbose`,
`queue poll --watch`) n'affichent jamais d'alias ni de numéro.

## File d'attente

Un SMS mis en file est d'abord enregistré, sans Bluetooth ; `bsms send` (tout
envoi, avec ou sans `--queue`) lance ensuite aussitôt une passe (comme `bsms queue poll`). Si le téléphone est
hors de portée ou la connexion coupée, le SMS reste en file et part à la passe
suivante (`bsms queue poll`, ou le service `bsms queue poll --watch`) : rien
n'est perdu.

```bash
bsms send +687XXXXXX "Sauvegarde OK"                   # priorité low, valable 24h, envoi aussitôt
bsms send --no-poll +687XXXXXX "Plus tard"             # mise en file seule
bsms send --priority urgent --ttl 2h +687XXXXXX "Alerte porte"
bsms queue list                    # en attente, dans l'ordre d'envoi
bsms queue poll                    # envoie ce qui peut l'être, puis s'arrête
bsms queue poll --watch            # en continu, jusqu'à Ctrl-C / SIGTERM
bsms queue history --state sent --limit 5
bsms queue cancel 12               # « 12 » ou « #12 »
bsms queue priority 12 urgent
bsms queue delete 12               # efface définitivement (voir plus bas)
bsms console                       # console plein écran (voir plus bas)
bsms contact console               # la même, sur l'onglet du carnet
```

- **Priorités** `low` (défaut), `high`, `urgent`. `urgent` est absolu : l'ordre
  est relu avant chaque SMS, donc un `urgent` mis en file pendant une passe part
  juste après le SMS en cours. À priorité égale, le plus ancien part d'abord.
- **Passe immédiate** : `send` traite **toute la file** (par priorité),
  pas seulement le nouveau SMS, avec le même affichage que `queue poll`, puis une
  ligne de résultat par SMS mis en file ; son
  code de sortie est celui de la passe (0 envoyé, 4 encore en attente, 1 rejeté,
  3 inconnu). Si le service tient déjà le Bluetooth, la commande l'attend au plus
  `--timeout`, puis laisse le SMS au service (code 4). Avec `--no-poll`, rien ne
  part : un rappel s'affiche pour un SMS `urgent` ; pensez à `bsms queue poll`, ou
  mieux au service ci-dessous.
- **TTL** (`--ttl`) : `30m`, `2h`, `3d` ou une date RFC 3339
  (`2026-12-31T18:00:00+11:00`) ; 24h par défaut. Un SMS échu passe « expiré »
  et n'est jamais envoyé.
- **Un seul transfert Bluetooth à la fois** sur la machine, quelle que soit la
  base : un `bsms send` lancé pendant une passe attend son tour, dans la limite
  de son `--timeout`, puis laisse son SMS en file (code 4). Avec `queue poll`
  comme avec `send`, `--timeout` borne chaque étape (connexion, envoi d'un SMS),
  pas la passe.
- Téléphone injoignable : seul le SMS en tête compte une tentative, la passe
  s'arrête (code 4). En continu, nouvel essai après 1 s, 2 s, 4 s… plafonné à
  30 s, et immédiatement si un SMS arrive.
- **Pause entre deux envois** : par défaut, les SMS d'une passe partent à la
  suite. Pour ménager le téléphone ou l'opérateur, `bsms config set
  send.interval 2s` (une durée de `0` à `10m` : `500ms`, `2s`…) ; pris en compte
  à la passe suivante, sans relancer `serve`. L'affichage animé montre la pause
  et le compte à rebours.
- **Journal** de `--watch` : une ligne par événement (envoyé, rejeté, résultat
  inconnu, expiré, connexion impossible…), **sans numéro ni texte**, avec un
  niveau : `INFO`, `WARN` (rejeté, expiré, connexion impossible), `ERROR`
  (résultat inconnu). Sur stderr en [logfmt](https://brandur.org/logfmt), ou en
  JSON Lines sur stdout avec `--json` :

  ```text
  time=2026-12-31T09:30:00+11:00 level=WARN msg=rejeté event=rejected queue=default id=3 priority=urgent cause="refusé par le téléphone"
  ```
- **Affichage animé** : dans un terminal, `queue poll` (avec ou sans `--watch`)
  montre une ligne d'état mise à jour sur place — connexion, `envoi #12 (urgent)
  2/5`, temps écoulé, attente, compte à rebours avant nouvel essai — et une
  ligne horodatée par événement avec son niveau (`INFO ✓ envoyé`, `WARN ✗
  rejeté`, `WARN ⚠ connexion impossible`…), puis un récapitulatif en tableau (envoyés, rejetés, inconnus,
  expirés, en attente, durée). Toujours sans numéro, alias ni texte ; à l'arrêt
  (fin, Ctrl-C, SIGTERM) la ligne est effacée et le curseur rétabli.
- **Journal brut** : hors terminal (service systemd, redirection), avec
  `--json`, avec `--plain` ou avec `TERM=dumb`, la sortie reste le journal
  logfmt ou JSON décrit ci-dessus. `NO_COLOR` retire seulement les couleurs.

```bash
bsms queue poll --watch --plain    # journal brut, même dans un terminal
```

### DLQ et rejeu

Les SMS rejetés, au résultat inconnu ou expirés forment la DLQ ; ils ne sont
**jamais relancés automatiquement** (risque de doublon).

```bash
bsms queue dlq                     # une ligne par SMS + total par état
bsms queue dlq --state unknown
bsms queue replay 11 --ttl 1h      # nouveau SMS #N lié au #11, nouvelle échéance
```

Vérifiez sur le téléphone qu'un SMS « résultat inconnu » n'est pas parti avant
de le rejouer.

### Vider la file, effacer un SMS

```bash
bsms queue purge                   # supprime les SMS en attente (confirmation)
bsms queue purge --all             # + historique et DLQ
bsms queue delete 12               # efface #12, en attente ou terminé
bsms queue delete 3 4 '#7' --force # sans confirmation
```

- **Suppression définitive** : un SMS retiré ou effacé ne part jamais et
  disparaît de `queue list`, `history` et `dlq`. Pour garder une trace, utilisez
  plutôt `bsms queue cancel` (état « annulé »). Le contenu effacé est aussi
  écrasé dans le fichier de la base.
- **Confirmation** : `purge` annonce le nombre de SMS par priorité (et par état
  avec `--all`) puis demande `[o/N]` ; `delete` ne demande que si un SMS visé
  est en attente. Hors terminal ou avec `--json`, ajoutez `--force` (sinon
  code 2, rien n'est modifié). Un refus ne change rien (code 1).
- **Jamais touchés** : un SMS en cours d'envoi (signalé, à effacer une fois
  l'envoi fini), un SMS mis en file pendant la confirmation, les SMS rejoués
  à partir d'un SMS effacé, ainsi que les contacts, groupes et réglages.
- `delete` traite chaque numéro : un numéro introuvable est signalé comme avec
  `queue cancel`, les autres sont effacés, et le code de sortie vaut 1.
- La purge automatique des SMS terminés (réglage `retention`) est inchangée.

### Base de données

- SQLite dans `~/.config/bsms/bsms.db` (dossier `0700`, fichiers `0600`) ;
  autre chemin : `BSMS_DB=/chemin/bsms.db`. Elle contient les numéros et les
  textes : ne la partagez pas.
- Les SMS terminés (envoyés, rejetés, expirés…) et le journal d'événements sont
  supprimés après 30 jours :
  `bsms config set retention 7d` (ou `72h`, `90d`) ; `bsms config unset
  retention` revient aux 30 jours. La variable `BSMS_RETENTION`, si elle est
  définie, prend le dessus (`bsms config get` le signale).
- Pas de fichier de configuration : réglages dans la base (`bsms config`),
  options et variables d'environnement (`BSMS_DEVICE`, `BSMS_DB`,
  `BSMS_RETENTION`).

### Service systemd (utilisateur)

`~/.config/systemd/user/bsms-queue.service` :

```ini
[Unit]
Description=bsms : envoi continu de la file de SMS

[Service]
ExecStart=%h/go/bin/bsms queue poll --watch
Environment=BSMS_DEVICE=AA:BB:CC:DD:EE:FF
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user enable --now bsms-queue
journalctl --user -u bsms-queue -f
```

### Console (`bsms console`)

Une console plein écran, façon k9s, pour suivre et gérer la file sans retaper
de commandes (`bsms tui` reste accepté). Elle lit la même base que la CLI et
`bsms serve`, et se met à jour seule (moins d'une seconde) dès qu'un SMS est
ajouté, envoyé ou annulé ailleurs. L'en-tête rappelle la base, qui envoie la
file et les compteurs, avec le logo et la version ; les onglets montrent la vue
affichée. La vue file suit l'ordre d'envoi : le rang dit qui part en premier
(priorité, puis ancienneté), et la priorité est en couleur (`urgent` en rose,
`high` en violet, `low` en gris).

```text
base       : ~/.config/bsms/bsms.db · file default             █▄▄ █▀ █▀▄▀█ █▀
traitement : serve (envoi)                                     █▄█ ▄█ █ ▀ █ ▄█
compteurs  : en attente 2 · en cours 1 · envoyés 42 · DLQ 2    v0.9.1
 1 file   2 historique   3 DLQ                                  filtre : famille
─ file · ordre d'envoi ──────────────────────────────────────────────────── 1/3 ─
  RANG  SMS  PRIORITÉ  DESTINATAIRE                TEXTE                    ÉTAT
> 1     #18  urgent    famille/maman (+687000001)  « Rappel rendez-vous… »  en cours
  2     #19  high      famille/papa (+687000002)   « Bonjour »
─────────────────────────────────────────────────────────────────────────────────
#17 annulé                                       ?:aide  :vue  /:filtre  q:quitter
```

| Touche | Effet |
|--------|-------|
| `1` `2` `3`, `:file` `:history` `:dlq` | file en attente, historique (500 plus récents), DLQ |
| `↑`/`k` `↓`/`j`, `PgUp`/`PgDn`, `g`/`G` | se déplacer |
| `Entrée` / `Échap` | détail du SMS (texte complet, contact, message API, rejeu) / retour |
| `/` | filtrer sur numéro, alias ou groupe (`Échap` efface le filtre) |
| `c`, `o` | annuler (trace gardée dans l'historique), changer la priorité (`l`, `h`, `u`) d'un SMS en attente, depuis la liste ou son détail |
| `r` | rejouer un SMS de la DLQ |
| `Suppr` (ou `Ctrl-D`) | effacer définitivement le SMS sélectionné, sauf en cours d'envoi |
| `p` | lancer une passe d'envoi |
| `7`, `:events` `:journal` | journal d'événements, en lecture seule (`Entrée` ouvre le SMS concerné) |
| `?`, `q` / `Ctrl-C` / `:q` | aide, quitter |

- Chaque action demande une confirmation (`o` : oui, toute autre touche : non) ;
  rejouer un **résultat inconnu** demande de taper `oui` puis Entrée, car le
  téléphone l'a peut-être déjà envoyé. L'action est jugée sur l'état réel en
  base : un SMS parti entre-temps est refusé, avec la raison.
- Après un rejeu, si aucun `bsms serve` n'envoie la file, la console lance une
  passe et affiche sa progression dans le bandeau. `p` est refusé quand `serve`
  envoie ou qu'une passe tourne ; quitter pendant une passe demande confirmation.
  `--timeout` borne chaque étape de ces passes, pas la durée de la console.
- Demande un terminal d'au moins 80×24 ; hors terminal (ou avec `--json`),
  utilisez `bsms queue list`, `history` ou `dlq` (code 2). `--verbose` est refusé.

#### Carnet et groupes dans la console

Les onglets `4` (`:contacts`) et `5` (`:groups`) éditent le carnet sans retenir
d'options : `bsms contact console` (ou `bsms contact tui`) ouvre directement
l'onglet contacts. Le bandeau compte alors contacts, refus et groupes.

```text
─ contacts ───────────────────────────────────────────────────────────── 1/3 ─
  NOM              ALIAS      NUMÉRO      CLIENT    GROUPES  REFUS
> Jeanne Fictive   jeanne     +687000001  CRM-0001  famille
  Jean Exemple     jean       +687000002                      refus
```

| Onglet | Touche | Effet |
|--------|--------|-------|
| contacts | `Entrée` / `Échap` | fiche complète du contact / retour |
| contacts | `/` | filtrer comme `bsms contact list` (alias, nom, organisation, numéro, identifiant client) |
| contacts | `a`, `e` | ajouter, modifier (depuis la liste ou la fiche) dans un formulaire |
| contacts | `x` | marquer ou lever le refus des SMS (confirmation) |
| contacts | `Suppr` (ou `Ctrl-D`) | supprimer le contact (confirmation ; il quitte ses groupes) |
| groupes | `a`, `e`, `Suppr` | créer, renommer, supprimer un groupe (ses contacts sont conservés) |
| groupes | `Entrée` | membres : tous les contacts cochés `[x]` ou non, `Espace` coche ou décoche (enregistré aussitôt), `/` filtre |

- Le **formulaire** reprend tous les champs de `bsms contact add` : alias,
  numéro, prénom, nom, nom affiché, e-mail, identifiant client, puis organisation,
  fonction, anniversaire, langue, refus des SMS (`Espace`) et note. Chaque champ
  est validé à la frappe avec les messages de la CLI ; le numéro montre sa forme
  internationale (`→ +687000001`) et le nom affiché celui qui sera calculé.
- `Tab`/`↓`/`Entrée` et `Maj-Tab`/`↑` changent de champ, `Ctrl-S` enregistre
  (refusé tant qu'un champ est signalé), `Échap` abandonne (confirmation si la
  saisie a changé), `F1` affiche l'aide. Une édition n'écrit que les champs
  modifiés : une note posée ailleurs entre-temps est conservée.
- Les onglets contacts et groupes n'envoient rien et ne mettent rien en file ;
  `c`, `o` et `r` y sont sans effet.

## Réception des SMS

bsms relève aussi les SMS **reçus** par le téléphone (Bluetooth MAP, en lecture
seule) et les garde dans la base locale, avec le contact du carnet qui les a
envoyés. La réception est **désactivée par défaut** :

```bash
bsms config set inbox.enabled true  # seuls les SMS reçus après l'activation sont relevés
bsms inbox fetch                    # relève une fois, sans serve
bsms inbox fetch --since 7d         # rattrape aussi les 7 derniers jours (au plus inbox.retention)
bsms inbox fetch --watch            # relève en continu, un nouveau SMS par ligne, jusqu'à Ctrl-C
bsms inbox list --unread            # liste sans marquer lu (--from, --since, --until, --stop, --limit)
bsms inbox show 7                   # texte complet, marque lu
bsms inbox stop 6                   # applique une demande « STOP » au contact (refus des SMS)
bsms inbox purge --older-than 90d   # efface de la base (ou --before 2026-12-01 ; --force hors terminal)
```

- **`bsms serve` relève tout seul** toutes les `inbox.interval` (60s par défaut),
  **même avec `--no-poll`**, entre deux SMS envoyés : l'envoi et la relève ne se
  gênent jamais. Pendant qu'un `serve` tourne, `bsms inbox fetch` est refusé
  (code 1) : `bsms inbox list` lit ce qu'il a relevé.
- **`--watch`** relève toutes les `--interval` (de 10s à 1h, `inbox.interval`
  par défaut) et affiche `15:04  expéditeur  texte` ; en `--json`, une ligne
  JSON par SMS. Une erreur (téléphone hors de portée) est signalée sur stderr et
  la relève continue.
- **Désinscriptions** : un SMS qui se réduit à « STOP », « STOP SMS »,
  « ARRÊT », « DÉSABONNER » ou « UNSUBSCRIBE » (casse, accents et ponctuation
  ignorés) est marqué `⚑` ; rien n'est appliqué sans `bsms inbox stop`, et le
  contact passe alors en refus des SMS.
- **Conservation** : `inbox.retention` (30d par défaut) ; au-delà, les SMS reçus
  sont effacés de la base à l'ouverture et par `serve` après chaque relève
  (événement `inbox_pruned` dans son journal, avec le nombre seulement). Il n'y
  a pas de table d'archive : `bsms config set inbox.retention 0` garde tout, et
  l'export passe par `bsms inbox list --json` ou `GET /inbox`. Un SMS effacé
  n'est jamais relevé à nouveau.
- **API** : `GET /inbox` (`from`, `since`, `until`, `unread`, `stop`, `limit`,
  `offset`) et `GET /inbox/{id}`, même authentification que `/messages` ; l'API
  ne marque jamais un SMS lu. `/health` ajoute `inbox` (activée, dernière relève,
  dernière erreur), sans contenu.
- **Console** : onglet `6` (`:inbox`) « reçus (N non lus) », en lecture seule ;
  `Entrée` ouvre le SMS et le marque lu. **Tableau de bord** : carte « SMS reçus »
  sur la période choisie, avec l'écart (un nombre, jamais d'expéditeur ni de
  texte).
- **Confidentialité** : rien n'est jamais effacé sur le téléphone ; un SMS non
  lu y reste non lu (si le téléphone le marque lu à la lecture, bsms rétablit
  l'état « non lu ») ; les journaux ne contiennent ni numéro ni texte ;
  `--mask` masque les expéditeurs à l'affichage.

## Réseau du téléphone

`bsms serve` lit le réseau mobile du téléphone toutes les 5 minutes : présence
du réseau, signal (0 à 5), itinérance, opérateur et batterie. Il ouvre pour
cela une brève connexion mains-libres (profil HFP), pose quelques questions AT
en lecture seule puis la referme : **le téléphone ne se déconnecte jamais** et
l'audio (A2DP) continue. Pendant un envoi, le relevé attend ; pendant un appel,
il s'interrompt sans rien consigner.

```text
réseau     Démo Télécom · ▂▄▆█ 4/5 · il y a 2 min
audio      PipeWire 1.6.2 · WirePlumber 0.5.13 · mains-libres libre
```

- **Journal** : seuls les changements sont consignés, avec l'état du réseau
  (champ `network`, jamais d'état d'appel ni de numéro) : `network_state`
  (premier relevé), `network_lost`, `network_back`, `network_changed`
  (opérateur, itinérance, signal stable sur deux relevés), `battery_low`
  (réarmé à seuil + 10 %), `network_unavailable` (une fois par cause).
- **`bsms about`** affiche le dernier état consigné, sans contacter le
  téléphone (« ancien » au-delà de trois périodes), et la pile audio ;
  **`/health`** donne `network` (`enabled`, `last_read`, `last_error`, `state`).
- **Réglages** :

  ```bash
  bsms config set network.enabled false    # arrêter le relevé (true par défaut)
  bsms config set network.interval 15m     # de 1m à 24h (5m par défaut)
  bsms config set network.battery_low 15   # seuil de batterie faible, 5 à 50 % (20)
  ```

### Coupures et reconnexion

Tant que `bsms serve` tourne (API comprise), une coupure, même longue, ne
demande aucune intervention. Le téléphone s'éloigne : `network_unavailable`
(`unreachable`) est consigné une fois, puis `serve` redemande la connexion
Bluetooth (`Device1.Connect`, comme `bluetoothctl connect`) après 30 s, puis
1 min, 2 min… jusqu'à toutes les 5 min, sans limite ; chaque échec donne un
`connect_failed`. De retour à portée, le téléphone est reconnecté (au plus
5 min plus tard) : `phone_back` (« ↻ téléphone de retour »), puis aussitôt
l'envoi de la file, la relève des SMS reçus (si `inbox.enabled`) et un
relevé du réseau (`network_state`). Un SMS dont l'échéance (`--ttl`) passe
pendant la coupure expire, comme d'habitude.

```bash
bin/bsms serve                 # terminal 1
bin/bsms events --follow       # terminal 2 : la coupure, les essais, le retour
bsms config set phone.reconnect false   # ne pas redemander la connexion
```

### Profil mains-libres réservé

Sur la plupart des postes, le service audio (PipeWire avec WirePlumber) réserve
le profil mains-libres pour faire du PC un kit mains-libres : `about` affiche
alors `indisponible : profil mains-libres réservé (bsms setup)`. Dans un
terminal, `bsms setup` propose de le libérer ([O/n], Entrée = oui), si WirePlumber 0.5 ou
plus tourne et qu'aucune configuration personnelle ne fixe déjà ses rôles
Bluetooth. Il écrit alors, sans `sudo` et quel que soit le bureau (GNOME, KDE,
XFCE…) ou sans bureau :

```text
~/.config/wireplumber/wireplumber.conf.d/51-bsms-reseau.conf
monitor.bluez.properties = {
  bluez5.roles = [ a2dp_sink a2dp_source bap_sink bap_source hfp_ag ]
}
```

puis relance WirePlumber (`systemctl --user restart wireplumber`) : le
téléphone se déconnecte, une seule fois ; il ne revient pas de lui-même, bsms
le reconnecte (sinon : `bluetoothctl connect <adresse>`). Le PC ne sert plus
de kit mains-libres pour les appels ; la musique et les autres profils ne
changent pas. **Retour arrière** :

```bash
rm ~/.config/wireplumber/wireplumber.conf.d/51-bsms-reseau.conf
systemctl --user restart wireplumber
```

Si le téléphone refuse (`le téléphone refuse`), autoriser les appels pour ce PC
dans Réglages → Bluetooth → ⚙. PulseAudio, WirePlumber 0.4 ou une
configuration personnelle : retirer le rôle mains-libres (`hfp_hf`) à la main.

## Journal d'événements

Tout ce qui arrive à un SMS, envoyé ou reçu, est **consigné dans la base, dans la
même transaction** que le changement d'état : mise en file, envoi, rejet,
annulation, priorité, rejeu, effacement, relève, réception, désinscription,
nettoyage… Un événement n'existe que si le changement a eu lieu, et inversement.
Chacun porte un numéro d'ordre (`seq`) croissant, jamais réutilisé, et son
**origine** : `cli`, `serve`, `api`, `console`, `demo` (ou « reprise » pour
l'historique repris à la mise à jour). Le journal de `serve`, le fil du tableau
de bord, `bsms events`, `GET /events` et la console **lisent tous la même
table** : ils montrent donc aussi ce que font les autres processus.

```bash
bsms events                          # les 50 derniers, plus récents en tête
bsms events --sms 42                 # la vie du SMS #42 (et de son rejeu)
bsms events --level warn --since 24h # échecs et alertes du dernier jour
bsms events --follow                 # les derniers puis chaque nouvel événement (Ctrl-C)
bsms events --name sent --json       # {"events":[…],"total":n}
```

```text
      13:05:36  INFO   cli      ✗ annulé                #1 low
      13:05:36  INFO   cli      + mis en file           #2 urgent
      13:05:36  INFO   cli      + mis en file           #1 low
```

- **Sans donnée personnelle** : jamais de numéro, de texte, d'alias ni d'adresse
  Bluetooth ; les causes d'échec sont masquées et tronquées. `bsms events --help`
  liste les 28 événements, leur libellé et leur niveau.
- **En direct, sans sondage** : `--follow`, `serve` et la console sont réveillés
  par une écriture dans la base (inotify sur le fichier et son WAL), avec une
  relecture de sécurité chaque seconde ; ni perte ni doublon, même à plusieurs
  écrivains.
- **API à curseur** : `GET /events?after=<seq>` renvoie les événements suivants
  et `last_seq`, à repasser tel quel ; `more` dit s'il en reste, `missed` si des
  événements ont été effacés depuis. Filtres `since`, `until`, `sms`,
  `received`, `level`, `name`, `source` (répétables). `/health` donne
  `events.last_seq` comme point de départ.
- **Console** : onglet `7` (`:events`, `:journal`), les 200 derniers ; `Entrée`
  ouvre le SMS concerné dans la file, l'historique, la DLQ ou les reçus.
- **Conservation** : celle des SMS terminés (réglage `retention`, 30 jours) ;
  `serve` nettoie toutes les heures et consigne `history_pruned` (nombre de SMS
  et d'événements effacés). Les événements partent toujours par le début : la
  suite des `seq` reste continue, même si l'horloge a reculé.

## API HTTP locale (`bsms serve`)

`bsms serve` expose une API HTTP compatible avec
[SMS Gateway for Android](https://docs.sms-gate.app/) (messages texte) et envoie
la file en continu : tout SMS mis en file, par l'API ou par `bsms send`, part
dès que possible.

```bash
bsms serve                          # http://127.0.0.1:8080 et http://[::1]:8080
bsms serve --port 9090 --json       # journal JSON Lines sur stdout
bsms serve --no-poll                # API seule : les messages restent en file
bsms config get api.password        # mot de passe, généré au premier lancement
```

- **Locale uniquement** : écoute sur 127.0.0.1 et ::1, jamais sur le réseau ;
  en-tête `Host` vérifié ; authentification Basic (utilisateur `bsms` par
  défaut ; `bsms config set api.user|api.password`, puis relancer `serve`).
- **Documentation** : `/docs` (Swagger UI embarqué, sans CDN), spécification
  OpenAPI 3.1 sur `/openapi.json`, santé sur `/health` (sans authentification).
- **Routes** : `POST /messages`, `GET /messages[?state=Pending&limit=50&offset=0]`,
  `GET /messages/{id}`, `DELETE /messages/{id}` (annule les SMS encore en
  attente) ; `POST /message` et `GET /message/{id}` pour les anciens clients ;
  `GET /events` (journal d'événements, voir plus haut).
- **Message** : `textMessage.text`, `phoneNumbers` (numéros, alias ou groupes du
  carnet, 100 au plus), `id` optionnel, `priority` (-128 à 127 ou
  `low`/`high`/`urgent`), `ttl` (secondes) ou `validUntil`. Les données, MMS,
  messages chiffrés et envois programmés sont refusés (400).
- **Refus des SMS** : un numéro ou alias en refus donne 400
  (`destinataire en refus des SMS : <entrée>`), sauf avec `"ignoreOptOut": true` ;
  les membres en refus d'un groupe sont exclus. Un SMS annulé pour refus est
  `Cancelled` avec `error` « refus des SMS du destinataire ».
- **États** : `Pending` (en file ou en cours), `Processed` (accepté par le
  téléphone, ou résultat inconnu avec `error` : ne pas renvoyer), `Failed`
  (rejeté, expiré), `Cancelled` ; l'extension `bsms.sms` donne l'état exact de
  chaque SMS.
- **Un seul `serve` par base** ; `bsms send` le détecte et suit ses SMS
  envoyés par `serve` (`"via": "serve"` en JSON) au lieu de faire sa propre
  passe.
- **Journal** : une ligne par requête et par événement du journal (ceux des
  autres processus compris, avec leur origine), avec un niveau (`INFO`,
  `WARN` pour un 4xx ou un SMS rejeté, `ERROR` pour un 5xx ou un résultat
  inconnu). Dans un terminal : carte d'accueil (adresses, documentation,
  identifiants, état de l'envoi) puis lignes courtes et colorées
  (`09:30:12  INFO   POST   /messages  202  3ms`), avec la date à chaque
  changement de jour. Hors terminal (systemd, conteneur, redirection) : logfmt,
  lisible par journald, Loki ou `grep level=WARN`. `--json` : JSON Lines sur
  stdout. Jamais de numéro, de texte ni d'identifiant de message.

```bash
P=$(bsms config get api.password | sed 's/^api.password : //')
http -a "bsms:$P" POST :8080/messages textMessage[text]='Bonjour' phoneNumbers[]=+687000001
http -a "bsms:$P" :8080/messages/ID
curl -u "bsms:$P" -H 'Content-Type: application/json' \
  -d '{"textMessage":{"text":"Bonjour"},"phoneNumbers":["rastadidi"],"priority":"urgent"}' \
  http://127.0.0.1:8080/messages
```

Hors terminal interactif (script, cron, service), httpie lit l'entrée standard
et refuse de l'associer aux champs `clé=valeur` : ajoutez `--ignore-stdin`
(`http --ignore-stdin -a "bsms:$P" POST …`).

### Accueil et tableau de bord

Ouvrez `http://127.0.0.1:8080/` dans un navigateur :

- **Accueil** (`/`, sans identifiants) : version, état de l'envoi, nombre de
  SMS en attente, liens vers la documentation de l'API, `/openapi.json`,
  `/health`, le tableau de bord et le dépôt. Rien de plus que `/health`.
- **Tableau de bord** (`/dashboard`, identifiants de l'API : utilisateur
  `bsms config get api.user`, mot de passe `bsms config get api.password`) :
  état de l'envoi ; SMS envoyés, rejetés, au résultat inconnu et expirés sur
  24 heures ou 7 jours, avec l'écart sur la période précédente ; SMS en file
  et en DLQ ; histogramme par heure ou par jour ; file d'envoi dans l'ordre
  d'envoi (100 premières lignes) ; 50 derniers événements. Jamais de numéro,
  de nom, d'alias ni de texte.
- Les deux pages se mettent à jour toutes les 2 s sans recharger, signalent
  un `serve` arrêté et restent lisibles sans JavaScript (à jour au
  chargement). Thème clair ou sombre selon le système. Tout est embarqué dans
  le binaire, sans CDN : la page marche hors ligne.
- **Résumé JSON** pour les scripts, mêmes chiffres :

```bash
curl -s -u "bsms:$P" -H 'Accept: application/json' 'http://127.0.0.1:8080/dashboard?period=7d'
# {"version":"0.13.0","queue":"default","period":"7d",…,
#  "sender":{"phase":"waiting","poll":true,"retry_at":null},
#  "queued":{"pending":3,"sending":0},"dlq":2,
#  "finished":{"sent":12,"rejected":1,"unknown":0,"expired":0},
#  "delta":{"sent":4,"rejected":1,"unknown":0,"expired":-1},…}
```

`delta` vaut `null` quand la période précédente dépasse la conservation
(réglage `retention`).

Les chiffres suivent des mesures nommées selon les conventions
OpenTelemetry, prêtes pour un futur export :

| Mesure | Type | Unité | Attributs | Sens |
|--------|------|-------|-----------|------|
| `bsms.sms.finished` | compteur | `{sms}` | `bsms.queue`, `bsms.sms.state`, `bsms.sms.priority` | SMS terminés (envoyés, rejetés, inconnus, expirés) |
| `bsms.sms.queued` | jauge | `{sms}` | `bsms.queue`, `bsms.sms.state`, `bsms.sms.priority` | SMS en attente ou en cours d'envoi |
| `bsms.sms.dlq` | jauge | `{sms}` | `bsms.queue`, `bsms.sms.state` | SMS en DLQ |
| `bsms.sender.retry_in` | jauge | `s` | `bsms.queue` | délai avant le prochain essai de connexion |

Les pages utilisent [htmx](https://htmx.org) 2.0.11 (licence 0BSD), embarqué
dans `web/ui/`.

### Service systemd (utilisateur)

Les paquets `.deb`/`.rpm` installent `bsms-serve.service` (remplace
`bsms-queue.service`, dont il reprend l'envoi continu) ; l'adresse du téléphone
se met dans `~/.config/bsms/serve.env` :

```bash
echo 'BSMS_DEVICE=AA:BB:CC:DD:EE:FF' > ~/.config/bsms/serve.env
systemctl --user enable --now bsms-serve
```

Sans paquet, copier [`packaging/bsms-serve.service`](packaging/bsms-serve.service)
dans `~/.config/systemd/user/` en adaptant `ExecStart` (par exemple
`%h/go/bin/bsms serve --json`).

### Conteneur (Podman/Quadlet)

`serve` n'écoutant que sur la boucle locale, le conteneur partage le réseau de
l'hôte (un `-p` publierait vers une interface où `serve` n'écoute pas). Il
parle à BlueZ et obexd par les bus D-Bus de l'hôte et partage la base, et ses
verrous, avec la CLI de l'hôte. `~/.config/containers/systemd/bsms.container` :

```ini
[Unit]
Description=bsms serve (conteneur)

[Container]
Image=docker.io/rastadidi/bsms:latest
Exec=serve --json
Network=host
UserNS=keep-id
Environment=HOME=%h
Environment=BSMS_DEVICE=AA:BB:CC:DD:EE:FF
Environment=DBUS_SESSION_BUS_ADDRESS=unix:path=%t/bus
Volume=%t/bus:%t/bus
Volume=/run/dbus/system_bus_socket:/run/dbus/system_bus_socket
Volume=%h/.config/bsms:%h/.config/bsms:Z

[Service]
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload && systemctl --user start bsms
journalctl --user -u bsms -f     # journal JSON de serve
```

L'image part de `distroless/static` (Debian 13, sans shell, utilisateur non
root). Pour la construire depuis les sources :

```bash
podman build -t localhost/bsms --build-arg VERSION=$(git describe --tags) .
```

## Mode démo (`bsms demo`)

Pour découvrir bsms, le présenter ou tester une intégration sans téléphone :
`bsms demo` lance l'API, l'accueil et le tableau de bord en **simulation**.
Aucun SMS n'est envoyé, aucun Bluetooth ni D-Bus n'est utilisé.

```bash
bsms demo                     # http://127.0.0.1:8090/ — identifiants demo / demo
bsms demo --pace charge       # trafic : calme (≈ 3), normal (≈ 10), charge (≈ 40 SMS/min)
bsms demo --console           # console plein écran au lieu du journal ; q arrête la démo
bsms console --demo           # depuis un autre terminal, pendant une démo
bsms demo --reset             # repart d'une base neuve
http -a demo:demo POST :8090/messages textMessage[text]=Bonjour phoneNumbers[]=clients
```

- **Téléphone simulé** : accepte la plupart des SMS en 1 à 3 s, en refuse
  quelques-uns, donne parfois un résultat inconnu, et se coupe quelques dizaines
  de secondes toutes les 6 à 12 minutes (première coupure après 2 à 3 minutes) :
  la file attend, des SMS à échéance courte expirent, puis l'envoi reprend.
- **Données fictives** : 30 contacts `demo-01` à `demo-30` (+687000001 à
  +687000030, `@example.nc`, `CRM-0001`…), dont 3 en refus des SMS, les groupes
  `equipe`, `clients`, `astreinte` et `tous`, et 7 jours d'historique
  (`--no-history` pour une base vide). Un générateur met en file des messages
  fictifs par le même chemin que l'API, et la réception est activée : toutes
  les 30 à 90 s, le téléphone simulé reçoit un SMS fictif (réponse d'un contact,
  inconnu, « INFO », parfois « STOP ») que la démo relève comme `serve`
  (`--no-traffic` arrête les deux).
- **Base dédiée** : `~/.config/bsms/demo/bsms.db`, marquée comme base de démo
  et conservée d'une démo à l'autre. `BSMS_DB`, `--device` et `BSMS_DEVICE` sont
  ignorés : la vraie base n'est jamais ouverte. `bsms demo` refuse d'utiliser ou
  d'effacer un fichier qui n'est pas une base de démo.
- **Visible partout** : bannière « SIMULATION » au démarrage, lignes du journal
  préfixées `démo · ` (`"simulation": true` en `--json`), bandeau et titre
  `[démo]` sur les pages, `"simulation": true` dans `/health`, bandeau dans la
  console.
- **Garde-fou** : sur une base de démo (même via `BSMS_DB`), `bsms send` met
  en file mais sa passe refuse d'envoyer (code 1), comme `bsms queue poll` ;
  `bsms send --no-poll` met en file sans erreur. La démo les enverra en
  simulation.
- Port 8090 par défaut, pour tourner à côté d'un vrai `bsms serve` (8080).

## Mode masqué (démos, captures)

Pour filmer ou partager une capture sans montrer les noms de famille ni les
numéros, ajouter `--mask` ou exporter `BSMS_MASK=1` (`--mask=false` l'emporte) :

```console
$ BSMS_MASK=1 bsms contact list
ALIAS  NOM       NUMÉRO        GROUPES
marie  Marie D.  +687 •••• 12  equipe
```

- **Masqué** : nom de famille réduit à l'initiale, numéro réduit à l'indicatif
  et aux 2 derniers chiffres, e-mail (`m•••@•••.nc`), identifiant client,
  organisation, fonction, anniversaire et note (`•••`), adresse Bluetooth
  (`AA:BB:CC:••:••:••`), textes des SMS tronqués dans les listes. Les numéros
  cités dans les erreurs sont masqués aussi.
- **Console** : touche `m` pour masquer ou démasquer à tout moment ; indicateur
  « ● masqué » dans l'en-tête. Créer, modifier, refuser ou supprimer un contact
  est bloqué tant que l'affichage est masqué.
- **Web** : badge « ● masqué » sur les pages, causes des événements masquées.
- **Complet** : la sortie `--json` et l'API restent complètes (un avertissement
  le rappelle sur stderr). Les envois utilisent toujours le vrai numéro.
- `bsms version` et `bsms about` indiquent que l'affichage est masqué ; `about`
  retire alors le numéro du téléphone (indicatif et pays restent).

Conseil : en démo, désigner les destinataires par leur alias plutôt que par leur
numéro, pour ne rien taper de sensible à l'écran.

## Recettes

### Messages personnalisés avec gomplate

bsms envoie le texte tel quel, sans moteur de modèles. Pour personnaliser des
messages, générez les commandes avec [gomplate](https://docs.gomplate.ca), puis
relisez-les avant de les lancer. `shellQuote` protège les apostrophes et les
caractères spéciaux.

```csv
alias,prenom,heure
rastadidi,Rastadidi,18 h
paul,Paul,9 h 30
```

```gotemplate
{{ range data.CSVByRow (file.Read "rdv.csv") -}}
bsms send {{ .alias | shellQuote }} {{ printf "Bonjour %s, rendez-vous demain à %s." .prenom .heure | shellQuote }}
{{ end -}}
```

```bash
gomplate -f rdv.tmpl -o rdv.sh   # génère une commande bsms par ligne du CSV
cat rdv.sh                       # relire avant d'envoyer
sh rdv.sh
```

Un texte calculé peut aussi passer par l'entrée standard :

```bash
gomplate -i 'Coupure prévue le {{ (time.Now.AddDate 0 0 1).Format "02/01" }} de 8 h à 12 h.' |
  bsms send famille --force -
```

## Codes de sortie

| Code | Sens |
|---|---|
| 0 | Succès (`send` : message accepté par le téléphone, pas forcément livré) |
| 1 | Échec (aucun téléphone, refus, BlueZ, base inaccessible, SMS rejeté…) |
| 2 | Erreur d'usage (option, numéro ou texte invalide, texte trop long) |
| 3 | Résultat inconnu : vérifier sur le téléphone avant de relancer, pour éviter un doublon |
| 4 | `queue poll`, `send` : SMS encore en attente (téléphone injoignable, autre transfert en cours) |

## Développement

```bash
task                     # lint, tests, build
task vuln                # vulnérabilités connues atteignables (govulncheck), aussi en CI
task release:check       # valide .goreleaser.yaml
task release:snapshot    # archives et paquets deb/rpm dans dist/, sans publier
```

Publier une version : `git tag v0.2.0 && git push origin v0.2.0` ; le workflow
`release` lance les tests puis GoReleaser (archives, paquets `.deb`/`.rpm`,
image multi-arch poussée sur Docker Hub, cask publié dans
[`adriens/homebrew-tap`](https://github.com/adriens/homebrew-tap)). Secrets du
dépôt requis : `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN` (jeton d'accès
Docker Hub « Read & Write », pas le mot de passe), `HOMEBREW_TAP_GITHUB_TOKEN`
(fine-grained PAT limité à `adriens/homebrew-tap`, permission
*Contents: Read and write*).

## Licence

bsms est un logiciel libre sous licence
[GNU AGPL v3 uniquement](LICENSE) (`AGPL-3.0-only`), © adriens.
Tu peux l'utiliser, l'étudier, le modifier et le redistribuer. Si tu
distribues une version modifiée, ou si tu la proposes à d'autres à travers
un réseau (par exemple une API SMS hébergée), tu dois publier ses sources
sous la même licence.

Besoin d'une autre licence (intégration dans un produit fermé) ? Ouvre une
[issue](https://github.com/adriens/bsms/issues). Les contributions passent
par un [CLA](CLA.md) : voir [CONTRIBUTING.md](CONTRIBUTING.md).