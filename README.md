# justicia-frontend-deploy

Repo konfigurasi deployment KHUSUS `justicia-frontend` — bagian dari **Project
Justicia**, rangkaian belajar Kubernetes end-to-end.

Sama persis strukturnya dengan
[justicia-backend-deploy](https://github.com/zerophiel/justicia-backend-deploy) —
lihat README repo itu untuk penjelasan lengkap kenapa chart (di
[justicia-helm-charts](https://github.com/zerophiel/justicia-helm-charts)) dan values
(file ini) dipisah ke repo berbeda, dan bagaimana
[justicia-argocd-apps](https://github.com/zerophiel/justicia-argocd-apps) merangkai
keduanya lewat ArgoCD multi-source Application.

## Uji coba lokal (render manifest tanpa apply ke cluster)

Butuh clone repo `justicia-helm-charts` di sebelah repo ini:

```bash
helm template justicia-frontend ../justicia-helm-charts/charts/web-app -f values.yaml
```
