# TP 30 : Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

Projet Spring Boot du TP, repris depuis [lachgar/jenkins](https://github.com/lachgar/jenkins), avec un pipeline Jenkins pour Windows.

## État de réalisation

Le code original est conservé dans `POV-JAVA/`. Le `Jenkinsfile` reprend les quatre étapes du sujet : **Git Clone → Build → Create Docker Image → Run**. Seuls le dépôt personnel, le dossier de travail Maven/Docker et le déclencheur GitHub déclaratif sont adaptés.

| Élément | État vérifié |
| --- | --- |
| Projet original | Récupéré depuis le dépôt fourni dans le TP |
| Java / Maven | Java 17 et Maven installés |
| `mvn clean install` | Lancé ; téléchargement des dépendances en cours au moment du relevé |
| Docker | Client installé ; moteur indisponible, même après tentative de démarrage et de redémarrage |
| Jenkins | Configuration et exécution du job non réalisées : serveur local indisponible |
| ngrok / webhook | Non configurés ; aucun déclenchement automatique vérifié |

**Le pipeline complet n'a pas encore été exécuté avec succès.** Aucun résultat Jenkins, Docker ou webhook réussi n'est revendiqué.

## Exécution réelle et preuves

Les journaux réels sont dans [`docs/logs/`](docs/logs/). Le journal Maven contient le téléchargement des dépendances du projet ; il ne constitue pas une preuve de `BUILD SUCCESS`. Le journal Docker relève l'absence du canal `dockerDesktopLinuxEngine`.

Les captures d'écran d'une exécution complète restent à ajouter après résolution de l'environnement. Aucune capture du code, capture du cours ou image de résultat simulé ne remplace une preuve d'exécution.

## Reproduire les étapes du TP

1. Installer et ouvrir Jenkins sur `http://localhost:8080`, puis terminer sa configuration initiale et installer les plugins recommandés.
2. Dans **Manage Jenkins → Tools**, ajouter une installation Maven nommée **maven**. Ce nom correspond à `tools { maven 'maven' }` dans le pipeline.
3. Depuis `POV-JAVA`, exécuter `mvn clean install` et vérifier la compilation et les tests.
4. Créer un job **Pipeline**, indiquer le dépôt personnel et activer **GitHub hook trigger for GITScm polling**. Utiliser le contenu du `Jenkinsfile`, ou **Pipeline script from SCM** avec la branche `main` et le chemin `Jenkinsfile`.
5. Démarrer le moteur Docker avant **Build Now**. Le pipeline construit l'image `lachgar/pos` puis lance `test-pos` avec le mapping `8585:8282`.
6. Consulter **Console Output** et **Stage View**. Après réussite, tester `http://localhost:8585/`, `/user` et `/presentation`.
7. Si `test-pos` existe déjà, contrôler qu'il appartient bien à ce TP avant de le supprimer pour une nouvelle exécution ; le script du sujet échoue sinon sur le nom déjà utilisé.

## Déclenchement automatique

Configurer ngrok localement avec son authtoken, qui doit rester hors du dépôt. Une fois Jenkins accessible, lancer `ngrok http 8080`. Dans **GitHub → Settings → Webhooks**, ajouter l'URL HTTPS obtenue suivie de `/github-webhook/`, choisir `application/json` et uniquement l'événement `push`.

Installer le plugin GitHub Integration demandé dans le sujet et renseigner l'URL publiée de Jenkins si le plugin propose ce champ. Le tunnel rend le service Jenkins accessible depuis Internet : conserver son authentification et fermer le tunnel après la séance.

Pour le test final du sujet, remplacer le texte de la méthode `hello()` par `Hello from New Test :)`, puis faire un commit et un push. Contrôler **Recent Deliveries** côté GitHub et le nouveau build côté Jenkins. Cette modification finale et cette vérification ne sont pas encore effectuées.

## Captures à relever lorsque l'environnement fonctionne

- Terminal : fin de `mvn clean install` avec les résultats des tests et `BUILD SUCCESS`.
- Jenkins : les quatre étapes du build terminées avec succès et la console du build.
- Terminal : image Docker construite et `docker ps` montrant `test-pos` sur le port 8585.
- Navigateur : réponse réelle de l'application.
- ngrok : tunnel actif, sans authtoken dans la capture.
- GitHub / Jenkins : livraison du webhook et build automatique correspondant au push.

Chaque capture doit être accompagnée d'une légende décrivant ce qui a effectivement été exécuté et observé.

Le QCM est réservé à l'étudiant : aucune réponse n'a été fournie ou soumise.
