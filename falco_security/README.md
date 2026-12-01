# Falco Security Monitoring Dashboard

This repository contains a JSON file for a comprehensive Falco Security monitoring dashboard on OpenObserve. By importing this dashboard, you gain immediate visibility into critical insights, helping you monitor and protect Kubernetes clusters against runtime threats.

## Connect collector logs

The dashboard reads the `default` logs stream and filters on `k8s_namespace_name = 'falco'`. Open a recent Falco event in Logs. If it already has `body_output` and `body_rule` columns, import the dashboard directly.

If `body` contains a JSON string, add the [Falco body parser](./parse_falco_body.vrl) to the stream's real-time pipeline:

1. Create a VRL function named `parse_falco_body` with the contents of the linked file.
2. In the pipeline for the `default` logs stream, insert the function before the `default` output stream and enable **After Flatten** so it can read `k8s_namespace_name`. If no pipeline exists, create one with `default` as both source and destination.
3. Save the pipeline. After another Falco alert arrives, run the query below. The rule and output columns should contain the decoded values for that event.

```sql
SELECT body_rule, body_output
FROM "default"
WHERE k8s_namespace_name = 'falco' AND body_output IS NOT NULL
ORDER BY _timestamp DESC LIMIT 5
```

The function keeps the original body and adds fields to newly ingested events. For example, Falco's `output_fields["proc.name"]` becomes `body_output_fields_proc_name`. Existing columns take precedence. Other namespaces and plain-text messages pass through.

## Dashboard Features
The JSON file includes panels covering various essential metrics, such as:

- Threat Detection and Severity Levels
- Kubernetes Cluster Insights
- User Activity Analysis
- Network Activity Monitoring
- Container and Application Security
- Falco Rule Monitoring
- Resource Access Trends
- System Calls and Process Monitoring
- Policy Compliance Metrics
- Event Timeline View

![falco](./screenshots/falco_dashboard.gif)
