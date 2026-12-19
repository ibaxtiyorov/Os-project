# SOC 3010 Operating Systems Term Project — Team 4

**Team Number:** 4  
**Team Leader:** Bekchonov Xurshidbek (U2410053)

## Build
```bash
make clean && make
```

## Run locally (three terminals)
Terminal 1 — start the server:
```bash
./server 5000
```

Terminal 2 — start one worker:
```bash
./worker 127.0.0.1 5000
```

Terminal 3 — submit a job:
```bash
./client 127.0.0.1 5000 submit "echo Hello from worker" 10
```

The server writes job state changes to `jobs.log` and captured output to
`out/<job-id>.out`. Create the output directory before starting the server:
```bash
mkdir -p out
```

Worker usage:
```bash
./worker <server-host> <server-port> [K]
```
The worker advertises the requested capacity `K`. The current worker processes
jobs sequentially; use `K=1` for the implemented execution behavior.

## Implemented in this submission
- TCP client/server and worker connections.
- Job submission and T4-prefixed job IDs.
- FIFO selection of queued jobs by the server scheduler.
- Worker execution through `/bin/sh -c`, with stdout/stderr capture.
- Timeout enforcement by terminating the child process group.
- Worker result reporting and server-side output-file persistence.
- Append-only journal with `fsync`, replay on server startup, and re-queueing
  jobs whose last recorded state was RUNNING.

## Known limitations
- Client commands `status`, `cancel`, and `fetch` are parsed and sent by the
  client, but the server currently responds `ERROR NOT_IMPLEMENTED`.
- The worker currently executes one job at a time; concurrent execution up to
  an advertised `K > 1` is not implemented.
- The verification performed for this hand-in used the server and worker on
  the same Ubuntu VM (loopback networking), not two separate physical
  machines/VMs. The cross-machine demonstration remains unverified.

## Team ownership
| Component               | Owner                 |
| ----------------------- | --------------------- |
| Protocol and Client     | G'ulomov Behzod       |
| Scheduler and Policy    | Erkinov Odilbek       |
| Worker and Limits       | Baxtiyorov Isfandiyor |
| Durability and Recovery | Bekchonov Xurshidbek  |
| Operations and Report   | Bekchonov Xurshidbek  |
