# Journal d'usage de l'IA

| étape | Outil IA et objectif du prompt | Ce que j'ai retenu | Ce que j'ai vérifié, modifié ou rejeté |
|---|---|---|---|
| fiche 1 | Claude : comprendre la passerelle NAT | Elle donne aux sous-réseaux privés un accès sortant à internet. Elle est placée dans un sous-réseau public, qui a une route vers la passerelle Internet. | J'ai proposé ma propre explication, puis corrigé ma justification sur la traduction d'adresses. |
| fiche 1 | Claude : comprendre l'erreur 403 `eks:CreateCluster` | Mon compte dans le cours guidé n'avait pas le droit de créer un cluster. Une partie des ressources (dont la passerelle NAT) avait été créée et coûtait. | J'ai contrôlé avec `terraform state list`, détruit les ressources, puis créé le cluster dans le Learner Lab. |

