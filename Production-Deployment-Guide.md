# PATAS Production Deployment Guide

This guide covers production deployment, configuration, monitoring, and maintenance for PATAS.

---

## Pre-Deployment Checklist

### Requirements

- [ ] Database (PostgreSQL 12+ or SQLite for development)
- [ ] Python 3.10+ environment
- [ ] API keys (if using OpenAI/cloud models)
- [ ] Network access to database and external APIs
- [ ] Monitoring setup (Prometheus/Grafana recommended)
- [ ] Backup strategy for database

### Configuration

- [ ] Review `config.example.yaml` and create production config
- [ ] Set environment variables for sensitive data
- [ ] Configure database connection string
- [ ] Set up API keys (if using cloud models)
- [ ] Configure logging level and output
- [ ] Set up monitoring endpoints

---

## Installation

### Option 1: Docker (Recommended)

**Dockerfile:**
```dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install dependencies
COPY pyproject.toml poetry.lock ./
RUN pip install poetry && \
    poetry config virtualenvs.create false && \
    poetry install --no-dev

# Copy application
COPY . .

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app.api.run:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Build and run:**
```bash
docker build -t patas:latest .
docker run -d \
  -p 8000:8000 \
  -e DATABASE_URL=postgresql://user:pass@host:5432/patas \
  -e OPENAI_API_KEY=your-key \
  patas:latest
```

### Option 2: Direct Installation

**Install dependencies:**
```bash
poetry install
# or
pip install -e .
```

**Run application:**
```bash
patas-api
# or
uvicorn app.api.run:app --host 0.0.0.0 --port 8000
```

### Option 3: Kubernetes

**See [Scaling Guide](https://github.com/kiku-jw/PATAS/wiki/Scaling-Guide) for Kubernetes deployment examples.**

---

## Production Configuration

### Database Setup

**PostgreSQL configuration:**
```yaml
database:
  url: postgresql://user:password@host:5432/patas
  pool_size: 20
  max_overflow: 20
  pool_timeout: 30
  echo: false  # Disable SQL logging in production
```

**Initialization:**
```bash
# Initialize database schema
patas init-db
# or via API
curl -X POST http://localhost:8000/api/v1/init-db
```

**Migrations:**
```bash
# Run migrations
poetry run python scripts/migrate_add_evaluation_metrics.py
```

### Security Configuration

**API keys:**
```yaml
api_keys: "key1:namespace1,key2:namespace2"
default_rate_limit: 100  # Requests per minute
```

**Environment variables:**
```bash
export DATABASE_URL=postgresql://user:pass@host:5432/patas
export OPENAI_API_KEY=your-key-here
export PRIVACY_MODE=STRICT  # For on-premise
```

**SSL/TLS:**
- Use HTTPS in production (nginx reverse proxy recommended)
- Configure SSL certificates (Let's Encrypt, etc.)
- Enable API key authentication

### Monitoring Configuration

**Prometheus metrics:**
```yaml
monitoring:
  metrics:
    enabled: true
    endpoint: "/metrics"
    port: 8000
```

**Health checks:**
- Endpoint: `/api/v1/health`
- Configure in load balancer/kubernetes
- Check interval: 30 seconds

**Logging:**
```yaml
logging:
  level: INFO  # Use WARNING in production for less noise
  file: "/var/log/patas/patas.log"
  rotation_size: 10485760  # 10MB
  backup_count: 5
```

---

## Deployment Strategies

### Blue-Green Deployment

**Strategy:**
1. Deploy new version to "green" environment
2. Run health checks and smoke tests
3. Switch traffic from "blue" to "green"
4. Keep "blue" as backup for rollback

**Implementation:**
- Use load balancer to route traffic
- Deploy new version alongside old version
- Switch traffic gradually (canary deployment)

### Rolling Deployment

**Strategy:**
1. Deploy new version to subset of instances
2. Verify health and metrics
3. Gradually roll out to all instances
4. Roll back if issues detected

**Kubernetes:**
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

### Zero-Downtime Deployment

**Requirements:**
- Stateless API (no session state)
- Database migrations are backward compatible
- Health checks configured
- Load balancer with health checks

**Process:**
1. Deploy new version alongside old version
2. Run database migrations (if needed)
3. Gradually shift traffic to new version
4. Monitor metrics and errors
5. Complete rollout or rollback if issues

---

## Database Management

### Backups

**PostgreSQL backup:**
```bash
# Daily backup
pg_dump -h host -U user -d patas > backup_$(date +%Y%m%d).sql

# Automated backup script
#!/bin/bash
BACKUP_DIR="/backups/patas"
DATE=$(date +%Y%m%d)
pg_dump -h host -U user -d patas | gzip > "$BACKUP_DIR/patas_$DATE.sql.gz"
# Keep last 30 days
find "$BACKUP_DIR" -name "patas_*.sql.gz" -mtime +30 -delete
```

**Backup schedule:**
- Daily full backups
- Keep last 30 days
- Test restore procedure monthly

### Archiving

**Archive old messages:**
```sql
-- Create archive table
CREATE TABLE messages_archive (LIKE messages INCLUDING ALL);

-- Archive messages older than 90 days
INSERT INTO messages_archive
SELECT * FROM messages
WHERE created_at < NOW() - INTERVAL '90 days';

-- Delete archived messages
DELETE FROM messages
WHERE created_at < NOW() - INTERVAL '90 days';
```

**Automated archiving:**
```bash
# Run weekly via cron
0 2 * * 0 /path/to/archive_old_messages.sh
```

### Maintenance

**Vacuum and analyze:**
```sql
-- Regular maintenance
VACUUM ANALYZE messages;
VACUUM ANALYZE patterns;
VACUUM ANALYZE rules;
VACUUM ANALYZE rule_evaluations;
```

**Index maintenance:**
- Monitor index usage
- Remove unused indexes
- Add indexes for slow queries

---

## Monitoring and Alerting

### Key Metrics to Monitor

**System health:**
- API latency (P95 < 500ms)
- Error rate (< 1%)
- System uptime (> 99.9%)
- Database connection pool usage

**Business metrics:**
- Patterns discovered per day
- Rules active count
- Average rule precision
- False positive rate

**Resource metrics:**
- CPU usage (< 70%)
- Memory usage (< 80%)
- Database connections (< 80% of pool)
- Disk usage (< 80%)

### Alerting Rules

**Prometheus alerting:**
```yaml
groups:
  - name: patas_alerts
    rules:
      - alert: HighAPILatency
        expr: histogram_quantile(0.95, rate(patas_api_latency_seconds_bucket[5m])) > 1
        for: 5m
        annotations:
          summary: "High API latency detected"
      
      - alert: HighErrorRate
        expr: rate(patas_api_errors_total[5m]) > 0.01
        for: 5m
        annotations:
          summary: "High error rate detected"
      
      - alert: LowRulePrecision
        expr: avg(patas_rules_precision) < 0.90
        for: 1h
        annotations:
          summary: "Average rule precision below threshold"
```

### Grafana Dashboards

**Import dashboard:**
- Use provided `grafana-dashboard.json`
- Import into Grafana
- Customize based on your needs

**Key dashboards:**
- System performance (latency, throughput, errors)
- Business metrics (patterns, rules, precision)
- Resource usage (CPU, memory, database)

---

## Maintenance Procedures

### Regular Maintenance

**Daily:**
- Review error logs
- Check system metrics
- Monitor rule evaluations

**Weekly:**
- Run pattern mining on new data
- Review deprecated rules
- Check database size and archiving needs

**Monthly:**
- Review and optimize thresholds
- Analyze performance trends
- Test backup restore procedure
- Review and update documentation

### Upgrading PATAS

**Process:**
1. Review release notes and breaking changes
2. Test upgrade in staging environment
3. Backup database
4. Run database migrations
5. Deploy new version (blue-green or rolling)
6. Verify health and metrics
7. Monitor for issues

**Rollback plan:**
- Keep previous version available
- Database migrations should be reversible
- Have rollback procedure documented

### Troubleshooting

**Common issues:**
- **High latency**: Check database performance, increase resources
- **High error rate**: Check logs, verify external services
- **Low pattern discovery**: Adjust thresholds, check data quality
- **Database connection issues**: Check pool size, network connectivity

**Debug mode:**
```yaml
logging:
  level: DEBUG  # Enable for troubleshooting
```

---

## Security Best Practices

### API Security

- Use HTTPS in production
- Enable API key authentication
- Implement rate limiting
- Validate all inputs
- Sanitize SQL queries (automatic in PATAS)

### Data Security

- Encrypt database connections (SSL/TLS)
- Use strong database passwords
- Enable PII redaction in STRICT mode
- Regular security audits
- Keep dependencies updated

### Access Control

- Limit database access to PATAS instances only
- Use read-only database users for monitoring
- Rotate API keys regularly
- Use secrets management (Vault, AWS Secrets Manager, etc.)

---

## Performance Tuning

### Database Tuning

**PostgreSQL configuration:**
```conf
shared_buffers = 4GB
effective_cache_size = 12GB
maintenance_work_mem = 1GB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 20MB
min_wal_size = 1GB
max_wal_size = 4GB
```

### Application Tuning

**Connection pooling:**
```yaml
database:
  pool_size: 20  # Adjust based on load
  max_overflow: 20
```

**Caching:**
```yaml
embedding_cache:
  max_size: 100000
  ttl_seconds: 86400
```

**See [Performance Guide](https://github.com/kiku-jw/PATAS/wiki/Performance-Guide) for detailed tuning.**

---

## Disaster Recovery

### Backup Strategy

- Daily database backups
- Test restore procedure monthly
- Keep backups off-site
- Document recovery procedures

### Recovery Procedures

**Database recovery:**
```bash
# Restore from backup
psql -h host -U user -d patas < backup.sql
```

**Application recovery:**
- Redeploy from version control
- Restore configuration
- Verify health and metrics

### RTO/RPO Targets

- **RTO (Recovery Time Objective)**: < 4 hours
- **RPO (Recovery Point Objective)**: < 24 hours (daily backups)

---

## Additional Resources

- **[Scaling Guide](https://github.com/kiku-jw/PATAS/wiki/Scaling-Guide)** - Horizontal scaling
- **[Performance Guide](https://github.com/kiku-jw/PATAS/wiki/Performance-Guide)** - Performance optimization
- **[Monitoring Guide](https://github.com/kiku-jw/PATAS/wiki/Monitoring)** - Monitoring setup
- **[FAQ](https://github.com/kiku-jw/PATAS/wiki/FAQ)** - Frequently asked questions

For deployment questions or issues, please open an issue on [GitHub](https://github.com/kiku-jw/PATAS/issues).

