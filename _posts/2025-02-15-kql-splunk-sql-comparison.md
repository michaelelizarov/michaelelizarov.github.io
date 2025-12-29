---
layout: post
title: "KQL vs SPL vs SQL: A Detection Engineer's Perspective"
date: 2025-02-15 09:00:00 +0200
author: Michael Elizarov
image: /assets/images/post-query-languages.png
---

As a detection engineer working across multiple SIEM platforms, I regularly switch between Kusto Query Language (KQL), Splunk Processing Language (SPL), and SQL. Each has strengths and quirks that shape how we write detections. Here's what I've learned from writing thousands of queries across all three.

## The Philosophical Differences

### KQL (Azure Sentinel, Defender)
KQL feels like working with data pipelines. Everything flows left to right, with each operator transforming the data for the next step. It's intuitive once you embrace the pipeline metaphor.

### SPL (Splunk)
SPL is about search refinement. You start broad and progressively narrow results using pipes. It's powerful but can feel verbose for complex analytics.

### SQL
SQL is set-based and declarative. You describe what you want, not how to get it. It's familiar to many but can be awkward for temporal analysis and log processing.

## Common Detection Pattern: Failed Logins

Let's write the same detection in all three languages—alert on 5+ failed logins for a user within 10 minutes.

### KQL
```
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(10m)
| summarize FailedAttempts = count() by Account, bin(TimeGenerated, 10m)
| where FailedAttempts >= 5
```

**Strengths**: Clean pipeline, excellent time binning, readable aggregation.

### SPL
```
index=windows EventCode=4625 earliest=-10m
| bin _time span=10m
| stats count as FailedAttempts by Account, _time
| where FailedAttempts >= 5
```

**Strengths**: Flexible search syntax, powerful stats commands.

### SQL
```sql
SELECT 
    Account,
    FLOOR(EXTRACT(EPOCH FROM TimeGenerated) / 600) AS time_bucket,
    COUNT(*) AS FailedAttempts
FROM SecurityEvents
WHERE EventID = 4625
    AND TimeGenerated > NOW() - INTERVAL '10 minutes'
GROUP BY Account, time_bucket
HAVING COUNT(*) >= 5
```

**Strengths**: Standardized, widely known, excellent for joins.

## Where Each Excels

### KQL Shines At:
- **Time-based analysis**: `ago()`, `between()`, `bin()` are elegant
- **Dynamic fields**: `extend` and `project` make field manipulation easy
- **Multi-step analysis**: Pipelines naturally express complex logic
- **Graph operations**: `make-graph` for relationship mapping

Example—finding process chains:
```
SecurityEvent
| where EventID == 4688
| project TimeGenerated, Process, ParentProcess, Account
| order by TimeGenerated asc
```

### SPL Shines At:
- **Text processing**: rex, regex, and eval for complex parsing
- **Subsearches**: Powerful but resource-intensive
- **Dashboards**: Native integration with Splunk visualizations
- **Field extraction**: Interactive and flexible

Example—complex field extraction:
```
index=proxy
| rex field=url "(?<protocol>https?)://(?<domain>[^/]+)/(?<path>.*)"
| stats count by domain, protocol
```

### SQL Shines At:
- **Joins**: Multiple table correlations are natural
- **Set operations**: UNION, INTERSECT, EXCEPT
- **Precise filtering**: WHERE clause is familiar to everyone
- **Analytics functions**: Window functions for advanced analysis

Example—correlating tables:
```sql
SELECT 
    l.Account,
    l.SourceIP,
    u.Department,
    COUNT(*) as LoginCount
FROM Logins l
INNER JOIN Users u ON l.Account = u.Account
WHERE l.TimeGenerated > NOW() - INTERVAL '1 day'
GROUP BY l.Account, l.SourceIP, u.Department
```

## Common Pitfalls

### KQL Gotchas
- **Case sensitivity**: String comparisons are case-sensitive by default
- **Type conversion**: Need explicit `tostring()`, `toint()` conversions
- **Aggregation scope**: Easy to accidentally aggregate wrong fields

**Fix**: Use `=~` for case-insensitive comparisons, always validate types.

### SPL Gotchas
- **Performance**: Subsearches and joins can be slow at scale
- **Field precedence**: Extracted fields can overwrite indexed fields
- **Time zone confusion**: _time vs. timestamp handling

**Fix**: Use `tstats` for acceleration, explicit field references.

### SQL Gotchas
- **Null handling**: NULL != NULL (use IS NULL)
- **String concatenation**: Differs by database (||, +, CONCAT)
- **Temporal gaps**: Need manual windowing for time-series analysis

**Fix**: Always handle NULL explicitly, use database-specific time functions.

## Performance Considerations

### KQL Performance Tips
```
// Good: Filter early
SecurityEvent
| where TimeGenerated > ago(1h)
| where EventID == 4625

// Bad: Filter late
SecurityEvent
| summarize count() by EventID
| where TimeGenerated > ago(1h)
```

### SPL Performance Tips
```
// Good: Use tstats on accelerated data
| tstats count WHERE index=windows EventCode=4625 by host

// Bad: Stats on raw events
index=windows EventCode=4625 | stats count by host
```

### SQL Performance Tips
```sql
-- Good: Use indexes
CREATE INDEX idx_time_event ON SecurityEvents(TimeGenerated, EventID);

-- Good: Filter before join
SELECT ... FROM (
    SELECT * FROM Events WHERE TimeGenerated > NOW() - INTERVAL '1 hour'
) recent_events
```

## My Practical Recommendations

### Choose KQL when:
- Working in Azure/M365 environment
- Time-series analysis is primary use case
- Need to quickly prototype complex queries
- Team is learning query languages

### Choose SPL when:
- Working in Splunk environment
- Need powerful text processing
- Creating interactive dashboards
- Dealing with unstructured log formats

### Choose SQL when:
- Working with traditional databases
- Need complex multi-table joins
- Team already knows SQL well
- Precise set operations are needed

## Cross-Platform Translation Skills

The best detection engineers can think in terms of logic, not syntax. When translating between languages:

1. **Identify the pattern**: What are we actually detecting?
2. **Map the operations**: Filter → aggregate → filter again
3. **Handle time correctly**: Each language has different time functions
4. **Test edge cases**: NULL handling, empty results, time zones

## Learning Path

If you're new to detection engineering:

1. **Start with SQL**: Most accessible, builds good habits
2. **Add KQL or SPL**: Based on your environment
3. **Learn the other**: Cross-platform skills are valuable
4. **Master one deeply**: Become expert in your primary platform

## Conclusion

There's no "best" query language—each excels in its ecosystem. The key is understanding when to use each language's strengths and avoiding its weaknesses.

As detection engineers, our job is to find threats, not to debate syntax. Master the tools you have, learn enough about others to translate when needed, and focus on the detection logic that catches adversaries.

What's your experience with these query languages? Are there patterns that work better in one than another? I'd love to hear your insights.