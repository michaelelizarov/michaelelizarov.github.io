---
layout: post
title: "Building Effective SIEM Detections: A Practical Approach"
date: 2025-01-15 10:00:00 +0200
author: Michael Elizarov
image: /assets/images/post-detection-engineering.png
---

Detection engineering is both an art and a science. After years of building and maintaining detection rules across enterprise SIEM platforms, I've learned that the difference between effective detections and noisy ones often comes down to a few key principles.

## The Foundation: Understanding Your Environment

Before writing a single line of KQL or SPL, you need intimate knowledge of your environment. This means:

- **Baseline Normal Behavior**: What does legitimate admin activity look like? When do scheduled tasks typically run? What's the normal pattern of authentication events?
- **Data Source Quality**: Is your data consistent? Are there gaps? Understanding your data's limitations is crucial for setting realistic detection expectations.
- **Business Context**: Different industries have different risk profiles. A detection that works perfectly in finance might generate false positives in a research environment.

## The MITRE ATT&CK Framework

Every detection I write is mapped to MITRE ATT&CK. This isn't just for compliance—it provides a structured way to think about adversary behavior and ensures comprehensive coverage across the attack lifecycle.

When mapping detections, I focus on:

1. **Technique Coverage**: Are we detecting the technique itself or just one implementation?
2. **Adversary Flexibility**: Can an attacker easily bypass this by changing their approach?
3. **Detection Gaps**: What related techniques are we missing?

## Writing Maintainable Detection Logic

A detection rule is code, and like any code, it needs to be maintainable. Here are my key principles:

### Use Clear Variable Names
```
// Bad
let x = SecurityEvent | where y == 4624;

// Good
let successful_logons = SecurityEvent 
| where EventID == 4624
| where LogonType in (2, 10);  // Interactive and RDP logons
```

### Comment Your Intent
Don't just explain what the code does—explain why you're looking for this behavior and what attack it detects.

### Build in Flexibility
Use variables for thresholds and time windows. This makes tuning much easier when your environment changes.

## Handling False Positives

False positives are inevitable, but they can be managed:

1. **Whitelist Strategically**: Use allow-lists for known-good entities, but document why each entry exists
2. **Context is Key**: Enrich your alerts with context that helps analysts quickly determine legitimacy
3. **Continuous Refinement**: Review your detections regularly and tune based on analyst feedback

## Testing and Validation

Never deploy a detection without testing. I use a multi-stage approach:

1. **Historical Data Testing**: Run the detection against historical data to establish baseline hit rate
2. **Peer Review**: Have another engineer review the logic and test cases
3. **Staged Rollout**: Deploy to a test environment first, then gradually to production
4. **Metrics Tracking**: Monitor alert volume, false positive rate, and mean time to triage

## Conclusion

Effective detection engineering requires technical skills, business understanding, and operational discipline. By following these principles, you can build detections that actually help your security team rather than overwhelming them with noise.

In future posts, I'll dive deeper into specific techniques, including threat hunting methodologies and automation strategies for detection maintenance.

What detection engineering challenges are you facing? Feel free to reach out—I'm always interested in discussing approaches and lessons learned.