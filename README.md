# Site-Reliability-Engineer-Assessment
Maybank Assessment - Site Reliability Engineer
Site Reliability Engineer Assessment
Selected Cloud: AWS
Candidate Declaration

This submission uses Amazon Web Services (AWS) consistently throughout the assessment.

The architecture supports:

Customer Journey Availability: 99.99%
Recovery Time Objective (RTO): 45 minutes
Recovery Point Objective (RPO): 5 minutes
Multi-region disaster recovery
Reliability controls across:
Application layer
Platform layer
External service dependencies

1. Service Reliability Model (20%)
Business-Critical User Journey

Primary customer transaction flow:


Critical Customer Journeys:
Journey	Business Impact	Criticality
User Login	Customer access	Tier 1
Product Lookup	Revenue Generation	Tier 1
Order Placement	Revenue Generation	Tier 1
Payment Processing	Revenue Protection	Tier 1
Notification Delivery	Customer Experience	Tier 2

Dependency Mapping:
1.Internal Dependencies
Component	Dependency
CloudFront	API Gateway
API Gateway	EKS
EKS	Aurora
EKS	MSK
EKS	External Providers

2. External Dependencies
Dependency	Failure Type
Provider A	Timeout
Provider B	Authentication Failure
Internet	Latency
DNS	Resolution Failure

Failure Mode Analysis:
Component	Failure Mode	Customer Impact
CloudFront	Cached stale object	Low
API Gateway	Throttling	Medium
EKS	Pod crash	Medium
EKS	Node failure	Medium
Aurora	Writer unavailable	High
MSK	Broker unavailable	High
Provider A	Timeout	High
Provider B	API error	High

Reliability Ownership Model:
Area	Owner
Customer SLO	Product Owner
Platform SLO	SRE Team
EKS	Platform Team
Aurora	Database Team
MSK	Platform Team
External Providers	Vendor Management + Product Team

RACI:
Activity	Product	SRE	Platform	Engineering
SLO Definition	A	R	C	C
Error Budget	A	R	C	C
Reliability Improvements	C	A	R	R
Postmortem	C	A	R	R

2. SLI / SLO Specification
Availability SLO

Target: 99.99%
Error Budget: 0.01%
Monthly Budget: ~4.38 minutes

Availability SLI
Formula: Successful Requests / Total Requests

Measured from:
API Gateway 2xx
API Gateway 4xx (customer-caused excluded)
API Gateway 5xx included


Latency SLI
P95 < 300ms
P99 < 1000ms
Measured using:
 - CloudWatch
 - AWS X-Ray

Transaction Completion SLI
Completed Orders / Started Orders
Target: 99.9%

External Dependency SLI
Provider Availability: 99.5%
Measured independently.
Provider outages do not consume internal platform error budget after circuit breaker activates.

3. Observability Architecture (15%)
Architecture
CloudFront
   |
API Gateway
   |
EKS
   |
Aurora
MSK
   |
CloudWatch
X-Ray
OpenTelemetry

Telemetry Standards
Logs

JSON structured logs.
Mandatory fields:
{
 "trace_id":"",
 "request_id":"",
 "service":"",
 "customer_id":"",
 "status_code":"",
 "latency_ms":""
}


Metrics
Golden Signals:
Latency
Traffic
Errors
Saturation

Additional:
Queue depth
Aurora replication lag
External provider latency
