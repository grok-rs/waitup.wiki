# Troubleshooting

Common issues and solutions for waitup.

## Quick Diagnostics

```bash
# Test basic connectivity
waitup localhost:80 --timeout 5s

# Enable verbose output
waitup hostname:port --verbose

# Check network basics
ping hostname
telnet hostname port
```

## Connection Issues

### Connection Refused

```
Error: Connection refused (os error 111)
```

**Solutions:**
```bash
# Check if service is running
ss -tulpn | grep :PORT
netstat -tulpn | grep :PORT

# Test DNS resolution
nslookup hostname
dig hostname

# Try IP directly
waitup 192.168.1.100:8080

# Check firewall
sudo iptables -L
sudo ufw status
```

### Connection Timeout

```
Error: Connection timed out (os error 110)
```

**Solutions:**
```bash
# Increase timeout
waitup hostname:8080 --connection-timeout 30s --timeout 120s

# Check latency
ping hostname
traceroute hostname

# Use verbose mode
waitup hostname:8080 --verbose
```

### DNS Resolution Failed

```
Error: Name resolution failed
```

**Solutions:**
```bash
# Test DNS
nslookup hostname
dig hostname

# Use IP address
waitup 192.168.1.100:8080

# Check /etc/hosts
cat /etc/hosts | grep hostname

# For local services
waitup localhost:8080
```

## HTTP/HTTPS Issues

### Wrong Status Code

```
Error: HTTP status 404 (expected 200)
```

**Solutions:**
```bash
# Test with curl
curl -I https://api.example.com/health

# Adjust expected status
waitup https://api.example.com/health --expect-status 204

# Add required headers
waitup https://api.example.com/health \
  --header "Authorization:Bearer token"
```

### SSL Certificate Error

```
Error: certificate verify failed
```

**Solutions:**
```bash
# Check certificate
openssl s_client -connect api.example.com:443

# Update CA certificates
sudo apt install ca-certificates

# For development only (not production)
waitup http://api.example.com/health  # Use HTTP instead
```

## Timeout Issues

### Operation Timed Out

```
Error: Timeout after 30s
```

**Solutions:**
```bash
# Increase overall timeout
waitup service:8080 --timeout 5m

# Adjust intervals
waitup service:8080 --interval 5s --max-interval 30s

# Limit retries
waitup service:8080 --retry-limit 10
```

## Docker Issues

### Container Cannot Reach Service

**Solutions:**
```bash
# Ensure same network
docker network ls
docker inspect <container-name> | grep NetworkMode

# Use service name (not localhost)
waitup postgres:5432  # Correct
waitup localhost:5432 # Wrong (unless host network)

# Check Docker DNS
docker exec <container> nslookup postgres
```

### Init Container Fails

**Solutions:**
```bash
# Check logs
kubectl logs <pod-name> -c wait-for-deps

# Increase timeout
kubectl edit deployment <name>
# Change --timeout value in init container args

# Verify service exists
kubectl get svc
kubectl get endpoints
```

## Kubernetes Issues

### Init Container Timeout

**Solutions:**
```yaml
initContainers:
- name: wait-deps
  image: ghcr.io/grok-rs/waitup:alpine
  command: ["waitup"]
  args:
    - "postgres:5432"
    - "--timeout"
    - "300s"  # Increase this
    - "--verbose"  # Add for debugging
```

### Service Not Found

**Solutions:**
```bash
# Check service exists
kubectl get svc

# Verify service endpoints
kubectl get endpoints postgres

# Test DNS from pod
kubectl run debug --image=alpine --rm -it -- sh
nslookup postgres

# Use FQDN for cross-namespace
waitup postgres.database-ns.svc.cluster.local:5432
```

### Network Policy Blocking

**Solutions:**
```bash
# Check network policies
kubectl get networkpolicies

# Test connectivity from pod
kubectl exec -it <pod-name> -- waitup postgres:5432 --verbose

# Temporary: remove network policy for testing
kubectl delete networkpolicy <policy-name>
```

## Performance Issues

### Slow Startup

**Solutions:**
```bash
# Use Alpine image
image: ghcr.io/grok-rs/waitup:alpine

# Cache image
imagePullPolicy: IfNotPresent

# Reduce polling interval
waitup service:8080 --interval 500ms
```

### High CPU Usage

**Solutions:**
```bash
# Increase interval
waitup service:8080 --interval 5s

# Limit retries
waitup service:8080 --retry-limit 20

# Check for network issues
waitup service:8080 --verbose
```

## Configuration Issues

### Environment Variables Not Working

**Solutions:**
```bash
# Verify environment variables are set
env | grep WAITUP

# Check variable names
export WAITUP_TIMEOUT=60s  # Correct
export TIMEOUT=60s         # Wrong

# Command-line overrides environment
waitup service:8080 --timeout 30s  # Overrides WAITUP_TIMEOUT
```

### Invalid Target Format

**Solutions:**
```bash
# Correct formats
waitup hostname:port
waitup http://hostname:port
waitup https://hostname/path

# Common mistakes
waitup hostname          # Missing port
waitup :8080             # Missing hostname
waitup http:hostname     # Wrong separator
```

## Debugging Techniques

### Enable Verbose Logging

```bash
# waitup verbose mode
waitup service:8080 --verbose

# Rust logging (for development)
RUST_LOG=waitup=debug waitup service:8080
RUST_LOG=waitup=trace waitup service:8080
```

### Network Debugging

```bash
# TCP dump
sudo tcpdump -i any -n port 8080

# strace system calls
strace waitup service:8080

# Monitor connections
watch -n 1 'ss -tan | grep 8080'
```

### Docker Debugging

```bash
# Check container networking
docker exec <container> waitup service:8080 --verbose

# Inspect network
docker network inspect <network-name>

# View container logs
docker logs <container-name>
```

### Kubernetes Debugging

```bash
# Check pod status
kubectl describe pod <pod-name>

# View events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check init container logs
kubectl logs <pod-name> -c wait-for-deps

# Debug connectivity
kubectl run debug --image=ghcr.io/grok-rs/waitup:alpine --rm -it -- sh
waitup postgres:5432 --verbose
```

## Error Messages Reference

| Error Message | Cause | Solution |
|--------------|-------|----------|
| Connection refused | Service not running | Start service, check firewall |
| Connection timeout | Network issue, slow service | Increase timeout, check network |
| DNS resolution failed | Invalid hostname | Check DNS, use IP address |
| HTTP status XXX | Wrong status code | Use `--expect-status` |
| Certificate error | Invalid SSL cert | Update CA certs, check certificate |
| Operation timed out | Service too slow | Increase `--timeout` |
| Invalid target | Wrong format | Use `hostname:port` or URL format |

## Getting Help

If issues persist:

1. Run with `--verbose` and collect output
2. Check [GitHub Issues](https://github.com/grok-rs/waitup/issues)
3. Include:
   - waitup version (`waitup --version`)
   - Command used
   - Full error message
   - Network environment (Docker/K8s/bare metal)
