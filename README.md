# POV-JAVA (CI/CD Spring Boot + Docker + Jenkins)

1. Configuration du webhook sur GitHub pour envoyer les notifications de `push` vers Jenkins via l'URL ngrok.

![Configuration Webhook GitHub](<./pic/Capture d’écran 2026-12-19 091214.jpg>)

2. Tunnel **ngrok** actif exposant Jenkins (`localhost:8080`) et recevant la requête `POST /github-webhook/` avec le statut `200 OK`.

![Tunnel ngrok](<./pic/Capture d’écran 2026-12-19 091242.jpg>)

3. Modification du code et envoi vers la branche `main` sur GitHub avec `git push`.

![Git push depuis le terminal](<./pic/Capture d’écran 2026-12-19 091305.jpg>)

4. Déclenchement automatique du pipeline dans Jenkins (`my project`) avec un build réussi.

![Build Jenkins réussi](<./pic/Capture d’écran 2026-12-19 091501.jpg>)
