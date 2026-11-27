# Project 03 - Diagnose a Wrong-Port Incident

## Business Problem

A web application is running inside Docker,
but customers cannot connect because of
an incorrect host port configuration.

## Environment

- Apple Silicon macOS
- Docker Desktop
- NGINX
- Terminal
- curl
- TCP/IP networking

## Architecture

Client → Host Port → Docker → NGINX

Correct mapping:
127.0.0.1:8080 → Container Port 80

Incorrect mapping:
127.0.0.1:8081 → Container Port 80

## Troubleshooting Commands

docker ps -a
docker port boom-port-wrong
docker logs --tail 10 boom-port-wrong
curl -i --max-time 5 http://127.0.0.1:8080/

## Root Cause

The lab simulates a mismatch between the
requested host port and the published port.

## Resolution

Recreate the container using the correct
host port mapping.

## Actual Results

- Initial connectivity: [actual result]
- Failure observed: [actual error]
- Port mapping: [actual mapping]
- Recovery test: [actual HTTP status]

## Security

Bind the service to localhost to avoid
unnecessary network exposure.

## Lessons Learned

[Explain what you learned in your own words.]

## Status

Lab completed.
Independent technical assessment pending.
