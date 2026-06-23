# Open WebUI

Personal set-up of Open WebUI + Ollama + SearXNG for local llm and web searches

1. Download Ollama `curl -fsSL https://ollama.com/install.sh | sh` and dowload model
2. Pull the Open WebUI docker image `docker pull ghcr.io/open-webui/open-webui:main`
3. Pull the SearXNG docker image `docker pull docker.io/searxng/searxng:latest`
4. Run containers from images `docker run -d -p 3001:8080 -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main` and `docker run -d -p 8081:8080 -v <volume-directory> --name searxng searxng/searxng:latest`
5. In directory where SearXNG volume saved, you need to add line in `settings.yaml` file
   ```
   # Read the documentation before extending the defaults:
   # https://docs.searxng.org/admin/settings/
   
   use_default_settings: true

   server:
     secret_key: "zKgGL4s3mWS3IKaZwtOrhBRSadmSpsPY"
     image_proxy: true

   # add search and json format
   search:
     formats:
       - html
       - json 
   ```
6. Create docker network `docker network create <network-name>`
7. Connect containers to network `docker network connect <network-name> open-webui` and `docker network connect <network-name> searxng`
8. Open WebUI in `localhost:3001` and in `User Icom > Admin Panel > Settings > Web Search` enable Web Search. Choose SearXNG as search engine and on `Searxng Query URL` place this query `http://searxng:8080/search?q=<query>&format=json` and save
9. To enable memory `User Icom > Settings > Personalization` and enable memory

Additional: In current version there might be some problem with Web Search. To bypass that enable `Bypass Embedding and Retrieval` and `Bypass Web Loader` options

To update:
1. `docker rm -f open-webui`
2. `docker pull ghcr.io/open-webui/open-webui:main`
3. `docker run -d -p 3001:8080 -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`
4. `curl -fsSL https://ollama.com/install.sh | sh`
5. `docker network connect <network-name> open-webui`

Docs
1. `https://docs.openwebui.com/`
2. `https://docs.searxng.org/`

