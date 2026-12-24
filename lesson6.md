Practice Task 1 Health-Gated Stack With Alias

Starter Code 1 to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l6-pt1/web" -Force | Out-Null
"OK" | Out-File -FilePath "./l6-pt1/web/index.html" -Encoding utf8
chmod 755 ./l6-pt1/web
chmod 644 ./l6-pt1/web/index.html

@'
services:
  hub:
    image: nginx:alpine
    volumes:
      - ./web:/usr/share/nginx/html:ro
  client:
    image: alpine:3.20
    depends_on:
      - hub
    command: ["sh", "-c", "wget -qO- http://hub"]
'@ | Out-File -FilePath "./l6-pt1/compose.yaml" -Encoding utf8

docker compose -f ./l6-pt1/compose.yaml up --abort-on-container-exit
docker compose -f ./l6-pt1/compose.yaml down


Your Modification Task 1 


1.	Add a healthcheck: on hub probing [http://127.0.0.1/](http://127.0.0.1/) every 2s (retries: 2).
2.	Attach hub and client to a custom bridge network yard_bus and give hub the alias hub-alias.
3.	Change depends_on.hub to condition: service_healthy and update client's wget target to http://hub-alias.
4.	Validate with config --quiet, run up --abort-on-container-exit, and tear down with down.


********************************


Practice Task 2 Profiled Diagnostics + env_file Escaping

Starter Code 2 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l6-pt2" -Force | Out-Null
@'
services:
  runner:
    image: alpine:3.20
    command: ["sh", "-c", "echo running"]
'@ | Out-File -FilePath "./l6-pt2/compose.yaml" -Encoding utf8

docker compose -f ./l6-pt2/compose.yaml up --abort-on-container-exit
docker compose -f ./l6-pt2/compose.yaml down

Your Modification Task 2 


1.	Create ./l6-pt2/job.env with JOB_NAME=sync-v6 and attach it via env_file.
2.	Print job=$$JOB_NAME inside runner's command without Compose interpolation warnings.
3.	Add a diag service with profiles: ["diag"] that prints "diag-check".
4.	Run once with --profile diag, then tear down with --profile diag down.


