# Cloud Cost Answer Key

| # | Resource | Evidence | Root cause | Remediation | Impact | Risk |
|---|---|---|---|---|---|---|
|1|i-dev-web,i-test-api,i-stage-web|CPU 8-28%, m5/c5.2xlarge|oversized compute|right-size only after workload validation|high|performance regression|
|2|i-dev-web,i-test-api|720/720 active hours|non-production always on|schedule shutdown or start/stop|high|availability outside schedule|
|3|vol-dev-old|unattached, $45, 500 GB|unused orphaned volume|snapshot then delete if retention permits|medium|data loss if needed|
|4|vol-overprod|2000 GB io1, $120|over-provisioned storage and IOPS|gp3, resize and retest|high|latency/IOPS regression|
|5|s3-acme-app|$150 and 5000 GB inventory|no lifecycle evidence|tier old objects and lifecycle|medium|retrieval/retention risk|
|6|alb-unused|$35, 1% network|no targets meaningful traffic|confirm dependencies then remove|medium|hidden dependency risk|
|7|nat-dev|$74 and low 8% network|gateway in low-utilization environment|private routes or central NAT if safe|medium|egress design regression|
|8|eks-dev,eks-prod|requests 4000m/8Gi and 8000m/16Gi; low utilization|over-provisioned Kubernetes resources|vertical sizing and HPA|high|throttling/OOM|
|9|eks fixed_capacity/without autoscaling|fixed capacity locals, utilization varies|no autoscaling|HPA/min/max and VPA recommendations|high|capacity or cost risk|
|10|stage/NAT/ALB/dev volumes|missing or incomplete tags|no tagging standard|Environment/Owner/CostCenter tags|medium|cost attribution loss|
