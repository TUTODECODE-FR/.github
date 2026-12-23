# Politique de sécurité de TUTODECODE

Cette politique s'applique à tous les projets de l'association TUTODECODE
(T2DECODE, T2OS, TDC Studio, T2C Phantom, tdc-sdk, homebrew-tap…) et au site
<https://tutodecode.org>.
Un dépôt qui possède son propre `SECURITY.md` le complète ou le précise.

*English summary below.*

## Signaler une vulnérabilité

**N'ouvrez pas d'issue publique.** Utilisez un canal privé :

- **Avis de sécurité privé GitHub** : onglet *Security* → *Report a vulnerability*
  du dépôt concerné, lorsqu'il est activé.
- **E-mail** : `contact@tutodecode.org`.

Merci d'indiquer :

- le projet et la version (ou l'URL pour le site) ;
- les étapes pour reproduire ;
- l'impact estimé ;
- une piste de correction, si vous en avez une.

## Délais visés

- Accusé de réception : sous 72 heures.
- Tri : sous 7 jours ouvrables.
- Correction : selon la gravité. Une version corrigée est publiée et les notes de
  version indiquent ce qui a été corrigé.

L'association est bénévole et maintenue par une petite équipe : ces délais sont
des objectifs, pas des garanties.

## Ce que nous demandons

- Ne testez que sur vos propres installations, ou sur le site sans gêner son
  fonctionnement (pas de déni de service, pas de scan massif).
- N'accédez à aucune donnée qui ne vous appartient pas.
- Laissez-nous le temps de corriger avant toute publication.

Les recherches menées de bonne foi dans ces conditions ne feront l'objet
d'aucune poursuite de la part de l'association.

## Versions supportées

Seule la dernière version stable de chaque projet reçoit des correctifs de
sécurité, sauf mention contraire dans le `SECURITY.md` du dépôt.

## Vérifier les téléchargements

Les versions publiées sur GitHub Releases sont accompagnées de sommes de
contrôle SHA-256 lorsque le projet les fournit :

```bash
sha256sum -c SHA256SUMS.txt
```

---

## English summary

This policy covers every TUTODECODE project and the <https://tutodecode.org>
website. Do not open public issues for vulnerabilities. Report privately through
GitHub *Security → Report a vulnerability* on the affected repository (when
enabled) or by e-mail to `contact@tutodecode.org`. We aim to acknowledge
within 72 hours and triage within 7 business days. Only the latest stable
release of each project receives security fixes. Good-faith research that
respects this policy will not be pursued by the association.
