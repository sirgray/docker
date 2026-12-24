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

*****************************************************************


Practice Task 3: Rolling Mount Update & --force-recreate

Starter Code 3 to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l6-pt3/site" -Force | Out-Null
"v1" | Out-File -FilePath "./l6-pt3/site/index.html" -Encoding utf8
chmod 755 ./l6-pt3/site
chmod 644 ./l6-pt3/site/index.html

@'
services:
  web:
    image: nginx:alpine
    ports:
      - "8099:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
'@ | Out-File -FilePath "./l6-pt3/compose.yaml" -Encoding utf8

docker compose -f ./l6-pt3/compose.yaml up -d
docker compose -f ./l6-pt3/compose.yaml down

Your Modification Task 3 

1.	Verify http://localhost:8099 returns v1, then overwrite ./l6-pt3/site/index.html with v2.
2.	Run up -d --force-recreate --remove-orphans and confirm http://localhost:8099 returns v2.
3.	Inspect timestamped logs for web with logs --timestamps web.
4.	Tear down with down --remove-orphans.

*****************************************


Practice Task 4: Override + Health-Gated Audit Stack

Starter Code 4 to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l6-pt4/html" -Force | Out-Null
"AUDIT-OK" | Out-File -FilePath "./l6-pt4/html/index.html" -Encoding utf8
chmod 755 ./l6-pt4/html
chmod 644 ./l6-pt4/html/index.html

@'
services:
  api:
    image: nginx:alpine
    volumes:
      - ./html:/usr/share/nginx/html:ro
  check:
    image: alpine:3.20
    depends_on:
      - api
    command: ["sh", "-c", "wget -qO- http://api"]
'@ | Out-File -FilePath "./l6-pt4/base.yaml" -Encoding utf8

docker compose -f ./l6-pt4/base.yaml up --abort-on-container-exit
docker compose -f ./l6-pt4/base.yaml down

Your Modification Task 4 (Using Only Lesson 6 Hours 1–8 Concepts)

1.	Add a healthcheck: on api in base.yaml and switch check.depends_on.api to condition: service_healthy.
2.	Add ./l6-pt4/audit.env (MODE=strict) and a check.override.yaml attaching audit.env and printing mode=$$MODE.
3.	Run config --quiet, then up --abort-on-container-exit with both -f files.
4.	Inspect ps -a and finish with down --remove-orphans.

********************************************************************************

Practice Task 5: Full-Yard Compose Stack With Health Gating, Segmented Networks, Profiles, Overrides, $$ Hygiene, and Rolling Recreate


Starter Code 5 to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l6-pt5/html" -Force | Out-Null
"YARD-V1" | Out-File -FilePath "./l6-pt5/html/index.html" -Encoding utf8
chmod 755 ./l6-pt5/html
chmod 644 ./l6-pt5/html/index.html

@'
services:
  depot:
    image: nginx:alpine
    volumes:
      - ./html:/usr/share/nginx/html:ro
  worker:
    image: alpine:3.20
    depends_on:
      - depot
    command: ["sh", "-c", "wget -qO- http://depot"]
'@ | Out-File -FilePath "./l6-pt5/base.yaml" -Encoding utf8

docker compose -f ./l6-pt5/base.yaml up --abort-on-container-exit
docker compose -f ./l6-pt5/base.yaml down


Your Modification Task 5 


1.	Networks & Isolation: Define two bridge networks in base.yaml: ingress_yard (for a published edge service on 8101:80) and spur_yard with internal: true (for depot with alias depot-core and worker).
2.	Health-Gated Dependencies: Add a healthcheck: on depot (wget -q --spider [http://127.0.0.1/](http://127.0.0.1/) || exit 1) and gate worker with depends_on.depot.condition: service_healthy.
3.	Environment Hygiene & $$ Escaping: Create ./l6-pt5/yard.env (YARD_ZONE=north-gate) and attach it to worker via env_file, plus environment: - LINE_ID=L6 and command: ["sh", "-c", "echo zone=$$YARD_ZONE line=$$LINE_ID && wget -qO- http://depot-core"].
4.	Profiles: Add a probe service under profiles: ["ops"] that prints "ops-probe-ok".
5.	Multi-File Override & Validation: Create ./l6-pt5/override.yaml that overrides worker's command to include override- before zone=$$YARD_ZONE, then run config --quiet and inspect lines matching YARD_ZONE|LINE_ID|depot-core.
6.	Rolling Mount Update, Logs, & Cleanup: Start edge and depot with up -d --remove-orphans, verify http://localhost:8101 returns YARD-V1, update ./l6-pt5/html/index.html to YARD-V2, recreate with up -d --force-recreate --remove-orphans, run worker via run --rm, run the ops profile once, check logs --timestamps depot and ps -a, and tear down with --profile ops down --remove-orphans.






