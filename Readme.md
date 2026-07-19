# VIDEO — Simulateur de Flux RTSP

Simule une caméra IP en diffusant une vidéo en boucle via RTSP.  
Utile pour tester le pipeline DeepStream sans caméra physique.

---

## Lancer

```bash
cd NEW_API/VIDEO
docker compose up --build -d
```

---

## Flux disponible

Une fois démarré, le flux RTSP est accessible sur :

```
rtsp://<IP_machine>:<port>/stream
```

À utiliser directement comme source dans la commande DeepStream :

```bash
./configs/deepstream_app \
    --name=test \
    --port=<grpc_port> \
    --rtsp-path=test \
    rtsp://<IP_machine>:<port>/stream \
    2>&1 | tee /workspace/logs/test.log
```

---

## Vidéos de test

Placer les vidéos dans `VIDEO/video/` et référencer le fichier dans `docker-compose.yml`.

Recommandations :
- Vidéo avec visages visibles pour tester la reconnaissance faciale
- Vidéo avec personnes en mouvement pour tester la détection