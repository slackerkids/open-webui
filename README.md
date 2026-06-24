# Open WebUI

Personal set-up of Open WebUI + Ollama + SearXNG for local llm and web searches

1. Download Ollama `curl -fsSL https://ollama.com/install.sh | sh` and dowload model
2. Pull the Open WebUI docker image `docker pull ghcr.io/open-webui/open-webui:main`
3. Pull the SearXNG docker image `docker pull docker.io/searxng/searxng:latest`
4. Run containers from images `docker run -d -p 3001:8080 -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main` and `docker run -d -p 8081:8080 -v <volume-directory> --name searxng searxng/searxng:latest`. For example (`docker run -d -p 8081:8080 -v /home/b_sagidanov/Dev/searxng:/etc/searxng --name searxng searxng/searxng:latest`)
6. In directory where SearXNG volume saved, you need to add line in `settings.yaml` file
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
7. Create docker network `docker network create <network-name>`
8. Connect containers to network `docker network connect <network-name> open-webui` and `docker network connect <network-name> searxng`
9. Open WebUI in `localhost:3001` and in `User Icom > Admin Panel > Settings > Web Search` enable Web Search. Choose SearXNG as search engine and on `Searxng Query URL` place this query `http://searxng:8080/search?q=<query>&format=json` and save
10. To enable memory `User Icom > Settings > Personalization` and enable memory

Additional: 
1. In current version there might be some problem with Web Search. To bypass that enable `Bypass Embedding and Retrieval` and `Bypass Web Loader` options
2. On linux (**Without Docker Desktop**) there might be OpenWebUI (Running in the Docker) problem with accessing to host Ollama. To fix that:
   we need to add into `sudo nano /etc/systemd/system/ollama.service`
   ```
   [Service]
   ExecStart=/usr/local/bin/ollama serve
   User=ollama
   Group=ollama
   Restart=always
   RestartSec=3
   Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"
   Environment="OLLAMA_HOST=0.0.0.0"
   ```
   We need to add `Environment="OLLAMA_HOST=0.0.0.0"` line. And restart `sudo systemctl daemon-reload`, `sudo systemctl restart ollama`. Make sure it's 0.0.0.0:11434. In OpenWebUI connection we should make a url: **`http://172.17.0.1:11434`**



To update:
1. `docker rm -f open-webui`
2. `docker pull ghcr.io/open-webui/open-webui:main`
3. `docker run -d -p 3001:8080 -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`
4. `curl -fsSL https://ollama.com/install.sh | sh`
5. `docker network connect <network-name> open-webui`

Docs
1. `https://docs.openwebui.com/`
2. `https://docs.searxng.org/`

