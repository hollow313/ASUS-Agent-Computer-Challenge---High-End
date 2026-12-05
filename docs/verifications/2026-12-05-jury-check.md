# Vérification du 2026-12-05

Trace datée de la commande unique du jury, lancée sur le commit `3f4bd8c`.

- Commande : `make jury-check`
- Date d'exécution : 2026-12-05 23:01 (CET)
- Code de sortie : 0

```
python3 scripts/jury_check.py
jury-check : OK — 92 tests, 9/9 scénarios, cassettes vertes, fit 32 Go
page : docs/JURY-CHECK.md
```

## Ce que la commande a produit

| contrôle | résultat | détail |
| --- | --- | --- |
| tests unitaires | ok | 92 tests |
| scénarios en replay | ok | 9/9 terminés · live uniquement : cyber-brief-live |
| cassettes contre outils réels | ok | toutes les cassettes sont cohérentes avec les outils |
| diagnostic d'installation | ok | prêt |
| dimensionnement 32 Go | ok | qwen2.5-coder-32b 32.8 B Q4 30.4 Go 1.6 Go |

Le détail reproductible est dans [`../JURY-CHECK.md`](../JURY-CHECK.md), régénéré par la même commande.
Cette page-ci ne porte que la date et la sortie de l'exécution : elle existe pour qu'un jury puisse
constater que la vérification a été relancée la veille de la clôture, pas seulement au moment de la rédaction.
