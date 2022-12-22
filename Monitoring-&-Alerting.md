## Monitoring & Alerting model

| Metric | Unit | How to collect | Allowed values | Criticality | Mitigation plan |
| --- | ----------- | ----------- | ----------- | ----------- | ----------- |
| Startup time | ms | Firebase Performance Monitor | 1ms - 6000ms | High | Add more resources |
| App Availability | ms | Firebase Performance Monitor | 1ms - Infinity | High | Investigate issues |
| Average resource upload time | ms | Firebase Performance Monitor | 1ms - 10000ms | Low | Compress resource, limit resource size |
| Failed requests per day | number | Firebase Analytics | 1+ | High | Investigate issues |
| Client errors per day | number | Firebase Analytics | 1+ | High | Investigate issues |
| Amount of online users | number | Firebase Analytics | 0 - Infinity | - | - |
| Messages sent per day | number | Firebase Analytics | 0 - 1000 | - | - |
| Average session time | ms | Firebase Analytics | 1ms - Infinity | - | - |
| Active sessions | number | Firebase Analytics | 1+ | - | - |
| Inactive users | number | Firebase Cloud Function | 1+ | Low | Block/delete inactive account |
| Reported messages and users | number | Admin tool | 1+ | High | Block/delete reported accounts |
| DNS Lookup time | ms | Firebase Performance Monitor | 1ms-50ms | Medium | - |
| Memory usage | mb | Firebase Performance Monitor | * | High | Increase memory |