# Expected Container Remediation

Use a supported current slim or distroless base; upgrade pinned Python and OS packages; remove curl, netcat, and SSH packages; create a numeric non-root user; apply restrictive ownership; remove embedded dummy data; expose only 8080/tcp; add a health check that uses no extra network tools; add OCI labels; remove `privileged: true`; and set a read-only root filesystem with dropped capabilities. Do not claim zero findings because upstream image findings may remain.
