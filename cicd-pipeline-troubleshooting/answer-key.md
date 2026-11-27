# Answer Key

## Issue 1
Change workflow branches from `broken` to `main` in push and pull-request triggers.

## Issue 2
Install `application/requirements.txt` in both test and build jobs.

## Issue 3
Set `APP_ENV=test` for tests and `APP_ENV=local` for local deployment. Keep `APP_PORT=5000`.

## Issue 4
Run `python -m pytest -q tests` from the repository root.

## Issue 5
Remove `working-directory: wrong-directory`; execute `docker build -t hackathon-app:<tag> .` from repository root.

## Issue 6
Create `artifact/application.zip`, for example by archiving `application/`, and upload `artifact/application.zip`.

## Issue 7
Set `build.needs: test`; set `deploy.needs: build`.

## Issue 8
Map host port 5000 to container port 5000 and ensure the image tag was built successfully.

The application, Dockerfile, tests, and scripts should remain unchanged except for pipeline or environment fixes.
