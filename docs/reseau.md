## Le trajet d'une requête

Quand je tape `https://github.com` dans mon navigateur :

1. …
2. …
3. …
4. …
5. …
6. …

## Les codes de réponse HTTP

| Code | Nom                   | Ce qu'il veut dire | Exemple que j'ai vu |
| ---- | --------------------- | ------------------ | ------------------- |
| 200  | OK                    | …                  | …                   |
| 301  | Moved Permanently     | …                  | …                   |
| 404  | Not Found             | …                  | …                   |
| 500  | Internal Server Error | …                  | (pas vu)            |

## Les ports

| Port | Service                  | Exemple d'URL         |
| ---- | ------------------------ | --------------------- |
| 80   | HTTP                     | http://localhost      |
| 443  | HTTPS                    | https://localhost     |
| 8000 | Serveur de développement | http://localhost:8000 |

## Diagnostiquer une erreur

Les 4 questions, dans l'ordre :

1. Le nom est-il trouvé ? → `nslookup <nom>`
2. La machine répond-elle ? → `ping -c 4 <nom>`
3. Un serveur écoute-t-il le port ? → `curl -I <url>` et `ss -tln`
4. Que répond le serveur ? → Vérifier le code de réponse et le journal du serveur.

### Exemple : une panne que j'ai réparée

- **Symptôme :** Le navigateur affiche `ERR_CONNECTION_REFUSED`.
- **Étape :** Étape 3, la connexion.
- **Cause :** Le serveur n'était pas lancé.
- **Correction :** J'ai lancé `python3 -m http.server 8000`.
- **Vérification :** `curl -I http://localhost:8000` répond `200 OK`.
