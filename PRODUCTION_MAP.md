# Production Map

## Domains
- cloudwithjosh.com -> Portfolio
- www.cloudwithjosh.com -> Portfolio
- nexgenhealthapp.com -> NexGEN
- www.nexgenhealthapp.com -> NexGEN

## Load Balancer
- ALB: my-app-alb

## Target Groups
- portfolio-tg-v2 -> nexgen-server:5001 (portfolio.service)
- my-app-targets -> nexgen-server:5000
- health-targets -> system-monitor / health route
- logs-targets -> cloud log analyzer route
- file-targets -> log file analyzer route

## Listener Rules

### Priorities 1 and 2 on both listeners
These rules match only the hosts `cloudwithjosh.com` and `www.cloudwithjosh.com` and the exact paths below. Both issue a permanent redirect (HTTP 301) and preserve the query string.

| Priority | Exact request path | Redirect destination |
| --- | --- | --- |
| 1 | `/projects/system-health-checker` | `https://www.cloudwithjosh.com/projects/case-studies/system-health-checker` |
| 2 | `/projects/log-file-analyzer` | `https://www.cloudwithjosh.com/projects/case-studies/log-file-analyzer` |

The Work page links directly to the destinations. Both case studies render in `portfolio.service`; neither redirect needs the stopped `system-monitor-dashboard` EC2 instance.

### HTTP :80
- 1-2: Exact portfolio redirects above.
- 3: `/projects/system-health*` -> `health-targets`
- 4: `cloudwithjosh.com`, `www.cloudwithjosh.com` -> 301 to HTTPS (same host, path, and query)
- 5: `nexgenhealthapp.com`, `www.nexgenhealthapp.com` -> `my-app-targets`
- Default: 301 to HTTPS (same host, path, and query)

### HTTPS :443
- 1-2: Exact portfolio redirects above.
- 3: `/projects/log-file-analyzer*` -> `file-targets`
- 4: `/cloud-log-analyzer` -> `logs-targets`
- 5: `/projects/system-health*` -> `health-targets`
- 6: `cloudwithjosh.com`, `www.cloudwithjosh.com` -> `portfolio-tg-v2`
- 7: `nexgenhealthapp.com`, `www.nexgenhealthapp.com` -> `my-app-targets`
- Default: `portfolio-tg-v2`

## EC2 Services

### nexgen-server
- nexgen.service -> port 5000
- portfolio.service -> port 5001

## Notes
- Portfolio currently runs on the same EC2 instance as NexGEN.
- Long-term goal: move portfolio to its own EC2 instance.
