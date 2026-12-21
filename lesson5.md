
Practice Task 1: Restart Policy + ENTRYPOINT Override

Starter Code 1 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt1" -Force | Out-Null
@'
FROM alpine:3.20
ENTRYPOINT ["echo", "Job:"]
CMD ["default"]
'@ | Out-File -FilePath "./l5-pt1/Dockerfile" -Encoding utf8

docker build -t l5-pt1:1.0 ./l5-pt1
docker run --rm l5-pt1:1.0
docker rmi l5-pt1:1.0

Your Modification Task 1 (Using Only Lesson 5 Hours 1–4 Concepts)

1.	Pass "custom-run" as a runtime argument to override CMD.
2.	Run a container named l5-pt1-retry with --restart on-failure:1 that prints "fail-once" and exits 1.
3.	Sleep 3 seconds and print RestartCount and ExitCode via docker inspect.
4.	Remove l5-pt1-retry with docker rm -f.

******************

Practice Task 1B: unless-stopped Policy, Read-Only Mounts, and --entrypoint Check

Starter Code 1B to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l5-pt1b/site" -Force | Out-Null
"Signal Green" | Out-File -FilePath "./l5-pt1b/site/index.html" -Encoding utf8
chmod 755 ./l5-pt1b/site
chmod 644 ./l5-pt1b/site/index.html
$siteDir = (Resolve-Path "./l5-pt1b/site").Path

docker run -d --name l5-pt1b-web --restart unless-stopped -v "${siteDir}:/usr/share/nginx/html:ro" nginx:alpine
docker inspect l5-pt1b-web --format "Policy={{.HostConfig.RestartPolicy.Name}} | Status={{.State.Status}}"
docker stop l5-pt1b-web | Out-Null
docker rm l5-pt1b-web | Out-Null

Your Modification Task 1B (Using Only Lesson 5 Hours 1–4 Concepts)
1.	Verify the read-only mount by attempting to touch a file inside /usr/share/nginx/html via docker exec (expect a non-zero exit code) and print $LASTEXITCODE.
2.	Build a tiny image l5-pt1b-ep:1.0 with ENTRYPOINT ["echo", "Route:"] and CMD ["local"].
3.	Run l5-pt1b-ep:1.0 once with --entrypoint sh to print "Bypassed".
4.	Clean up l5-pt1b-web (if present) and remove l5-pt1b-ep:1.0.

**********************

Practice Task 2: Multi-Stage Image Wired Into a Compose 

Starter Code 2 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt2" -Force | Out-Null
@'
FROM alpine:3.20 AS prep
RUN printf "Starter Compose Page\n" > /tmp/index.html

FROM nginx:alpine
COPY --from=prep /tmp/index.html /usr/share/nginx/html/index.html
'@ | Out-File -FilePath "./l5-pt2/Dockerfile" -Encoding utf8

docker build -t l5-pt2-web:1.0 ./l5-pt2
docker run --rm l5-pt2-web:1.0 cat /usr/share/nginx/html/index.html
docker rmi l5-pt2-web:1.0

Your Modification Task 2 (Using Only Lesson 5 Hours 1–4 Concepts)

1.	Write ./l5-pt2/compose.yaml defining a web service using image: l5-pt2-web:1.0, port 8096:80, and restart: unless-stopped.
2.	Start the stack with docker compose -f ./l5-pt2/compose.yaml up -d.
3.	Fetch http://localhost:8096 with Invoke-WebRequest.
4.	Tear down with docker compose -f ./l5-pt2/compose.yaml down and remove l5-pt2-web:1.0.


**************************


Practice Task 2B: Two-Service Compose Stack With --abort-on-container-exit

Starter Code 2B to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt2b/html" -Force | Out-Null
"Depot API Ready" | Out-File -FilePath "./l5-pt2b/html/index.html" -Encoding utf8
chmod 755 ./l5-pt2b/html
chmod 644 ./l5-pt2b/html/index.html

@'
services:
  api:
    image: nginx:alpine
    volumes:
      - ./html:/usr/share/nginx/html:ro
  probe:
    image: alpine:3.20
    depends_on:
      - api
    command: ["sh", "-c", "sleep 2 && wget -qO- http://api"]
'@ | Out-File -FilePath "./l5-pt2b/compose.yaml" -Encoding utf8

docker compose -f ./l5-pt2b/compose.yaml up --abort-on-container-exit
docker compose -f ./l5-pt2b/compose.yaml down



Your Modification Task 2B (Using Only Lesson 5 Hours 1–4 Concepts)
1.	Add restart: unless-stopped to the api service.
2.	Add deploy.resources.limits (memory: 128m, cpus: "0.50") to api.
3.	Start the stack with up -d, check docker compose ps, and then run up --abort-on-container-exit (or inspect api before down).
4.	Tear down cleanly with docker compose -f ./l5-pt2b/compose.yaml down.


********************************************


Practice Task 3: Compose .env, config, and Logs

Starter Code 3 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt3" -Force | Out-Null
@'
services:
  echo-svc:
    image: alpine:3.20
    command: ["sh", "-c", "echo hello"]
'@ | Out-File -FilePath "./l5-pt3/compose.yaml" -Encoding utf8

docker compose -f ./l5-pt3/compose.yaml up --abort-on-container-exit
docker compose -f ./l5-pt3/compose.yaml down

Your Modification Task 3 (Using Only Lesson 5 Hours 5–8 Concepts)

1.	Add ./l5-pt3/.env with TAG_LABEL=l5-lab.
2.	Update command to print echo "label=$TAG_LABEL".
3.	Run docker compose -f ./l5-pt3/compose.yaml config --quiet before up.
4.	Inspect logs with docker compose -f ./l5-pt3/compose.yaml logs --tail 3 before down.


********************************************

Practice Task 3B: Compose Named Volume Persistence & down -v

Starter Code 3B to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt3b" -Force | Out-Null
@'
services:
  logger:
    image: alpine:3.20
    volumes:
      - l5_pt3b_vol:/var/log/app
    command: ["sh", "-c", "echo run >> /var/log/app/events.log && cat /var/log/app/events.log"]
volumes:
  l5_pt3b_vol:
'@ | Out-File -FilePath "./l5-pt3b/compose.yaml" -Encoding utf8

docker compose -f ./l5-pt3b/compose.yaml up --abort-on-container-exit
docker compose -f ./l5-pt3b/compose.yaml down



Your Modification Task 3B 


1.	Add ./l5-pt3b/.env defining ENV_TAG=yard-b and print it inside command.
2.	Run docker compose -f ./l5-pt3b/compose.yaml config --quiet before starting.
3.	Execute up --abort-on-container-exit twice so two lines accumulate in /var/log/app/events.log, then inspect with logs --tail 6.
4.	Tear down including the named volume using docker compose -f ./l5-pt3b/compose.yaml down -v.

********************************************

Practice Task 4: Multi-Stage + Volume + Cleanup Stack
Starter Code 4 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt4" -Force | Out-Null
@'
FROM alpine:3.20 AS builder
RUN echo "v5-artifact" > /tmp/v5.txt
FROM alpine:3.20
COPY --from=builder /tmp/v5.txt /app/v5.txt
ENTRYPOINT ["cat"]
CMD ["/app/v5.txt"]
'@ | Out-File -FilePath "./l5-pt4/Dockerfile" -Encoding utf8

docker build -t l5-pt4:1.0 ./l5-pt4
docker run --rm l5-pt4:1.0
docker rmi l5-pt4:1.0



Your Modification Task 4 

1.	Override CMD once via docker run --rm l5-pt4:1.0 head -n 1 /app/v5.txt.
2.	Add a compose.yaml using l5-pt4:1.0 and a named volume l5_pt4_vol.
3.	Run docker compose -f ./l5-pt4/compose.yaml up --abort-on-container-exit.
4.	Clean up with docker compose -f ./l5-pt4/compose.yaml down -v and docker rmi l5-pt4:1.0.

********************************************

Practice Task 4B: Multi-Stage Compose Build + --rmi local Teardown

Starter Code 4B to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l5-pt4b/src" -Force | Out-Null
"<h1>Fleet Portal v5</h1>" | Out-File -FilePath "./l5-pt4b/src/index.html" -Encoding utf8

@'
FROM alpine:3.20 AS builder
COPY src/index.html /build/index.html

FROM nginx:alpine
COPY --from=builder /build/index.html /usr/share/nginx/html/index.html
'@ | Out-File -FilePath "./l5-pt4b/Dockerfile" -Encoding utf8

@'
services:
  portal:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8098:80"
'@ | Out-File -FilePath "./l5-pt4b/compose.yaml" -Encoding utf8

docker compose -f ./l5-pt4b/compose.yaml up -d --build
docker compose -f ./l5-pt4b/compose.yaml down --rmi 


Your Modification Task 4B 
1.	Add restart: unless-stopped and container_name: l5-pt4b-portal to portal.
2.	Validate with docker compose -f ./l5-pt4b/compose.yaml config --quiet before up -d --build.
3.	Verify the HTTP response with Invoke-WebRequest -Uri "http://localhost:8098" -UseBasicParsing and inspect logs --tail 3.
4.	Clean up with docker compose -f ./l5-pt4b/compose.yaml down --rmi local.





