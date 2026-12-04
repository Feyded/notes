ssh -i ~/.ssh/fastapi-server-key.pem ubuntu@YOUR_PUBLIC_IP

1.  sudo apt update (refreh package index)
2.  sudo apt upgrade -y (This installs available package updates.)
3.  sudo apt install unattended-upgrades -y (Installs the package responsible for automatically installing security updates.)
4.  sudo dpkg-reconfigure -plow unattended-upgrades (Opens the configuration prompt. Select Yes to enable automatic security updates.)
5.  sudo systemctl status unattended-upgrades (Checks whether the unattended upgrades service is active. Press q to exit the status screen.)
6.  setup-nginx copy the content and chmod +x ~/setup-nginx.sh
7.  execute the script sudo bash setup-nginx.sh
8.  repeat same process with setup-docker.sh
9.  sudo mkdir -p /opt/template-fastapi
10. give ownership to your ubuntu user. sudo chown -R ubuntu:ubuntu /opt/template-fastapi
11. cd /opt/template-fastapi and git clone https://github.com/Feyded/template-fastapi.git .
12. nano .env
13. chmod 600 .env to restrict access
14. add ubuntu to the docker group. sudo usermod -aG docker ubuntu
15. apply membership. newgrp docker
16. run docker. docker compose up -d
17. test it docker compose logs --tail=50 api. Uvicorn running on http://0.0.0.0:8000. curl http://localhost:8000/docs
18. sudo nano /etc/nginx/sites-available/fastapi
19. add this configuration
    server {
    listen 80;
    server*name *;

        location / {
            proxy_pass http://127.0.0.1:8000;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

    }

20. create symbolic link. sudo ln -s /etc/nginx/sites-available/fastapi /etc/nginx/sites-enabled/
21. disabled nginx site. sudo rm /etc/nginx/sites-enabled/default
22. test configuration. sudo nginx -t
23. reload if successfull. sudo systemctl reload nginx
24. migrate the table. docker compose exec api uv run alembic upgrade head
25. apply seeder. docker compose exec uv run python -m app.seeders
26. Pull changes. git pull and docker compose up -d --build api
