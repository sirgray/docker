
Practice Task 1  Two-Container Network Call + Memory/CPU Limit

Inspect the starter code below, trace how the two containers interact, and then modify it using 
Starter Code 1 to Inspect

PowerShell
# 1. Create network and serve a small message from backend-svc
New-Item -ItemType Directory -Path "./pt1-site" -Force | Out-Null
"Hello from backend-svc!" | Out-File -FilePath "./pt1-site/index.html" -Encoding utf8
chmod 644 ./pt1-site/index.html
$pt1Dir = (Resolve-Path "./pt1-site").Path

docker network create pt1-net
docker run -d --name backend-svc --network pt1-net -v "${pt1Dir}:/usr/share/nginx/html:ro" nginx:alpine
docker run --rm --network pt1-net alpine wget -qO- http://backend-svc

# 2. Clean up
docker stop backend-svc | Out-Null
docker rm backend-svc | Out-Null
docker network rm pt1-net | Out-Null

Your Modification Task 1 
Modify Starter Code 1 so your updated script achieves all four of the following results:
1.	Add resource limits to backend-svc: Run backend-svc with --memory="128m" and --cpus="0.5".
2.	Check stats before querying: Run docker stats backend-svc --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}" before calling wget.
3.	Verify isolation from default network: Run a second wget -qO- -T 3 http://backend-svc from an alpine container without --network pt1-net and print Write-Output "Outside exit: $LASTEXITCODE".
4.	Keep cleanup intact: Stop and remove backend-svc and remove pt1-net.


******************************

Practice Task 2: HEALTHCHECK Status & Dynamic Network Connect

Inspect the starter code below, trace what happens during startup and health checks, and then modify it using 
Starter Code 2 to Inspect

PowerShell
# 1. Build an nginx image with a HEALTHCHECK
New-Item -ItemType Directory -Path "./pt2-web" -Force | Out-Null
"Ready" | Out-File -FilePath "./pt2-web/index.html" -Encoding utf8
chmod 644 ./pt2-web/index.html

@'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
HEALTHCHECK --interval=3s --timeout=2s --start-period=1s --retries=2 \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
'@ | Out-File -FilePath "./pt2-web/Dockerfile" -Encoding utf8

docker build -t pt2-hc:1.0 ./pt2-web
docker run -d --name pt2-srv pt2-hc:1.0
Start-Sleep -Seconds 5
docker inspect pt2-srv --format "{{.State.Health.Status}}"

# 2. Clean up
docker stop pt2-srv | Out-Null
docker rm pt2-srv | Out-Null
docker rmi pt2-hc:1.0

Your Modification Task 2

Modify Starter Code 2 so your updated script achieves all four of the following results:
1.	Create and attach a network: Create pt2-net, run pt2-srv attached to --network pt2-net with --memory="128m".
2.	Query pt2-srv by name from another container: After waiting 5 seconds and checking {{.State.Health.Status}}, run a temporary alpine container on --network pt2-net to fetch http://pt2-srv.
3.	Connect and disconnect a second network: Create pt2-temp-net, run docker network connect pt2-temp-net pt2-srv, then docker network disconnect pt2-temp-net pt2-srv, and remove pt2-temp-net.

*************************

Practice Task 3: Logs, Exit Codes, and Safe Pruning

Inspect the starter code below, trace what each command does, and then modify it using.
Starter Code 3 to Inspect

PowerShell
# 1. Run a short job that exits with code 3 and inspect logs/exit code
docker run --name pt3-job alpine sh -c 'echo "Step 1 OK"; echo "Step 2 failed" >&2; exit 3'
docker logs pt3-job
docker inspect pt3-job --format "ExitCode={{.State.ExitCode}}"

# 2. Check disk usage and prune stopped containers
docker system df
docker container prune -f


Your Modification Task 3 
Modify Starter Code 3 so your updated script achieves all four of the following results:
1.	Filter logs with Select-String: Filter docker logs pt3-job using Select-String -Pattern "Step 2".
2.	Verify docker ps -a before pruning: Show pt3-job in docker ps -a --filter "name=pt3-job" --format "table {{.Names}}\t{{.Status}}" before calling docker container prune -f.
3.	Run a second stopped container (pt3-job2): Create a second stopped container pt3-job2 that prints "Second job done" before docker container prune -f removes both.
4.	Confirm removal after pruning: Run docker ps -a --filter "name=pt3-job" after docker container prune -f to confirm neither container remains.

***********************************

Practice Task 4: Full Mini-Pipeline With Network, Health, Limits, Logs, and Cleanup

Inspect the starter code below, trace every step, and then modify it using 
Starter Code 4 to Inspect

PowerShell
# 1. Create folder, HTML, and Dockerfile with HEALTHCHECK
New-Item -ItemType Directory -Path "./pt4-svc" -Force | Out-Null
"Service v4 Up" | Out-File -FilePath "./pt4-svc/index.html" -Encoding utf8
chmod 644 ./pt4-svc/index.html

@'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
HEALTHCHECK --interval=3s --timeout=2s --start-period=1s --retries=2 \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
'@ | Out-File -FilePath "./pt4-svc/Dockerfile" -Encoding utf8

# 2. Build, run on a custom network, query by name, and clean up
docker network create pt4-net
docker build -t pt4-web:1.0 ./pt4-svc
docker run -d --name pt4-srv --network pt4-net pt4-web:1.0
Start-Sleep -Seconds 4
docker run --rm --network pt4-net alpine wget -qO- http://pt4-srv

docker stop pt4-srv | Out-Null
docker container prune -f | Out-Null
docker network rm pt4-net | Out-Null
docker rmi pt4-web:1.0

Your Modification Task 4 

Modify Starter Code 4 so your updated script achieves all four of the following results:
1.	Add resource limits: Run pt4-srv with --memory="128m" and --cpus="0.5".
2.	Check health status and stats snapshot: After Start-Sleep -Seconds 4, print {{.State.Health.Status}} via docker inspect and print a one-shot stats snapshot via docker stats pt4-srv --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}".
3.	Check the last 2 log lines: Run docker logs pt4-srv --tail 2 after calling http://pt4-srv from the client container.
4.	Keep full cleanup at the end: Stop pt4-srv, run docker container prune -f, remove pt4-net, and remove pt4-web:1.0.


4.	Clean up everything: Stop/remove pt2-srv, remove pt2-net, and remove image pt2-hc:1.0.
<img width="468" height="565" alt="image" src="https://github.com/user-attachments/assets/418c574e-8e68-4e6d-818b-72fa8ae6353d" />
