# Alerting and Integrations

This guide covers the alerting and notification framework in Sentinel Log AI.

## Overview

The alerting module provides a flexible, extensible notification system for delivering alerts when novel log events are detected. It supports multiple notification channels with configurable routing rules.

## Components

### Alert Events

`AlertEvent` represents a single alertable event:

```python
from sentinel_ml.alerting import AlertEvent, AlertPriority
from datetime import datetime, timezone

event = AlertEvent(
    message="Database connection timeout",
    priority=AlertPriority.HIGH,
    source="mysql-connector",
    tags=["database", "timeout"],
    metadata={"host": "db-primary", "timeout_ms": 30000},
    novelty_score=0.85,
)
```

### Priority Levels

Priority is automatically derived from novelty scores:

| Priority | Score Range | Use Case |
|----------|-------------|----------|
| `CRITICAL` | >= 0.9 | Immediate action required |
| `HIGH` | >= 0.7 | Urgent attention needed |
| `MEDIUM` | >= 0.5 | Should be investigated |
| `LOW` | >= 0.3 | Informational anomaly |
| `INFO` | < 0.3 | Normal variations |

```python
# Automatic priority from score
priority = AlertPriority.from_score(0.85)  # Returns HIGH
```

## Notifiers

### Slack Notifier

Sends alerts to Slack via incoming webhooks:

```python
from sentinel_ml.alerting import SlackConfig, SlackNotifier, NotifierConfig

config = NotifierConfig(
    name="slack-alerts",
    enabled=True,
    max_retries=3,
)

slack_config = SlackConfig(
    webhook_url="https://hooks.slack.com/services/T.../B.../...",
    channel="#alerts",
    username="Sentinel AI",
    icon_emoji=":robot_face:",
    mention_users=["U12345"],  # Mention on CRITICAL
    mention_groups=["S67890"],
)

notifier = SlackNotifier(config, slack_config)
result = await notifier.send(event)
```

Features:
- Color-coded messages by priority
- User/group mentions for critical alerts
- Metadata field attachments

### Email Notifier

Sends alerts via SMTP:

```python
from sentinel_ml.alerting import EmailConfig, EmailNotifier, NotifierConfig

config = NotifierConfig(name="email-alerts")

email_config = EmailConfig(
    smtp_host="smtp.company.com",
    smtp_port=587,
    use_tls=True,
    username="alerts@company.com",
    password="secure-password",
    from_address="sentinel-ai@company.com",
    to_addresses=["oncall@company.com", "team@company.com"],
    cc_addresses=["archive@company.com"],
    subject_prefix="[SENTINEL]",
)

notifier = EmailNotifier(config, email_config)
```

Features:
- HTML and plain text bodies
- X-Priority headers for mail client integration
- TLS/SSL encryption support

### Webhook Notifier

Sends alerts to generic HTTP endpoints:

```python
from sentinel_ml.alerting import WebhookConfig, WebhookNotifier, NotifierConfig

config = NotifierConfig(name="pagerduty")

webhook_config = WebhookConfig(
    url="https://events.pagerduty.com/v2/enqueue",
    method="POST",
    auth_type="bearer",
    auth_token="your-api-token",
    headers={"Content-Type": "application/json"},
    payload_template={
        "routing_key": "your-routing-key",
        "event_action": "trigger",
        "payload": {
            "summary": "{{message}}",
            "severity": "{{priority}}",
            "source": "{{source}}",
        },
    },
)

notifier = WebhookNotifier(config, webhook_config)
```

Features:
- Multiple HTTP methods (POST, PUT, PATCH)
- Authentication types: bearer, basic, api_key
- Payload templating with event variables

### GitHub Issue Creator

Automatically creates GitHub issues for alerts:

```python
from sentinel_ml.alerting import GitHubConfig, GitHubIssueCreator, NotifierConfig

config = NotifierConfig(name="github-issues")

github_config = GitHubConfig(
    owner="your-org",
    repo="your-repo",
    token="ghp_...",
    labels=["alert", "auto-generated"],
    assignees=["oncall-engineer"],
    deduplicate=True,  # Prevent duplicate issues
)

notifier = GitHubIssueCreator(config, github_config)
```

Features:
- Markdown-formatted issue bodies
- Automatic labeling by priority
- Deduplication to prevent duplicates

## Watch Daemon

Continuously monitors log files for novel events:

```python
from pathlib import Path
from sentinel_ml.alerting import WatchConfig, WatchDaemon

def novelty_detector(line: str) -> float:
    # Your ML-based novelty detection
    return model.predict(line)

config = WatchConfig(
    watch_paths=[Path("/var/log/app")],
    file_patterns=["*.log", "*.jsonl"],
    poll_interval_seconds=5.0,
    novelty_threshold=0.7,
    max_lines_per_poll=1000,
)

daemon = WatchDaemon(
    config=config,
    notifiers=[slack_notifier, email_notifier],
    novelty_detector=novelty_detector,
)

# Start monitoring
daemon.start()

# Get status
status = daemon.get_status()
print(f"State: {status['state']}")
print(f"Lines processed: {status['stats']['lines_processed']}")

# Stop when done
daemon.stop()
```

## Alert Router

Routes alerts to different notifiers based on rules:

```python
from sentinel_ml.alerting import (
    AlertRouter,
    RoutingConfig,
    RoutingRule,
    AlertPriority,
)

router = AlertRouter()

# Register notifiers
router.register_notifier("slack", slack_notifier)
router.register_notifier("email", email_notifier)
router.register_notifier("pagerduty", webhook_notifier)
router.register_notifier("github", github_notifier)

# Add routing rules
router.add_rule(RoutingRule(
    name="critical-to-pagerduty",
    priority=AlertPriority.CRITICAL,
    notifier_names=["pagerduty", "slack"],
    stop_on_match=True,  # Don't continue to other rules
))

router.add_rule(RoutingRule(
    name="database-issues",
    tags=["database"],
    min_priority=AlertPriority.MEDIUM,
    notifier_names=["slack", "github"],
))

router.add_rule(RoutingRule(
    name="security-alerts",
    source_pattern=r"auth|security|firewall",
    notifier_names=["email", "slack"],
))

# Configure fallback for unmatched events
config = RoutingConfig(
    fallback_notifiers=["slack"],
)
router.configure(config)

# Route events
results = await router.route(event)
```

### Routing Rule Options

| Option | Description |
|--------|-------------|
| `priority` | Exact priority match |
| `min_priority` | Minimum priority threshold |
| `tags` | Match if event has any of these tags |
| `source_pattern` | Regex pattern for source field |
| `metadata_filters` | Key-value filters on metadata |
| `enabled` | Enable/disable rule |
| `stop_on_match` | Stop evaluating further rules |

## Health Check

Monitor the health of the alerting system:

```python
from sentinel_ml.alerting import HealthConfig, HealthCheck

config = HealthConfig(
    host="0.0.0.0",
    port=8080,
    include_details=True,
)

health = HealthCheck(
    config=config,
    watch_daemon=daemon,
    notifiers=[slack_notifier, email_notifier],
)

# Start health server
health.start()

# Access endpoints:
# GET /health - Full health status
# GET /ready  - Readiness probe
# GET /live   - Liveness probe
```

### Health Response Example

```json
{
    "status": "healthy",
    "timestamp": "2024-01-15T10:30:00Z",
    "uptime_seconds": 3600,
    "components": {
        "watch_daemon": {
            "status": "healthy",
            "state": "running",
            "stats": {
                "lines_processed": 50000,
                "novel_count": 42,
                "alerts_sent": 38
            }
        },
        "notifiers": {
            "status": "healthy",
            "notifiers": {
                "slack": {"status": "healthy", "enabled": true},
                "email": {"status": "healthy", "enabled": true}
            }
        }
    }
}
```

## Design Patterns

The alerting module uses several design patterns:

1. **Template Method**: `BaseNotifier` defines the algorithm skeleton, subclasses implement `_send_impl()`
2. **Strategy**: Notifiers are interchangeable strategies for alert delivery
3. **Factory**: `NotifierFactory` creates notifiers from configuration
4. **Observer**: Watch daemon notifies registered notifiers
5. **Chain of Responsibility**: Router chains rules together

## Best Practices

### Configuration

1. Set appropriate retry counts based on notifier reliability
2. Use reasonable timeouts to prevent blocking
3. Enable health checks in production

### Routing

1. Order rules from most specific to least specific
2. Use `stop_on_match` for critical alerts to prevent noise
3. Always configure fallback notifiers

### Monitoring

1. Run health checks and integrate with your monitoring stack
2. Track routing statistics for debugging
3. Log all alert delivery attempts

## Troubleshooting

### Common Issues

**Alerts not sending**
- Check notifier is enabled
- Verify configuration (URLs, tokens)
- Check health endpoint for status

**Too many alerts**
- Adjust novelty threshold
- Add routing rules to filter low-priority events
- Enable deduplication

**Missing alerts**
- Check routing rules are not too restrictive
- Verify fallback notifiers are configured
- Check watch daemon is running

### Debug Logging

Enable debug logging for troubleshooting:

```python
import structlog
structlog.configure(
    wrapper_class=structlog.make_filtering_bound_logger(logging.DEBUG),
)
```
