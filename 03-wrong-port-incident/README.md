# Project 03 - Diagnose a Wrong-Port Incident

## Business Problem

A web application is running inside Docker,
but users cannot connect because of an
incorrect host port configuration.

## Environment

- Apple Silicon macOS
- Docker Desktop
- NGINX
- Terminal
- TCP/IP networking
- curl

## Architecture

Correct configuration:

Client → Port 8080 → Docker → NGINX Port 80

Incorrect configuration:

Client → Port 8081 → Docker → NGINX Port 80

## Troubleshooting Commands

```bash
docker ps -a
docker port boom-port-wrong
curl -I http://127.0.0.1:8081/
docker start boom-port-good
curl -I http://127.0.0.1:8080/
```

## Root Cause

The application was accessible on port 8081
instead of the expected port 8080.

## Resolution

Restored the original container and verified
connectivity on port 8080.

## Verified Results

| Test | Result |
|---|---|
| Initial connectivity | HTTP 200 OK |
| Incident | curl error 7 |
| Incorrect port | 8081 |
| Correct port | 8080 |
| Recovery | HTTP 200 OK |

## Additional Troubleshooting

A container-name typo prevented removal of
the original container. The resulting name
conflict was resolved by starting the
existing container.

## Evidence

Four terminal screenshots are included
in this project folder.

## Security

The service is bound to 127.0.0.1 to
restrict access to the local computer.

## Skills Practiced

- Docker networking
- Incident troubleshooting
- Root cause analysis
- Service recovery
- Technical documentation

## Lessons Learned

[Write your own explanation here.]

## Status

Practical lab completed.
Technical evidence verified.
Independent assessment pending.
