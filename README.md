# Image Hytale Java 27 pour Pelican

Copie de l'image officielle `ghcr.io/pelican-eggs/games:hytale` (pelican-eggs/yolks, games/hytale, licence MIT),
avec une seule différence : la base passe de `eclipse-temurin:25-jdk-noble` à `eclipse-temurin:27-jdk-resolute`,
parce que HytaleServer 0.9.0-pre.1 est compilé pour Java 27. Le lanceur `entrypoint.py` est inchangé.

Construction : GitHub Actions pousse `ghcr.io/zanaret/hytale-java27:latest`.

Dans Pelican (admin) :
1. Admin → Servers → Zolaria Dev → Startup → Docker Image : `ghcr.io/zanaret/hytale-java27:latest`
   (ou ajouter cette image dans la liste des images de l'egg Hytale).
2. Admin → Eggs → Hytale → variable TRANSPORT : règle `required|string|in:QUIC,QUICHE`.
3. Zolaria Dev → Startup → TRANSPORT = QUICHE, puis Start.

Le paquet ghcr doit être public, ou bien Wings doit avoir des identifiants pour ghcr.io.
Quand l'image officielle passera en Java 27, revenir à `ghcr.io/pelican-eggs/games:hytale`.
