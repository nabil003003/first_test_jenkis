# POV-JAVA (CI/CD Spring Boot + Docker + Jenkins)

- **Application Spring Boot** : API REST Java 17 exposant des routes simples (`/`, `/user`, `/presentation`) sur le port `8282`.
- **Docker** : Le `Dockerfile` empaquette l'application compilée (`target/*.jar`) dans une image Java prête à être exécutée.
- **GitHub & Webhook** : Chaque `git push` sur la branche `main` envoie automatiquement une notification vers Jenkins via le webhook.
- **ngrok** : Expose le serveur Jenkins local (`localhost:8080`) sur une URL publique HTTPS pour recevoir les webhooks GitHub.
- **Pipeline Jenkins** : Exécute automatiquement les étapes `Git Clone`, `Build` (`mvn clean install`), `Create Docker Image` et `Run` (conteneur `test-pos` accessible sur `http://localhost:8585`).
