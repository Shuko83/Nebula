# Tester Nebula

Les tests de Nebula s'écrivent avec [Qt Test](https://doc.qt.io/qt-6/qtest-overview.html) (QTest) : un exécutable
par classe testée, enregistré auprès de CTest, que la CI lance sur chaque pull request. Ils s'écrivent autant que
possible pilotés par les données (*data-driven*) : une fonction de test, une table de cas.

## Lancer les tests

Les tests sont construits avec le reste du dépôt ; l'option CMake `NEBULA_BUILD_TESTS` (`ON` par défaut) permet de
s'en passer. Depuis le dossier de build :

```bash
cmake --build . --config Debug
ctest -C Debug --output-on-failure
```

- Avec Visual Studio, chaque projet compile ses fichiers en parallèle (`/MP`, que donne le `CMakeLists.txt` racine,
  issue #146), et l'IDE construit plusieurs projets à la fois. `cmake --build`, lui, ne construit qu'un projet à la
  fois, sauf avec `--parallel`, ou une fois définie la variable d'environnement `CMAKE_BUILD_PARALLEL_LEVEL`, le nombre
  de projets à construire ensemble (`setx CMAKE_BUILD_PARALLEL_LEVEL 8` sous Windows, pour les terminaux ouverts
  ensuite).
- `ctest -R TestUniverse` ne lance que les tests dont le nom correspond.
- `ctest -V` affiche le journal de chaque test, même réussi.
- Un exécutable accepte les options de QTest : `TestUniverse.exe saveAndLoad` ne lance qu'une fonction,
  `TestUniverse.exe saveAndLoad:QDate` qu'un cas, `-functions` les liste. Lancé hors de CTest, il doit trouver
  `Core.dll` et le Qt du build dans `PATH` (voir plus bas).
- Avec Visual Studio, chaque test est un projet du dossier `tests` de la solution, débogable tel quel : son
  environnement de débogage (`VS_DEBUGGER_ENVIRONMENT`) contient déjà ce qu'il faut.

Un test échoué fait échouer la CI (étape **Test** de `cmake-win-msvc-2022_Qt6.12.yml`) : une PR ne se fusionne
qu'avec des tests verts.

### Couverture

La CI lance les tests sous [OpenCppCoverage](https://github.com/OpenCppCoverage/OpenCppCoverage), qui mesure ce
qu'ils couvrent du code du dépôt (`Core`, `Application`, `Plugins`, `NebulaStudio`, `StudioPlugin`, `exemple`), sans
celui des tests ni ce que CMake génère, et l'envoie à SonarQube Cloud (issue #147). La quality gate du projet demande
que 80 % des lignes qu'ajoute ou change une PR soient couvertes : en deçà, l'étape **Analyze on SonarQube Cloud** fait
échouer la CI, et la PR ne se fusionne pas. La page de la PR sur
[SonarQube Cloud](https://sonarcloud.io/project/overview?id=Shuko83_Nebula) montre les lignes non couvertes.

Pour la mesurer en local, d'un build Debug (OpenCppCoverage lit les lignes dans les PDB, qu'un build Release n'a
pas), depuis la racine du dépôt :

```bash
OpenCppCoverage --cover_children --modules <build> --sources <dépôt> --excluded_sources <dépôt>\tests --excluded_sources <build> --working_dir <build> -- ctest -C Debug
```

Le rapport HTML est écrit dans `CoverageReport-<date>/`.

### Installeur

L'installeur de NebulaStudio (issue #140) n'est construit ni par le build ni par la CI des PR : seulement par
`release.yml`, sur un tag ou une PR qui le modifie. En local, il faut [Inno Setup](https://jrsoftware.org/isinfo.php) 6,
dans `C:\Program Files (x86)\Inno Setup 6` ou dans `PATH`, puis, depuis le dossier de build, un build Release de
NebulaStudio, `StudioPlugin` et `StandardPlugin` :

```bash
cpack -C Release
```

écrit `NebulaStudio_<version>_<plateforme>_<compilateur>_Qt<x.y>_setup.exe` dans le dossier de build. Sans Inno Setup,
`cpack -G ZIP -C Release` met dans un zip ce que l'installeur installe. `TestInstallerContent` vérifie ce contenu sans
rien construire d'autre. Sous Windows, `cpack` peut être celui de Chocolatey : appeler celui du dossier de `cmake`.

`tests/Package/TestInstaller.ps1 -Installer <setup.exe> -Folder <dossier qui n'existe pas>` fait ce que fait
`release.yml` : il installe NebulaStudio pour l'utilisateur, avec son raccourci et son entrée dans Paramètres >
Applications, le lance, le ferme, puis le désinstalle. Sur un poste où NebulaStudio est déjà installé, il remplacerait
cette installation : il est fait pour la machine jetable de la CI.

## Organisation

| Dossier | Contenu |
| --- | --- |
| `tests/CMakeLists.txt` | `nebula_add_test()`, `nebula_add_test_plugin()`, la sortie des tests dans `<build>/tests/bin[/<config>]` |
| `tests/Components/` | Bibliothèque statique `TestComponents` : les composants écrits pour les tests |
| `tests/Plugins/` | Les plugins écrits pour les tests, chargés depuis leur fichier : `FirstPlugin`, `SecondPlugin`, `ThirdPlugin` |
| `tests/Core/` | Un test par classe de Core : `TestComponent`, `TestComponentFactory`, `TestPluginManager`, `TestUniverse` (des instances écrites puis posées ailleurs sous des noms libres, avec leurs liens, ou refusées, et les liens et les fichiers de réglages verrouillés pendant l'exécution compris), `TestGalaxy` (une galaxy posée, en partie aussi, sans les composants d'un plugin inconnu, ce qui lui manque, à elle et aux galaxies qu'elle tient, et quand il change, ses interfaces, ses propriétés exposées, son édition, sa relecture et son copier-coller compris), `TestStargate`, `TestSettingsFile` (son nom, ce qu'il tient, ce qu'il lit et écrit pendant l'exécution, ses changements refusés pendant l'exécution, et ses valeurs lues et écrites hors exécution) |
| `tests/Application/` | `TestNebulaApplication` : ce qu'elle donne à `QCoreApplication`, la galaxy trouvée dans ses dossiers ou refusée, ses plugins, la ligne de commande lue seule, avec celle du `main` ou pas du tout, ses arguments donnés aux propriétés des instances ou refusés, la description et l'icône de l'exécutable, la galaxy lancée par `exec()` et son code de sortie, `failed()` et la boîte d'échec, et les messages (niveau, fichier, console, logger). Sans `QApplication` à lui (`QTEST_APPLESS_MAIN`) : chaque test construit la sienne, avec sa ligne de commande, l'une après l'autre |
| `tests/NebulaStudio/` | Les classes de NebulaStudio qui se passent de sa fenêtre : `TestColors`, `TestTheme` (les contrastes de ses couleurs, la palette du schéma choisi, gardé quand celui du système change, et les bords des cases à cocher et des champs que dessine son style, lus pixel par pixel), `TestPluginModel`, `TestComponentModel`, `TestEditionView` (son zoom, son déplacement, et ce qu'elle dit de la scène montrée et de ce qu'elle en montre), `TestSceneOverview` (la vue d'ensemble : toute la scène, dans ses proportions, celle que montre la vue, ce qu'elle en montre encadré, la vue déplacée par un clic ou un glisser, la scène laissée telle quelle), `TestPreferences` (les préférences, le style des liens, le schéma du thème, la langue et la vue d'ensemble montrée ou non, dans un fichier JSON temporaire : ses objets, ce qu'il a d'autre gardé, illisible), `TestLanguage` (la langue choisie d'après des langues données, ce qui est dit quand ce n'est pas celle demandée, et les traductions embarquées, celles de Qt comprises), `TestTranslations` (`cmake -P` : aucun texte du `.ts` à traduire), `TestEditionScene` (la zone d'édition : tracé d'un lien dans chaque style, depuis chaque bord, sélection et suppression d'un lien, liens d'une interface retirée, sous-menu **Bind to** d'une interface consommée, ancres d'un lien, bord du point d'une interface choisi par Maj + clic droit, enregistré, gardé quand les interfaces sont refaites, et la stargate d'**Expose...** posée de son côté, lignes des interfaces échangées par **Swap with**, de genres différents aussi, enregistrées et gardées au renommage sur place, et points de dérivation : un lien tiré d'un autre par Maj + glisser, depuis son trait ou une de ses ancres, ou refusé, le point déplacé, le trait partagé dessiné une fois, sélectionné, supprimé ou ancré d'un coup, le point retiré, enregistré, retrouvé quand les liens sont refaits, et verrouillé pendant l'exécution, un fichier de réglages sélectionné seul et le menu qui ouvre son texte, et le copier-coller : les instances copiées, coupées ou dupliquées, collées sous des noms libres, décalées ou là où le menu est ouvert, avec leurs couleurs, leurs points, leurs liens, leurs ancres et leurs points de dérivation, dans une galaxy ouverte aussi, sans les stargates ni les liens vers d'autres, refusées sur un cycle et pendant l'exécution, et la marque d'une galaxy posée en partie, qui suit sa relecture), `TestComponentFinder` (la recherche des instances de la zone d'édition : par leur nom ou celui de leur composant, l'une après l'autre, la vue centrée sur celle trouvée, ce que propose son popup, et celles des galaxies posées, à toute profondeur, nommées d'après leurs galaxies, après celles de l'application, la galaxy de celle trouvée demandée à la vue, ou rien quand elle ne la montre pas), `TestSceneCommand` (l'historique de la zone d'édition : chaque édition, à la souris, par un menu, une touche ou `edit()`, est une étape, un collage, une coupe ou une duplication aussi, un glisser une seule, annulée puis refaite à l'identique, les liens d'une instance supprimée compris, une galaxy rendue sans relire son fichier, ses étapes obsolètes une fois sa scène fermée, rien pendant l'exécution), `TestPropertyEditor` (ses groupes, qui suivent les objets qu'une propriété ajoute ou détruit, une valeur écrite à travers son édition, et la page d'un fichier de réglages à la place de celle d'un composant), `TestSettingsValueEditor` (les valeurs d'un fichier de réglages : par instance, celles par défaut en italique, éditées et écrites dans le fichier ou refusées, un fichier qui n'existe pas ou illisible, le fichier suivi sur le disque, ses entrées et le nom de leurs instances, et l'exécution), `TestSettingsTextDialog` (le texte d'un fichier de réglages : montré, refusé tant que ce n'est pas un objet JSON, écrit tel quel, son dossier créé, la fenêtre ouverte quand il ne s'écrit pas, et le fichier suivi, sauf ce qui a été tapé), `TestSettingsDialog` (la fenêtre d'un fichier de réglages : ses composants et ses groupes d'objets cochés, partiellement ou non, son filtre et **Held only**, le nombre de propriétés tenues, son nom refusé, ce qu'elle donne au fichier, et pourquoi elle ne montre rien), `TestGalaxyModel`, `TestGalaxyPanel` (l'onglet **Galaxies** : sa fiche et les galaxies qu'il ouvre, celle à qui manquent des plugins comprise, pas une illisible), `TestProblemList` (la liste des problèmes : les interfaces liées à rien, ce qui manque aux galaxies, qu'elle suit, et la ligne activée), `TestEditionZone` (la question avant d'enregistrer une galaxy posée en partie, par **Save Galaxy** ou en la quittant : refusée, rien n'est écrit) |
| `tests/StudioPlugin/` | Les composants de `StudioPlugin`, chargés depuis son fichier : `TestStudioPlugin` (la galaxy de NebulaStudio ouverte, ses parties opérationnelles, sa fenêtre et ses menus pendant l'exécution, ses parties qui partent avec le `Studio` et reviennent avec un autre, l'arrêt de l'application qu'elle assemble, le thème choisi dans **View** > **Theme**, gardé pour le lancement suivant, la vue d'ensemble masquée puis remontrée par **View** > **Overview**, gardée de même, le menu **Edit** qui suit son historique, le dossier de la liste des galaxies, le projet ouvert à son démarrage, les instances de ses galaxies trouvées au-dessus de la zone d'édition, leur galaxy ouverte, puis quittée, les composants de mise en page, et l'aller-retour de son fichier), `TestStudioInFrench` et `TestStudioLanguageNotAvailable` (la galaxy lancée, un exécutable par cas, la langue n'étant choisie qu'une fois par processus : sa fenêtre en français ; la boîte qui dit qu'une langue manque, une seule fois) |
| `tests/StandardPlugin/` | Les composants de `StandardPlugin`, chargés depuis son fichier et consommés depuis le test par les interfaces de `Nebula::Standard`, comme le fait un autre plugin : `TestLogComponent` (ses interfaces et leurs types, les messages écrits sous sa catégorie, à leur niveau, après leur source, ses noms refusés, rien de filtré en édition, le niveau du processus pendant l'exécution, sur une catégorie du test, à côté des règles de l'application et sous un filtre posé après lui, son pilotage et ses NOTIFY, les instances en cours qui le partagent, le niveau gardé par un fichier de réglages, et l'aller-retour d'un projet), `TestHistoryComponent` (ses commandes faites, défaites et refaites étape par étape, oubliées par une nouvelle, au-delà de sa taille ou à son arrêt, obsolètes sautées, défaire et refaire désactivés, une commande composée, ce qui est poussé ou défait pendant qu'une commande tourne, et l'aller-retour d'un projet) |
| `tests/exemple/` | Les composants d'un plugin d'exemple, chargés depuis son fichier comme le fait une application : `TestWidgetsPlugin` (la fenêtre principale, sa barre, les actions et le compteur, assemblés par leurs interfaces), le seul test qui dépend d'un exemple, celui qu'il teste |
| `tests/Package/` | Ce que le build donne, sans exécutable Qt Test (#139) : `TestPackageName`, un script lancé par `cmake -P` (les fonctions de `cmake/PackageName.cmake` sur des valeurs données, puis le nom du paquet et celui de l'installeur de NebulaStudio de ce build), et, sous Windows, `TestVersionDetailsNebulaStudio`, `TestVersionDetailsCore` et `TestVersionDetailsStandardPlugin`, un script PowerShell qui lit la ressource de version du binaire : sa description, sa version et ses quatre nombres, et `TestInstallerContent` (#140), un script lancé par `cmake -P` qui installe le composant `NebulaStudio`, ce que CPack met dans l'installeur, dans `<build>/tests/Package/installer/<config>`, puis vérifie ce qui y est : NebulaStudio, les DLL de Nebula, de Qt et du runtime du compilateur, les deux plugins de sa galaxy et rien d'autre dans `plugins/`, sa galaxy, les licences, et ni bibliothèque d'import, ni en-tête, ni traduction. `TestInstaller.ps1`, à côté, n'est pas un test de CTest : `release.yml` le lance sur l'installeur construit par CPack, qu'il installe sans un mot pour l'utilisateur, dont il lance NebulaStudio jusqu'à sa fenêtre puis le ferme, et qu'il désinstalle (voir [Installeur](#installeur)) |

Les tests et leurs plugins ne sont ni installés ni copiés dans le paquet.

### `nebula_add_test()`

```cmake
nebula_add_test(TestUniverse LINK_LIBRARIES TestComponents)
```

Crée l'exécutable `<NAME>` à partir de `<NAME>.cpp` (et de `SOURCES`), le lie à `Qt6::Test` et à `LINK_LIBRARIES`,
active AUTOMOC et AUTORCC, et l'enregistre auprès de CTest. Il reçoit :

- `NEBULA_TEST_PLUGINS_DIR` et `NEBULA_OTHER_TEST_PLUGINS_DIR`, les dossiers des plugins de test (voir plus bas),
  construits avant lui ;
- `NEBULA_VERSION`, la version du projet.

Il ne dépend d'aucun plugin d'exemple. `TestWidgetsPlugin` reçoit en plus, de `tests/exemple/CMakeLists.txt`,
`NEBULA_EXAMPLE_PLUGINS_DIR`, le dossier de `WidgetsPlugin`, construit avant lui ; `TestStudioPlugin`, de
`tests/StudioPlugin/CMakeLists.txt`, `NEBULA_STUDIO_PLUGINS_DIR`, le dossier de `StudioPlugin`, construit avant lui, et
`NEBULA_STUDIO_GALAXY`, la galaxy de NebulaStudio des sources, celle qu'on édite ; `TestLogComponent` et
`TestHistoryComponent`, de `tests/StandardPlugin/CMakeLists.txt`, `NEBULA_STANDARD_PLUGINS_DIR`, le dossier de
`StandardPlugin`, construit avant eux.

CTest le lance avec, devant `PATH`, le dossier de Qt puis celui de `Core.dll`, la plateforme `offscreen` (aucune
fenêtre ne s'ouvre, en local comme en CI) et `QT_FORCE_STDERR_LOGGING=1`, sans quoi Windows n'envoie le journal de
QTest qu'au débogueur. Le Qt du build passe avant le dossier de `Core.dll` : celui que windeployqt y a copié pour
NebulaStudio n'a pas la plateforme `offscreen`.

Cette plateforme a ses limites : elle n'a pas de polices (un texte montré, celui d'un `QLabel` visible, avertit qu'elle
ne trouve pas leur dossier) et avertit qu'elle ne suit pas les contraintes de taille d'une fenêtre (`This plugin does
not support propagateSizeHints()`) quand une fenêtre montrée change la taille qu'elle demande, celle d'une
`QMainWindow` avec une barre d'outils, ou dont un widget est masqué puis remontré. Un test évite le premier en vérifiant
la visibilité sans montrer le texte (`isVisibleTo()`), et attend le second par `QTest::ignoreMessage()`, autant de fois
qu'il change cette taille, ou l'évite dans une fenêtre qu'il construit lui-même en n'y contraignant rien
(`QLayout::SetNoConstraint`, comme `TestDragAside`). Un test qui ne peut pas éviter de montrer du texte
(`TestEditionScene` : les noms des composants, ses menus) charge les polices une fois dans `initTestCase()`, avant
`QTest::failOnWarning()` (`QFontDatabase::families()`) : l'avertissement y est écrit sans faire échouer, et ne revient
plus. Un menu ouvert (`QMenu::exec()`) avertit enfin qu'elle ne sait ni le mettre au premier plan (`This plugin does not
support raise()`) ni lui donner le clavier (`This plugin does not support grabbing the keyboard`), deux messages
attendus par `QTest::ignoreMessage()` à chaque menu. Le popup d'un `QCompleter` donne les deux mêmes chaque fois qu'il
s'ouvre, caché jusque-là (`TestComponentFinder`).

Les classes de NebulaStudio sont dans une bibliothèque statique, `NebulaStudioClasses`, compilée une fois (issue
#146) : leur test la lie (`LINK_LIBRARIES`), et l'éditeur de liens n'en garde que ce qu'il emploie. Il lie aussi
`NebulaStudioResources` (`nebulastudio.qrc`) et `Qt6::Svg` quand il lui faut les icônes ou la police.

### Les composants de test

`tests/Components/` contient des composants que les tests pilotent directement, sans passer par un fichier de plugin :
`registerTestComponents()` les enregistre dans `ComponentFactory::instance()` sous l'id de plugin `Test` (ids
`Test.Probe`, `Test.Source`…). Ils passent par `NEBULA_REGISTER_COMPONENT`, dans `TestComponents`, un
`Nebula::Plugin` sans fichier ni objet Qt, comme ceux d'un plugin dans sa classe générée, et le test les récupère par
`qobject_cast`.

| Composant | Rôle |
| --- | --- |
| `Probe` | Rend publics `provideInterface()`, `consumeInterface()`, `consumeInterfaceList()` (`consumeObjects()`, `consumedList()`), `removeProvidedInterface()` et `removeConsumedInterface()` (`removeProvided()`, `removeConsumed()`) et `addPropertiesForQObject()`, journalise ce que Core appelle (`events()`), refuse de démarrer si `refusesToStart` ; une propriété par type qu'un projet enregistre, plus `point` (que JSON ne tient pas) et `starts` (en lecture seule) |
| `Source` | Fournit `object` (`QObject`) pendant l'exécution, déclaré à la construction |
| `Sink` | Consomme `object` (obligatoire), `timer` (`QTimer`, facultatif) et la liste `objects` (`objects()`), déclarés à la construction |
| `Panel` | Ajoute les propriétés de trois `Options` : une sans nom, deux dans le groupe `page` |
| `Outlets` | Fournit autant d'`Options` (`objects()`) que son `count`, `object1`, `object2`…, chacune avec ses propriétés dans le groupe de son nom : régler `count` en ajoute ou retire les dernières, avec leurs liens ; `active`, bornée par `count` et déclarée après elle, mais avant elle dans l'ordre alphabétique d'un JSON |

Un composant ajouté ici doit être enregistré dans `TestComponents.cpp`, à côté des autres : c'est le seul fichier de
la bibliothèque statique dont l'éditeur de liens est sûr de garder l'initialisation statique.

### Les plugins de test

`tests/Plugins/` contient des plugins que les tests chargent depuis leur fichier, comme le fait une application :
`PluginManager`, les plugins d'un projet ou d'une galaxy, leur déchargement et `PluginModel` se testent sur eux, pas sur
les plugins d'exemple, qui changent avec ce qu'ils montrent. `nebula_add_test_plugin()` les construit par
`nebula_add_plugin()`, comme un projet tiers construit les siens, dans un dossier à côté des tests mais pas dans leur
`plugins/` : chaque `Universe` scanne celui-là à sa construction, un test scanne lui-même ceux-ci. Il les retire du
paquet, où CMakeUtils met toute cible qu'il crée.

```cmake
nebula_add_test_plugin(
    NAME SecondPlugin
    DIRECTORY "${NEBULA_OTHER_TEST_PLUGINS_DIR}"
    DESCRIPTION "Second plugin of the tests, in another directory"
    VERSION 1.1.0
)
```

| Plugin | Dossier | Version | Composants |
| --- | --- | --- | --- |
| `FirstPlugin` | `NEBULA_TEST_PLUGINS_DIR` (`test-plugins/`) | 1.0.0 | `Alpha` |
| `SecondPlugin` | `NEBULA_OTHER_TEST_PLUGINS_DIR` (`other-test-plugins/`) | 1.1.0 | `Beta` |
| `ThirdPlugin` | `NEBULA_TEST_PLUGINS_DIR` | 2.0.0 | `Gamma`, `Delta` |

Leurs ids, `FabienDG.Nebula.FirstPlugin`…, se suivent dans l'ordre de leurs noms, le second seul dans l'autre dossier :
une liste triée par id range ce qu'elle y trouve entre les deux autres. Leurs composants ne font rien et se passent
d'un `QApplication`. Un plugin ajouté a son dossier dans `tests/Plugins/`, sa classe et ses composants dans `src/`
comme ceux d'un plugin d'exemple, et son `add_subdirectory()` dans `tests/Plugins/CMakeLists.txt` ; chaque test est
construit après lui.

## Écrire un test

Un fichier `Test<Classe>.cpp` par classe testée, dans le dossier de son module, ajouté par une ligne
`nebula_add_test()` dans le `CMakeLists.txt` de ce dossier. Il suit [CONVENTIONS.md](../CONVENTIONS.md), et en plus :

- La classe de test s'appelle comme le fichier, n'a pas d'en-tête, et se termine par `QTEST_MAIN(…)`
  (`QTEST_GUILESS_MAIN` pour Core, `QTEST_APPLESS_MAIN` sans application du tout) puis `#include "<Fichier>.moc"`.
- Un commentaire au-dessus de la classe dit ce qu'elle teste ; les noms des fonctions disent le comportement attendu :
  `startRefused()`, `destroyedProviderUnbinds()`.
- `init()` appelle `QTest::failOnWarning()` : un avertissement que le test n'attend pas le fait échouer. Celui qu'il
  attend est annoncé avant par `QTest::ignoreMessage()`, qui échoue à son tour s'il ne vient pas.
- Ce qui n'existe que pour le test (fichiers, dossiers) va dans un `QTemporaryDir`. Un test qui écrit dans les dossiers
  standard appelle d'abord `QStandardPaths::setTestModeEnabled(true)`.

### Piloté par les données

Dès qu'un même comportement se vérifie sur plusieurs entrées, la fonction de test a sa table, `<fonction>_data()` :
une colonne par entrée et par résultat attendu, une ligne nommée par cas.

```cpp
void TestUniverse::rename_data()
{
    QTest::addColumn<QString>("name");
    QTest::addColumn<bool>("renamed");

    QTest::newRow("new name") << "Renamed" << true;
    QTest::newRow("its own name") << "Probe1" << true;
    QTest::newRow("name of another") << "Probe2" << false;
    QTest::newRow("empty") << "" << false;
}

void TestUniverse::rename()
{
    QFETCH(QString, name);
    QFETCH(bool, renamed);

    Universe universe;
    Probe* first = ::instantiate<Probe>(universe);
    ::instantiate<Probe>(universe);

    QCOMPARE(universe.rename(*first, name), renamed);
}
```

- Le nom d'une ligne dit le cas, pas la valeur : `"name of another"`, pas `"Probe2"`. Il apparaît dans le journal
  d'un échec : `FAIL! : TestUniverse::rename(name of another)`.
- Une ligne par cas limite, y compris ceux qui échouent : nom vide, id inconnu, type différent.
- Quand une colonne devrait contenir un objet que la ligne ne peut pas créer (un composant, une entrée), elle contient
  une clé, que la fonction de test traduit (`QHash<QString, …>`).
- Un type sans métatype de Qt ne peut pas être une colonne ; une énumération de Nebula le peut (`ComponentState`,
  `GlossaryTerm`).

### Vérifier

- `QCOMPARE` plutôt que `QVERIFY(a == b)` : son échec montre les deux valeurs. `QVERIFY2(condition, message)` quand
  il n'y a pas de valeur à comparer mais quelque chose à dire, comme `errorString()`.
- `QSignalSpy` compte les signaux ; `QTRY_COMPARE` attend ce qui arrive par la boucle d'événements (l'écriture
  regroupée d'un fichier de réglages).
- `QAbstractItemModelTester` surveille un modèle de NebulaStudio pendant tout le test.
- Une vue se pilote en envoyant des `QMouseEvent` à son `viewport()` (`TestEditionView`). Un déplacement sans bouton
  n'y arrive que si la vue suit la souris, ce que fait une `QGraphicsView` dès qu'un item de sa scène accepte le
  survol ou a un curseur, comme ceux de NebulaStudio. Un clic qu'aucun item ne prend s'envoie de même, plutôt que par
  `QTest::mouseClick()`, qui avertit que la vue n'a pas accepté le relâchement. La position d'un tel événement arrive
  à la scène arrondie au pixel : un test qui la compare à celle qu'il voulait la fait d'abord passer par
  `mapFromScene()` puis `mapToScene()` (`onPixel()` de `TestEditionScene`).
- Un menu contextuel bloque dans `exec()` : le test programme d'abord, par `QTimer::singleShot(0, …)`, ce qui le lit
  (`QApplication::activePopupWidget()`) puis le ferme, par Entrée sur l'action choisie (`setActiveAction()`) ou par
  Échap, puis envoie le `QContextMenuEvent` au `viewport()` (`TestEditionScene::contextMenu()`). Une entrée d'un
  sous-menu se choisit de même : `setActiveAction()` sur l'action du sous-menu l'ouvre, puis Entrée sur l'entrée
  (`TestEditionScene::bindMenu()`) ; la plateforme offscreen avertit alors une fois de plus pour `raise()` et pour le
  clavier.
- Un glisser qui passe sur le point d'une interface, ou s'y relâche, en montre l'infobulle, que la plateforme offscreen
  ne sait pas mettre au premier plan : `raise()` avertit une fois, ce que le test attend (`expectToolTip()` de
  `TestEditionScene`). Pendant l'exécution aussi, où l'infobulle vient du survol que la scène envoie après le
  relâchement.
- Un test qui passe du premier coup se vérifie en cassant exprès le code qu'il couvre : il doit échouer.
