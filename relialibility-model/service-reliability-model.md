# Service Reliability Model

## Customer Journey
User -> CloudFront -> API Gateway -> EKS -> Aurora/MSK -> External Providers

## Availability Target
99.99%

## Ownership
| Area | Owner |
|---|---|
| SLO | SRE + Product |
| EKS | Platform Team |
| Aurora | Database Team |
| External Providers | Product Team |

## Key Failure Modes
- API throttling
- EKS node failure
- Aurora writer failure
- MSK broker outage
- External API timeout
