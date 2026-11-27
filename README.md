# ContactsV4

Application Android de gestion de contacts écrite en **Kotlin** avec une interface **XML**.
Les contacts sont persistés dans une base **SQLite** (API native, sans Room) et affichés au travers
d'une architecture à base de **fragments**, d'un **ViewModel** et de **coroutines**.

Il s'agit d'un projet de travaux pratiques (TP) Android : la version 4 ajoute aux versions
précédentes un écran de **préférences**, l'affichage de la position d'un contact sur
**Google Maps** et une gestion plus propre des photos et de la navigation.

## Fonctionnalités

- **Liste des contacts** chargée depuis SQLite, triée par nom puis prénom (insensible à la casse).
- **Recherche** instantanée sur le nom, le prénom ou le numéro de téléphone (sous-chaîne, avec
  échappement des caractères joker `LIKE` et des apostrophes).
- **Fiche contact** : création, modification et suppression, avec confirmation de suppression
  qui survit à une rotation de l'écran.
- **Photos** : choix depuis la galerie ou capture avec l'appareil photo (stockage via `FileProvider`).
- **Appels et e-mails** : ouverture du composeur (`ACTION_DIAL`, sans permission `CALL_PHONE`) et
  de l'application mail (`mailto:`).
- **Préférences utilisateur** : taille de police, couleur d'affichage et bouton « Appeler » dans la
  liste (enregistrées dans les `SharedPreferences`).
- **Google Maps** : marqueur sur la position GPS du contact (lorsqu'elle est renseignée).
- **Interface personnalisée** : palette Material 3 teal/bleu, cartes arrondies et barre
  d'application aux couleurs de la marque.
- **6 contacts de démonstration** insérés automatiquement au premier lancement.

## Stack technique

| Élément | Technologie |
| --- | --- |
| Langage | Kotlin (compilation intégrée à AGP 9, JVM 17) |
| Android | compileSdk 37 (minSdk 24, targetSdk 34) |
| Interface | XML + ViewBinding, Material Components |
| Architecture | Une `MainActivity`, plusieurs fragments, `ViewModel` + `LiveData` |
| Asynchronisme | Coroutines Kotlin (`Dispatchers.IO`) |
| Persistance | SQLite native (`SQLiteOpenHelper`), DAO sans Room |
| Cartographie | Google Maps SDK for Android (play-services-maps 18.2.0) |
| Préférences | AndroidX Preference (`PreferenceFragmentCompat`) |
| Build | Gradle 9.9.2 (Android Gradle Plugin 9.4.1), Kotlin DSL |

## Prérequis

- **Android Studio** Koala ou plus récent, avec le SDK Android 37 installé (Gradle le
  télécharge automatiquement si nécessaire).
- Un **émulateur** (avec Google Play pour afficher la carte) ou un appareil physique.
- Une **clé d'API Google Maps** (facultative : sans elle, tout fonctionne sauf les tuiles de la
  carte, qui apparaissent en gris).

## Installation et lancement

1. Clonez le dépôt puis ouvrez le dossier dans Android Studio. Laissez la synchronisation Gradle
   se terminer (acceptez les mises à jour du plugin Gradle / du SDK si Android Studio les propose).

   ```bash
   git clone https://github.com/ahmedbenkhmis/ContactsV4.git
   cd ContactsV4
   ```

2. **Clé Google Maps** : créez une clé dans la console Google Cloud en activant l'API
   « Maps SDK for Android », puis ajoutez une ligne dans `local.properties` à la racine du
   projet (ce fichier est ignoré par Git et n'est donc jamais publié) :

   ```properties
   MAPS_API_KEY=votre_cle_ici
   ```

   La clé est lue par `app/build.gradle.kts` et injectée dans le manifeste via
   `manifestPlaceholders`.

3. Lancez l'application sur un émulateur ou un appareil avec le bouton **Run ▶**.

   En ligne de commande :

   ```bash
   ./gradlew installDebug
   ```

## Structure du projet

```text
app/src/main/java/com/example/contactsv4/
├── MainActivity.kt                         hôte des fragments + barre d'application (Paramètres)
├── data/
│   ├── Contact.kt                           modèle de données (+ conversion en ContentValues)
│   ├── ContactContract.kt                   constantes : base, table et colonnes
│   ├── ContactDbHelper.kt                   SQLiteOpenHelper (singleton, création + 6 contacts de démo)
│   └── ContactDao.kt                        unique classe contenant du SQL (CRUD + recherche)
├── prefs/
│   └── PreferencesManager.kt                lecture/conversion des préférences d'affichage
├── ui/
│   ├── ContactViewModel.kt                  ViewModel partagé (coroutines + Dispatchers.IO)
│   ├── UiEvent.kt                           événements ponctuels (messages, navigation)
│   ├── ListeContactsFragment.kt             liste, filtre, bouton « + », bouton Appeler
│   ├── ContactAdapter.kt                    RecyclerView (ListAdapter + DiffUtil)
│   ├── DetailContactFragment.kt             créer / modifier / supprimer, photos, appels, e-mails
│   ├── ConfirmDeleteDialogFragment.kt       dialogue de confirmation (survit à la rotation)
│   ├── CarteContactFragment.kt              Google Maps + marqueur du contact
│   └── ParametresFragment.kt                PreferenceFragmentCompat
└── util/
    ├── ContactValidator.kt                  validation des champs
    ├── PhotoLoader.kt / PhotoStorage.kt      chargement et stockage des photos
    └── Intents.kt                           composition des intents (appel, mail, galerie, caméra)

app/src/main/res/
├── layout/                                  layouts XML (activité, fragments, item de liste)
├── xml/preferences.xml                      définition de l'écran de préférences
└── xml/file_paths.xml                       chemins autorisés au FileProvider

app/src/androidTest/.../ContactDaoTest.kt    tests instrumentés du DAO
docs/GUIDE_PAS_A_PAS.md                      guide pour refaire le TP étape par étape
docs/COMPTE_RENDU.md                         trame du compte rendu + réponses aux questions
```

## Qualité du code

- Le SQL est **centralisé dans `ContactDao`** : toutes les valeurs variables passent par des
  arguments `?` (`selectionArgs`), ce qui protège contre les injections et gère correctement les
  apostrophes (ex. « O'Neil »).
- Chaque `Cursor` est fermé avec `use { }` et les index de colonnes sont récupérés une seule fois
  via `getColumnIndexOrThrow()`.
- Les opérations de base de données sont **bloquantes** : elles sont exécutées hors du thread
  principal grâce à `withContext(Dispatchers.IO)` dans le `ViewModel`.
- `ContactDbHelper` est un **singleton** construit avec `applicationContext` pour éviter les fuites
  d'activité.
- Aucune permission dangereuse n'est demandée : l'appel passe par `ACTION_DIAL` et la caméra par
  `ACTION_IMAGE_CAPTURE` avec une URI fournie par un `FileProvider`.

## Tests

- **Manuels** : scénarios de la section 8 du TP, repris dans `docs/COMPTE_RENDU.md`.
- **Automatiques (DAO)** : avec un appareil ou émulateur connecté :

  ```bash
  ./gradlew connectedDebugAndroidTest
  ```

## Captures d'écran

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/liste.png" width="240" alt="Liste des contacts"><br>Liste chargée depuis SQLite</td>
    <td align="center"><img src="docs/screenshots/detail.png" width="240" alt="Fiche contact"><br>Fiche contact (modification)</td>
    <td align="center"><img src="docs/screenshots/parametres.png" width="240" alt="Paramètres"><br>Écran Paramètres</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/liste_preferences.png" width="240" alt="Liste avec préférences"><br>Grande taille, bleu, bouton Appeler</td>
    <td align="center"><img src="docs/screenshots/carte.png" width="240" alt="Carte"><br>Position du contact sur Google Maps</td>
    <td></td>
  </tr>
</table>

## Documentation complémentaire

- [Guide pas à pas](docs/GUIDE_PAS_A_PAS.md) — reconstruire le projet étape par étape.
- [Compte rendu](docs/COMPTE_RENDU.md) — trame de rapport et réponses aux questions du TP.

## Limites connues

- Sans clé `MAPS_API_KEY`, les tuiles de la carte ne s'affichent pas (fond gris).
- `LIKE` / `COLLATE NOCASE` de SQLite ne comparent sans casse que les caractères ASCII
  (par exemple `é` et `É` ne sont pas considérés comme égaux).
- La base est en version 1 : aucune migration `onUpgrade` n'est encore définie.
