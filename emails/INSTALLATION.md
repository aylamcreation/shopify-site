# Email relance panier abandonné — AYLAM CRÉATION

## Vos paniers abandonnés actuels (mai 2026)

| Client | Email | Montant | Produit(s) |
|--------|-------|---------|------------|
| Ryzlene Hm | lns37@icloud.com | 51,70 € | Coffret Rose + Coffret Blanc |
| Anonyme | marjanca.vanesa.s146@... | 23,90 € | Coffret Bleu |
| Aya El Rhorfi | ayaelrhorfi89@gmail.com | 28,80 € | Coffret Rose |

**Valeur totale récupérable (3 paniers récents) : ~104,40 €**

---

## Installer le template en 3 étapes

### Étape 1 — Ouvrir la notification
1. Aller dans **Shopify Admin** → **Paramètres** (⚙️)
2. Cliquer sur **Notifications**
3. Dans la section *Notifications client*, cliquer sur **Panier abandonné**

### Étape 2 — Personnaliser l'objet de l'email
Remplacer l'objet actuel par :
```
{% if customer.first_name != blank %}{{ customer.first_name }}, votre panier vous attend ✨{% else %}Votre panier AYLAM CRÉATION vous attend ✨{% endif %}
```

### Étape 3 — Coller le template HTML
1. Cliquer sur **Modifier le code HTML de l'email**
2. Sélectionner tout le contenu existant (Ctrl+A / Cmd+A)
3. Coller le contenu du fichier `abandoned-cart-notification.html`
4. Cliquer sur **Enregistrer**

### Étape 4 — Tester (recommandé)
- Cliquer sur **Envoyer un email de test** pour vérifier le rendu

---

## Activer l'envoi automatique

Dans **Shopify Admin** → **Marketing** → **Automatisations** :
- Vérifier que l'automatisation **Email de relance panier abandonné** est activée (toggle vert)
- Shopify envoie automatiquement l'email **10 heures** après l'abandon par défaut

---

## Design du template

- Couleurs : noir `#1a1a1a` + or `#c8a96e` + fond crème `#faf8f5`
- Typographie : Georgia (serif) pour le titre, Arial pour le texte
- Affiche dynamiquement : produits, photos, prix, total
- Bouton CTA : "Finaliser ma commande"
- Compatible mobile et desktop
- Entièrement en français
