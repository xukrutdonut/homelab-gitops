# homelab-gitops

Stacks gestionados por **Portainer CE (GitOps)** en el endpoint Khazad-dum (`192.168.0.100`, endpoint id 4).

- `stacks/neuralsplice.yml` — project `neuralsplice`: rx480-auth-proxy, neuralsplice (:18093), neuralsplice-auto (:18096), neuralsplice-front, neuralsplice-splice (:18095).
- `stacks/ninfer-volta.yml` — project `ninfer-volta`: motor V100 `:8090` (`ninfer-volta:local`).

Cada stack se creó en Portainer con build method **Repository** (URL de este repo, `refs/heads/main`, ruta del compose) y **AutoUpdate**: polling 5m + webhook `POST http://192.168.0.101:9000/api/stacks/webhooks/<uuid>`.

Al hacer push a `main` que cambie el compose de un stack, Portainer lo redeploya solo (polling). El pipeline que reconstruye imágenes y dispara el redeploy vive en `xukrutdonut/homelab-produccion` (`.github/workflows/update-ia-gpu.yml`, runner self-hosted .102 → SSH a Khazad-dum).

Rutas absolutas: los compose apuntan a `/home/arkantu/produccion/ia/ia-services-stack/...` (state, templates, contextos de build); el repo `ia-services-gpu-stack` tiene symlinks que Portainer rechaza al clonar, por eso los stacks GitOps viven aquí.
