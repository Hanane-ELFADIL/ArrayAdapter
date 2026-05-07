# ArrayAdapter — Liste avec ArrayAdapter Simple



##  Description

Application Android affichant une **liste de 20 nombres en lettres** (de "Un" à "Vingt") en utilisant un `ArrayAdapter` avec le layout système par défaut d'Android.

---

##  Fonctionnalités

- Affichage d'une **liste verticale** de 20 éléments
- Utilisation de `ArrayAdapter` avec `simple_list_item_1`
- Style d'affichage **par défaut Android**

---

##  Aperçu

```
┌───────────────┐
│  Un           │
│  Deux         │
│  Trois        │
│  Quatre       │
│  Cinq         │
│  ...          │
│  Vingt        │
└───────────────┘
```

---

##  Code Principal

```java
String[] tableau = {"Un","Deux","Trois","Quatre","Cinq",
                    "Six","Sept","Huit","Neuf","Dix",
                    "Onze","Douze","Treize","Quatorze",
                    "Quinze","Seize","Dix-sept","Dix-huit",
                    "Dix-neuf","Vingt"};

ArrayAdapter<String> adapter = new ArrayAdapter<>(
    this,
    android.R.layout.simple_list_item_1,
    tableau
);

ListView lv = findViewById(R.id.liste1);
lv.setAdapter(adapter);
```

---

##  Composants Utilisés

| Composant | Rôle |
|-----------|------|
| `ListView` | Affichage de la liste |
| `ArrayAdapter` | Lien entre données et vues |
| `simple_list_item_1` | Layout système Android |

---

##  Structure

```
ArrayAdapter/
├── app/src/main/
│   ├── java/.../MainActivity.java
│   ├── res/layout/activity_main.xml
│   └── AndroidManifest.xml
└── build.gradle
```

---

##  Lancement

1. Ouvrir dans **Android Studio**
2. Lancer sur émulateur **Pixel 3 / API 36**