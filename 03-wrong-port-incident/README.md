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

Client requests port 8080 -> Docker host port 8080
-> NGINX container port 80

Incorrect configuration:

Client requests port 8080
Docker exposes port 8081 -> NGINX container port 80

The host port mismatch causes the connection failure.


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

- A running container does not guarantee service availability.
- Incorrect host port mapping can cause connection failures.
- Docker ps helps identify published ports.
- Containers must be recreated to change published ports.
- HTTP 200 confirms successful service recovery.

## Independent Troubleshooting Retest

Date: 30 November 2026

| Verification | Result |
|---|---|
| Expected host port | 9090 |
| Incorrect host port | 9091 |
| Initial connection | curl error 7 |
| Corrected host port | 9090 |
| Recovery | HTTP 200 OK |

The port mismatch was identified independently.
Container recreation was performed with guidance.
The unrelated Open WebUI container remained running.

## Status

- Original practical lab completed.
- Troubleshooting retest completed on 30 November 2026.
- Root cause independently identified.
- Service recovery verified.
- Final proficiency assessment pending.
