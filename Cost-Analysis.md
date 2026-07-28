#  💰  Cost Analysis

## Overview

This project was designed with AWS Free Tier eligibility and cost optimization in mind. Most networking resources used in this project are free, while temporary resources that may incur charges were removed immediately after testing.

---

## AWS Services Used

| Service | Free Tier Eligible | Notes |
|---------|--------------------|------|
| Amazon VPC | ✅ Yes | No additional cost |
| Subnets | ✅ Yes | Included with VPC |
| Route Tables | ✅ Yes | No additional cost |
| Internet Gateway | ✅ Yes | No additional cost |
| Elastic IP | ✅ Yes* | Free when attached to a running resource |
| NAT Gateway | ❌ No | Hourly charges apply |

---

## Cost Optimization

The following measures were taken to minimize AWS charges:

- Created the NAT Gateway only for demonstration and testing.
- Deleted the NAT Gateway after validation.
- Released the associated Elastic IP.
- Avoided deploying chargeable compute or database resources.

---

## Estimated Cost

| Resource | Estimated Cost |
|----------|----------------|
| VPC | Free |
| Subnets | Free |
| Route Tables | Free |
| Internet Gateway | Free |
| NAT Gateway (Temporary) | Less than $1 |
| Elastic IP | Released after testing |

---

## Conclusion

By cleaning up temporary resources after testing, this project remained cost-effective while still demonstrating production-style AWS networking concepts.