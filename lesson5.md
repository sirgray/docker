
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


