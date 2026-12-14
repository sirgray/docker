Practice Task 1: Building and Running a Custom Image With FROM, COPY, ENV, and CMD

Inspect the starter code below carefully, trace what each line does, and then modify it.

Starter Code 1 to Inspect
PowerShell
# 1. Create a small message file and Dockerfile
"Starting lab check" | Out-File -FilePath "./msg.txt" -Encoding utf8

@"
FROM alpine:3.20
WORKDIR /lab
COPY msg.txt .
ENV LAB_NAME="lesson3-pt1"
CMD ["sh", "-c", "echo $LAB_NAME && cat msg.txt"]
"@ | Out-File -FilePath "./Dockerfile" -Encoding utf8

# 2. Build and run the custom image
docker build -t pt1-app:v1 .
docker run --rm pt1-app:v1

Your Modification Task 1 

Modify Starter Code 1 so your updated script achieves all four of the following results:

1.	Change the image tag and LAB_NAME: Build and tag the image as pt1-app:v2 and set default ENV LAB_NAME="lesson3-modified".
2.	Add a RUN step in the Dockerfile: Add RUN echo "Building pt1-app:v2" inside the Dockerfile before CMD.
3.	Override LAB_NAME on the second docker run: Run pt1-app:v2 once with its default LAB_NAME, and a second time passing -e LAB_NAME="runtime-override".
4.	Check local images matching pt1-app: Add docker images --filter "reference=pt1-app" at the end.

*****************

Practice Task 1B: WORKDIR, RUN Setup, and Overriding CMD at Runtime

Inspect the starter code below, trace what happens at build time vs. container start time, and then modify it.

Starter Code 1B to Inspect
PowerShell
# 1. Create a folder and write a Dockerfile
New-Item -ItemType Directory -Path "./pt1b-app" -Force | Out-Null
"First line" | Out-File -FilePath "./pt1b-app/notes.txt" -Encoding utf8

@'
FROM alpine:3.20
WORKDIR /app
COPY notes.txt .
CMD ["cat", "/app/notes.txt"]
'@ | Out-File -FilePath "./pt1b-app/Dockerfile" -Encoding utf8

# 2. Build and run with default CMD
docker build -t pt1b-demo:v1 ./pt1b-app
docker run --rm pt1b-demo:v1


Your Modification Task 1B 

Modify Starter Code 1B so your updated script achieves all four of the following results:
1.	Append a second line during RUN: Add a RUN instruction inside the Dockerfile that appends "Second line from RUN" to /app/notes.txt during build time.
2.	Add a default ENV variable: Set ENV APP_MODE="practice-1b" inside the Dockerfile.
3.	Run twice—default CMD and overridden CMD: Run pt1b-demo:v1 once with its default CMD, and a second time overriding CMD to run sh -c 'echo "Mode=$APP_MODE" && head -n 1 /app/notes.txt'.
4.	Clean up the temporary folder: Remove ./pt1b-app cleanly at the end with Remove-Item.


***************

Practice Task 2: Layers, Tagging, .dockerignore, and Error Spotting in PowerShell

Inspect the starter code below carefully, trace what each line does, and then modify it.

Starter Code 2 to Inspect
PowerShell
# 1. Create files and a Dockerfile
"hello v1" | Out-File -FilePath "./info.txt" -Encoding utf8

@"
FROM alpine:3.20
COPY info.txt /app/info.txt
CMD ["cat", "/app/info.txt"]
"@ | Out-File -FilePath "./Dockerfile" -Encoding utf8

# 2. Build image, inspect history, and run container
docker build -t pt2-app:1.0 .
docker history pt2-app:1.0 | Select-Object -First 5
docker run --rm pt2-app:1.0

# 3. Clean up image
docker rmi pt2-app:1.0

Your Modification Task 2 

Modify Starter Code 2 so your updated script achieves all four of the following results:
1.	Add a .dockerignore file: Create ./.dockerignore containing "*.tmp" before building.
2.	Tag two versions during build: Build with -t pt2-app:1.0 -t pt2-app:latest.
3.	Create a third tag with docker tag: Tag pt2-app:1.0 as pt2-app:v1-backup and list images matching pt2-app.
4.	Remove all three tags cleanly at the end: Remove pt2-app:1.0, pt2-app:latest, and pt2-app:v1-backup with docker rmi.


****************

Practice Task 2B: Build Cache Ordering, .dockerignore, and Tag Cleanup

Inspect the starter code below, trace how layers and tags behave across builds, and then modify it using 
Starter Code 2B to Inspect
PowerShell
# 1. Create source files and Dockerfile
New-Item -ItemType Directory -Path "./pt2b-lab" -Force | Out-Null
"alpha" | Out-File -FilePath "./pt2b-lab/data.txt" -Encoding utf8

@'
FROM alpine:3.20
COPY data.txt /work/data.txt
RUN apk add --no-cache curl
CMD ["cat", "/work/data.txt"]
'@ | Out-File -FilePath "./pt2b-lab/Dockerfile" -Encoding utf8

# 2. Build and inspect history
docker build -t pt2b-app:1.0 ./pt2b-lab
docker history pt2b-app:1.0 | Select-Object -First 6

# 3. Clean up image and folder
docker rmi pt2b-app:1.0
Remove-Item -Path "./pt2b-lab" -Recurse -Force

Your Modification Task 2B 

Modify Starter Code 2B so your updated script achieves all four of the following results:
1.	Add .dockerignore: Create ./pt2b-lab/.dockerignore ignoring "*.bak" and "scratch.txt".
2.	Reorder RUN and COPY for better cache reuse: Place RUN apk add --no-cache curl before COPY data.txt /work/data.txt in the Dockerfile.
3.	Update data.txt and rebuild with multiple tags: Build pt2b-app:1.0 -t pt2b-app:latest, update data.txt to "beta", and build again with -t pt2b-app:1.1 -t pt2b-app:latest.
4.	Inspect images and remove all tags cleanly: List images matching pt2b-app, then remove pt2b-app:1.0, pt2b-app:1.1, and pt2b-app:latest with docker rmi.
