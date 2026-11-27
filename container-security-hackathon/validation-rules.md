# Container Validation Rules

- `/health`, `/info`, and `/api/orders` return successfully.
- Docker Config.User is non-root/non-empty.
- only required application port is exposed.
- healthcheck is configured and succeeds.
- required OCI labels are present.
- `DUMMY-CONTAINER-TOKEN-7d8f9a` is absent from source, history, and image environment.
- no privileged, 22/tcp, SSH, netcat, world-writable app files, or excessive capabilities remain.
