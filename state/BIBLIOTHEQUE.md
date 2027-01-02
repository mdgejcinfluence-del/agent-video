# Bibliothèque de prompts

2 fiche(s) : 1 validée(s), 0 testée(s), 1 à vérifier, 0 rejetée(s).

- **validé** : vérifiée, et montrée dans une vidéo qui a passé tous ses contrôles. C'est ce qui peut entrer dans l'e-book.
- **testé** : vérifiée aujourd'hui (essai réel sur Gemini pour un prompt ; page officielle relue pour une commande ou un réglage).
- **à vérifier** : écrite, pas encore vérifiée (pas de clé Gemini, ou page officielle non confirmée). Jamais publiée dans cet état.
- **rejeté** : l'essai a échoué ou la réponse était inutilisable.

| Identifiant | Titre | Catégorie | Outil | Type | Statut | Vérification | Date | Vidéos |
|---|---|---|---|---|---|---|---|---|
| P-0002 | Tes consignes permanentes pour ChatGPT | Commandes et fonctions méconnues | ChatGPT | reglage | validé | page officielle relue | 2026-11-11 | demo-p2_consignes, 20261112-2005-consignes, 20261114-1329-consignes, 20261115-1356-consignes, 20261116-1954-consignes, 20261117-2059-consignes, 20261119-2037-consignes, 20261120-1814-consignes, 20261121-1910-consignes, 20261122-2143-consignes, 20261125-1949-consignes, 20261127-1632-consignes, 20261128-1810-consignes, 20261130-2239-consignes, 20261203-1137-consignes, 20261204-1824-consignes, 20261206-1539-consignes, 20261207-2306-consignes, 20261211-1040-consignes, 20261213-1046-consignes, 20261215-1359-consignes, 20261217-1253-consignes, 20261218-1235-consignes, 20261219-1536-consignes, 20261220-1206-consignes, 20261221-1429-consignes, 20261222-1356-consignes, 20261223-1910-consignes, 20261224-2057-consignes, 20261225-1657-consignes, 20261226-1757-consignes, 20261227-1829-consignes, 20261228-2024-consignes, 20261229-2211-consignes, 20261230-1941-consignes, 20270101-1455-consignes, 20270102-1336-consignes |
| P-0001 | Cinq idées de business adaptées à ton budget | Business et entrepreneuriat | ChatGPT | prompt | à vérifier | non testé (aucune clé GEMINI_API_KEY) | — | demo-p1_business, 20261112-1458-business, 20261113-1424-business, 20261114-2008-business, 20261115-1857-business, 20261117-1552-business, 20261118-1830-business, 20261120-1519-business, 20261121-1441-business, 20261122-1434-business, 20261124-2041-business, 20261126-2129-business, 20261128-1529-business, 20261129-2032-business, 20261202-1327-business, 20261203-2108-business, 20261205-1540-business, 20261206-2029-business, 20261208-2150-business, 20261212-1104-business, 20261214-1111-business, 20261216-2007-business, 20261217-1819-business, 20261218-1618-business, 20261219-1922-business, 20261220-1920-business, 20261221-1911-business, 20261223-1338-business, 20261224-1345-business, 20261225-1334-business, 20261226-1254-business, 20261227-1302-business, 20261228-1547-business, 20261229-1455-business, 20261230-1406-business, 20261231-1427-business, 20270101-1754-business, 20270102-2024-business |

## P-0002 — Tes consignes permanentes pour ChatGPT

- **Catégorie** : Commandes et fonctions méconnues · **Outil** : ChatGPT · **Type** : reglage
- **Fonction recherchée** : Texte à coller une fois dans les instructions personnalisées : ChatGPT en tient compte dans toutes les discussions
- **Statut** : validé — page officielle relue (help.openai.com — ChatGPT Custom Instructions), le 2026-11-11
- **Vidéo(s)** : demo-p2_consignes (essai), 20261112-2005-consignes (essai), 20261114-1329-consignes (essai), 20261115-1356-consignes (essai), 20261116-1954-consignes (essai), 20261117-2059-consignes (essai), 20261119-2037-consignes (essai), 20261120-1814-consignes (essai), 20261121-1910-consignes (essai), 20261122-2143-consignes (essai), 20261125-1949-consignes (essai), 20261127-1632-consignes (essai), 20261128-1810-consignes (essai), 20261130-2239-consignes (essai), 20261203-1137-consignes (essai), 20261204-1824-consignes (essai), 20261206-1539-consignes (essai), 20261207-2306-consignes (essai), 20261211-1040-consignes (essai), 20261213-1046-consignes (essai), 20261215-1359-consignes (essai), 20261217-1253-consignes (essai), 20261218-1235-consignes (essai), 20261219-1536-consignes (essai), 20261220-1206-consignes (essai), 20261221-1429-consignes (essai), 20261222-1356-consignes (essai), 20261223-1910-consignes (essai), 20261224-2057-consignes (essai), 20261225-1657-consignes (essai), 20261226-1757-consignes (essai), 20261227-1829-consignes (essai), 20261228-2024-consignes (essai), 20261229-2211-consignes (essai), 20261230-1941-consignes (essai), 20270101-1455-consignes (essai), 20270102-1336-consignes (essai)

**Prompt complet**

```
Je m'appelle [prénom] et je vis à [ville]. Je suis [métier]. Réponds-moi toujours en français simple, avec des phrases courtes. Donne-moi des étapes numérotées et un exemple concret. Si ma demande n'est pas claire, pose-moi une question avant de répondre.
```

**Exemple d'utilisation** : [prénom] = Awa, [ville] = Cotonou, [métier] = vendeuse de tissus en ligne

**Résultat attendu** : ChatGPT applique ces consignes à toutes les discussions, sans que tu les répètes.

**Personnalisation** : Remplace [prénom], [ville] et [métier], puis ajoute tes préférences : le ton, la longueur des réponses, la langue.

## P-0001 — Cinq idées de business adaptées à ton budget

- **Catégorie** : Business et entrepreneuriat · **Outil** : ChatGPT · **Type** : prompt
- **Fonction recherchée** : Obtenir cinq activités possibles avec un petit capital : investissement, clients, risques, prix, premières étapes
- **Statut** : à vérifier — non testé (aucune clé GEMINI_API_KEY)
- **Vidéo(s)** : demo-p1_business (essai), 20261112-1458-business (essai), 20261113-1424-business (essai), 20261114-2008-business (essai), 20261115-1857-business (essai), 20261117-1552-business (essai), 20261118-1830-business (essai), 20261120-1519-business (essai), 20261121-1441-business (essai), 20261122-1434-business (essai), 20261124-2041-business (essai), 20261126-2129-business (essai), 20261128-1529-business (essai), 20261129-2032-business (essai), 20261202-1327-business (essai), 20261203-2108-business (essai), 20261205-1540-business (essai), 20261206-2029-business (essai), 20261208-2150-business (essai), 20261212-1104-business (essai), 20261214-1111-business (essai), 20261216-2007-business (essai), 20261217-1819-business (essai), 20261218-1618-business (essai), 20261219-1922-business (essai), 20261220-1920-business (essai), 20261221-1911-business (essai), 20261223-1338-business (essai), 20261224-1345-business (essai), 20261225-1334-business (essai), 20261226-1254-business (essai), 20261227-1302-business (essai), 20261228-1547-business (essai), 20261229-1455-business (essai), 20261230-1406-business (essai), 20261231-1427-business (essai), 20270101-1754-business (essai), 20270102-2024-business (essai)

**Prompt complet**

```
Agis comme un consultant spécialisé dans la création de petites entreprises en Afrique de l'Ouest. Je vis à [ville] et je dispose d'un capital de [montant]. Propose-moi 5 activités adaptées à mon budget et à mon environnement. Pour chacune, détaille les investissements nécessaires, les clients potentiels, les risques, les prix possibles et les premières étapes pour démarrer. Ne propose pas de revenus garantis.
```

**Exemple d'utilisation** : [ville] = Cotonou, [montant] = 50 000 FCFA

**Résultat attendu** : Une liste de cinq activités, chacune détaillée : investissement, clients, risques, prix possibles, premières étapes.

**Personnalisation** : Remplace [ville] et [montant]. Tu peux ajouter ce que tu sais faire, le temps dont tu disposes et ce que tu ne veux pas vendre.
