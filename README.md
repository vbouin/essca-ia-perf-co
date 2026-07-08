# IA Générative & Performance Commerciale — accès protégé

Programme de formation **ESSCA Executive Education × Exoflow**, conçu et animé par Victor Bouin.

Le contenu n'est pas hébergé en clair. Ce dépôt ne contient que :

| Fichier | Rôle |
|---|---|
| `index.html` | page de déverrouillage — dérive la clé et déchiffre, **dans le navigateur** |
| `programme.enc` | le programme entier, chiffré |

## Comment c'est protégé

- **AES-256-GCM.** Le chiffré est authentifié : une clé fausse ne produit pas un contenu faux, elle produit une erreur.
- **PBKDF2-HMAC-SHA256, 600 000 itérations, sel aléatoire de 128 bits.** La clé d'accès (80 bits d'entropie) n'est ni stockée ici, ni transmise nulle part.
- Le déchiffrement a lieu **entièrement côté client**. Aucune requête réseau après le chargement du fichier chiffré.

## Ce que cette protection n'est pas

Le fichier `programme.enc` est téléchargeable par quiconque connaît l'adresse. **Sa seule protection est le secret de la clé d'accès.** Un hébergement statique ne permet ni limitation du nombre d'essais, ni révocation d'un accès déjà accordé, ni journalisation.

Il s'ensuit trois règles :

1. La clé se transmet **par un canal distinct de l'adresse** (l'adresse par mail, la clé de vive voix ou par messagerie).
2. **Changer la clé impose de republier** le fichier chiffré : `build_publish.py` régénère les deux.
3. Rien de réellement sensible ne doit transiter par ici. Les **transcripts de session ne sont pas publiés** — ils attribuent des propos à des personnes identifiables. Ils sont remis hors ligne. Un filet de pseudonymisation s'applique en outre à tout le contenu restant.

## Régénérer

Depuis le dépôt de travail (non publié) :

```bash
.venv/bin/python build_publish.py              # nouvelle clé + nouveau chiffré
.venv/bin/python build_publish.py --reuse-key  # même clé, contenu mis à jour
```

La clé est écrite dans `CLE-ACCES-NE-PAS-PUBLIER.txt`, hors de ce dépôt. Elle n'est récupérable nulle part ailleurs.

---

© ESSCA Executive Education × Exoflow — Victor Bouin
