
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

******************

Practice Task 3: Labeled Scalable Stack + stop vs. down

Starter Code 3 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l7-pt3" -Force | Out-Null
@'
services:
  mover:
    image: alpine:3.20
    command: ["sh", "-c", "echo 'moving'; sleep 5"]
'@ | Out-File -FilePath "./l7-pt3/compose.yaml" -Encoding utf8

docker compose -p pt3-yard -f ./l7-pt3/compose.yaml up -d
docker compose -p pt3-yard -f ./l7-pt3/compose.yaml down

Your Modification Task 3 

1.	Add labels: (course.lesson: "7", yard.task: "pt3").
2.	Start with --scale mover=2, list matching containers via docker ps --filter, then stop and inspect ps -a.
3.	Finish with down.

******************

Practice Task 4: External Config Mount + $$ Escaping + Volume Cleanup

Starter Code 4 to Inspect
PowerShell
New-Item -ItemType Directory -Path "./l7-pt4" -Force | Out-Null
"route=direct" | Out-File -FilePath "./l7-pt4/route.conf" -Encoding utf8
chmod 644 ./l7-pt4/route.conf

@'
services:
  relay:
    image: alpine:3.20
    volumes:
      - ./route.conf:/etc/route.conf:ro
    command: ["sh", "-c", "cat /etc/route.conf"]
'@ | Out-File -FilePath "./l7-pt4/compose.yaml" -Encoding utf8

docker compose -p pt4-yard -f ./l7-pt4/compose.yaml up --abort-on-container-exit
docker compose -p pt4-yard -f ./l7-pt4/compose.yaml down

Your Modification Task 4 

1.	Create external volume l7_pt4_vol and add ./l7-pt4/relay.env (NODE_ID=R7).
2.	Attach relay.env via env_file and print node=$$NODE_ID alongside /etc/route.conf.
3.	Write output to /vol/out.txt inside l7_pt4_vol, verify with config --quiet, and run up --abort-on-container-exit.
4.	Run down, then delete l7_pt4_vol.


******************

Practice Task 5 (Capstone Synthesis): Dual-Project External-Volume Yard With Read-Only Config, Labels, Scaling, and stop vs. down



Starter Code 5 to Inspect

PowerShell
New-Item -ItemType Directory -Path "./l7-pt5" -Force | Out-Null
"yard=main" | Out-File -FilePath "./l7-pt5/yard.conf" -Encoding utf8
chmod 644 ./l7-pt5/yard.conf

@'
services:
  courier:
    image: alpine:3.20
    volumes:
      - ./yard.conf:/etc/yard/yard.conf:ro
    command: ["sh", "-c", "cat /etc/yard/yard.conf && sleep 5"]
'@ | Out-File -FilePath "./l7-pt5/compose.yaml" -Encoding utf8

docker compose -f ./l7-pt5/compose.yaml up -d
docker compose -f ./l7-pt5/compose.yaml down

Your Modification Task 5 

1.	External Volume & Env Hygiene: Create an external volume l7_pt5_spool with docker volume create, and create ./l7-pt5/shift.env with SHIFT_TAG=L7-CAP.
2.	Labels, Config Mount, & $$ Escaping: Update ./l7-pt5/compose.yaml to:
o	Attach ./l7-pt5/shift.env via env_file.
o	Add labels: (course.lesson: "7", yard.cap: "pt5").
o	Mount l7_pt5_spool at /spool (external: true) alongside ./yard.conf:/etc/yard/yard.conf:ro.
o	Use $$SHIFT_TAG inside command so it appends a timestamped/tagged entry to /spool/shift.log without Compose interpolation warnings.
3.	Audit & Dual-Project Scale: Run config --quiet and config --services, then start two projects from the same YAML: yard-a scaled to courier=2 and yard-b scaled to courier=1. Confirm both appear in docker compose ls.
4.	Filter, Logs, restart, & stop vs. down: Filter running containers by label=yard.cap=pt5, print logs --tail 2 courier for yard-a, restart courier in yard-a, then stop yard-a and inspect ps -a.
5.	Symmetric Teardown & Volume Hygiene: Tear down yard-a and yard-b with down, confirm l7_pt5_spool still exists in docker volume ls, and remove l7_pt5_spool manually.


