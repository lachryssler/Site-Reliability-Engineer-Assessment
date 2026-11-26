# AWS Site Reliability Engineer Assessment

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Availability](https://img.shields.io/badge/SLO-99.99%25-green)
![RTO](https://img.shields.io/badge/RTO-45%20Minutes-blue)
![RPO](https://img.shields.io/badge/RPO-5%20Minutes-blue)
![Status](https://img.shields.io/badge/Assessment-Complete-success)

## Overview

This repository presents an AWS-based Site Reliability Engineering assessment for a Tier-1 digital service built on CloudFront, API Gateway, EKS, MSK, Aurora, and external service providers.

## Architecture

- CloudFront
- AWS WAF / Shield
- API Gateway
- Amazon EKS
- Amazon MSK
- Aurora Global Database
- Route53 Failover
- Multi-Region Disaster Recovery

## Navigation

| Section | Document |
|----------|----------|
| Reliability Model | reliability-model/service-reliability-model.md |
| SLI/SLO | reliability-model/sli-slo-specification.md |
| Observability | observability/observability-architecture.md |
| Resilience | resilience/resilience-strategy.md |
| DR Runbook | dr/dr-runbook.md |
| Game Day | dr/game-day-plan.md |
| Incident Command | incident-management/incident-command-model.md |
| Roadmap | roadmap/90-day-roadmap.md |
| Architecture Diagram | architecture/aws-sre-architecture.drawio |

## Key Targets

| Metric | Target |
|----------|----------|
| Availability | 99.99% |
| RTO | 45 Minutes |
| RPO | 5 Minutes |
| Error Budget | 4.38 Minutes / month |

## Assumptions

- Aurora Global Database enabled.
- Cross-region replication available.
- External providers expose health endpoints.

## Business-Critical User Journey
Customer --> CloudFront --> API Gateway --> EKS Services --> MSK --> Aurora --> External Provider A | External Provider B

## AWS Tier-1 Digital Service Reliability Architecture
<img width="2200" height="1400" alt="image" src="https://github.com/user-attachments/assets/0db6c43f-a389-4783-b88c-50cc9964817d" />

