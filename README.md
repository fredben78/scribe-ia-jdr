# Scribe IA — Pipeline JDR local (Mattermost → Ollama → Wiki.js)

Un système qui lit automatiquement les résumés de vos parties de JDR et
tient à jour un wiki de campagne : fiches PNJ, lieux, factions, cultes,
liens entre les pages — le tout via une IA **hébergée chez vous**, sans
service cloud, sans abonnement.

## Ce que ça fait concrètement

1. Un joueur poste le résumé de la session dans Mattermost, précédé de `!resume`
2. Le résumé est publié tel quel sur une page wiki dédiée
3. Une IA locale (Ollama) extrait les PNJ, lieux, factions, cultes mentionnés
4. Chaque entité obtient sa propre fiche wiki, créée ou mise à jour automatiquement,
   avec chronologie datée
5. Une synthèse narrative est ajoutée en tête de chaque fiche, résumant qui/quoi
   c'est et son rôle dans l'histoire
6. Les noms d'entités connues deviennent des liens cliquables partout dans le wiki

Tout ça se déclenche par un simple message, sans autre intervention.

## Prérequis matériels

- Un serveur (mini PC, NAS, VM...) avec au moins **16 Go de RAM**
- Ça tourne en CPU seul, pas besoin de GPU — testé sur un Minisforum NAB6 Lite
  (i5-12600H, 16 Go RAM)
- Docker ou Podman

## Stack nécessaire

| Composant | Rôle | Lien |
|---|---|---|
| **Wiki.js** | Le wiki qui stocke les fiches | wiki.js.org |
| **Ollama** | L'IA locale (modèle `llama3.1:8b`) | ollama.com |
| **n8n** | L'orchestrateur qui relie tout | n8n.io |
| **Mattermost** | La messagerie (peut être remplacé par Discord avec un webhook adapté) | mattermost.com |

Tous les quatre s'auto-hébergent facilement en conteneurs Docker.

## ⚠️ Point de vigilance avant de choisir votre wiki

On a testé **AFFiNE** et **Docmost** avant Wiki.js — les deux ont une API
bridée derrière une licence payante en self-hosted, ce qui bloque
l'automatisation. **Wiki.js** est le seul des trois avec une API GraphQL
complète et gratuite. Vérifiez toujours ce point avant de vous lancer avec
un autre wiki.

## Installation — grandes lignes

1. Déployez Wiki.js + PostgreSQL (⚠️ pensez à monter un volume pour
   `/wiki/data/uploads`, sinon vos images uploadées disparaissent au
   moindre redémarrage du conteneur — on s'est fait avoir)
2. Déployez Ollama, `ollama pull llama3.1:8b`
3. Déployez n8n
4. Dans Wiki.js : Admin → API Access → générez un token
5. Dans n8n : importez les 6 fichiers `.json` fournis (menu workflow → Import)
6. Adaptez les endpoints (`http://wikijs:3000/graphql`, `http://ollama:11434`)
   aux noms de vos conteneurs si différents
7. Remplacez le placeholder `<WIKIJS_TOKEN>` dans chaque header
   Authorization par votre vrai token
8. Configurez un outgoing webhook Mattermost sur un canal public, pointant
   vers `http://n8n:5678/webhook/jdr-resume`, mot-clé `!resume`

## Ce qu'il FAUT adapter à votre campagne

Ces workflows sont câblés pour notre campagne (Pathfinder, ville de
Pointesable). Trois nœuds contiennent des éléments spécifiques à modifier :

- **Le nœud "Code" du workflow "Résumé de partie"** : liste vos personnages
  joueurs (pour qu'ils ne soient jamais transformés en fiches PNJ)
- **Le nœud "Code2" du même workflow** : la whitelist des lieux de notre
  ville (à remplacer par les vôtres, ou à supprimer si vous n'avez pas ce
  besoin de fusion ville/quartiers)
- Les prompts Ollama mentionnent "Pointesable" et nos noms de PJ en dur —
  à généraliser ou adapter

## Limites connues

- **Un personnage très mentionné dans le résumé peut dépasser la capacité
  de contexte du modèle** (on tourne avec `num_ctx: 8192` pour tenir dans
  16 Go de RAM) — la synthèse peut alors avoir des trous. Pas encore résolu
  chez nous pour nos PJ principaux.
- Le modèle fait occasionnellement des erreurs de catégorisation (un lieu
  générique mal identifié comme notable, par exemple) — rien de grave,
  supprimable en 10 secondes dans le wiki.
- Testé uniquement en français avec `llama3.1:8b` — d'autres modèles/langues
  n'ont pas été essayés.

## Pour aller plus loin

La doc technique complète (architecture détaillée, tous les pièges n8n
rencontrés, les prompts exacts) est disponible sur demande — c'est plus
dense, pensé pour quelqu'un qui veut comprendre chaque décision plutôt que
juste faire tourner le système.

---

Des questions ou des retours ? Ravi d'en discuter — c'est encore jeune et
perfectible.
