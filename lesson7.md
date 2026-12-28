
Practice Task 1: Dual-Project Isolation With -p

Starter Code 1 to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l7-pt1" -Force | Out-Null
@'
services:
  beacon:
    image: alpine:3.20
    command: ["sh", "-c", "echo 'beacon up'; sleep 4"]
'@ | Out-File -FilePath "./l7-pt1/compose.yaml" -Encoding utf8

docker compose -f ./l7-pt1/compose.yaml up -d
docker compose -f ./l7-pt1/compose.yaml down

Your Modification Task 1 

1.	Start two projects from ./l7-pt1/compose.yaml: alpha-yard and beta-yard.
2.	Scale beacon to 2 in alpha-yard and keep 1 in beta-yard.
3.	Verify both appear in docker compose ls.
4.	Tear down both projects cleanly.


******************


Practice Task 2: External Volume + env_file Hygiene



Starter Code 2 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l7-pt2" -Force | Out-Null
@'
services:
  writer:
    image: alpine:3.20
    command: ["sh", "-c", "echo 'hello'"]
'@ | Out-File -FilePath "./l7-pt2/compose.yaml" -Encoding utf8

docker compose -f ./l7-pt2/compose.yaml up --abort-on-container-exit
docker compose -f ./l7-pt2/compose.yaml down

Your Modification Task 2 

1.	Create an external volume l7_shared_log with docker volume create.
2.	Create ./l7-pt2/meta.env with TAG=l7-ok and attach it via env_file.
3.	Mount l7_shared_log at /logs (external) and append $$TAG to /logs/out.txt on two runs.
4.	Tear down the project with -p pt2-yard, confirm l7_shared_log still exists, then remove l7_shared_log.

