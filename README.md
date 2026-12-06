# Desinfect — versions publiées

Investigation et désinfection d'un téléphone Android compromis, **sans root**, par ADB.
Éditeur : **Korogo Cyrille** — © Phenix 2026.

Ce dépôt contient uniquement les **versions publiées** (onglet *Releases*), pas le code source.

## Télécharger

Dernière version : **[Releases › Latest](https://github.com/phenix18/Desinfect-Releases/releases/latest)**

| Fichier | Pour |
|---|---|
| `Desinfect-Setup-X.Y.Z.exe` | Windows 10/11 (installation pour l'utilisateur, sans droits administrateur) |
| `Desinfect-X.Y.Z-Windows.zip` | Windows, copie portable (sans installation) |
| `Desinfect-X.Y.Z.apk` | Android 8 et plus |

Windows SmartScreen peut afficher « Éditeur inconnu » : *Informations complémentaires* › *Exécuter quand même*.

## Mises à jour automatiques

À partir de la version 1.1.0, Desinfect (Windows et Android) cherche lui-même la dernière version ici, la télécharge,
vérifie l'empreinte SHA-256 et la **signature de l'éditeur**, puis **demande votre accord** avant d'installer.
Un fichier non signé par l'éditeur n'est jamais installé.

Les copies 1.0.0 doivent être remplacées une fois à la main par la 1.1.0.

## Vérifier un fichier

Chaque fichier est accompagné de :
- `<fichier>.sha256` : empreinte SHA-256 ;
- `<fichier>.sig` : signature de l'éditeur (ECDSA P-256 / SHA-256, base64 de r‖s).

Clé publique de l'éditeur (X‖Y, base64) :

```
r299SSaPSu7In6YItaFHutMvjowCGNrw/HKrYdeUx1xRf+0nEnOmNG2KgysN5eIVU6F2hf5UDbug9MxOlhHHgA==
```

Empreinte sous Windows :

```powershell
Get-FileHash .\Desinfect-Setup-1.1.0.exe -Algorithm SHA256
```

Certificat de l'APK (SHA-256) : `131ea1e582f57372f078b803984d9c23de596a8ad137b02a63d78c2f1b320ab2`.
