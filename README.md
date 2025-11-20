# Redis Sentinel Docker Setup

A production-ready Redis Sentinel setup with high availability, automatic failover, and support for both Docker and localhost connections.

## 📋 Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Connecting to Redis](#connecting-to-redis)
- [Usage Examples](#usage-examples)
- [Management Commands](#management-commands)
- [Testing & Troubleshooting](#testing--troubleshooting)
- [Production Considerations](#production-considerations)

## ✨ Features

- **High Availability**: 1 master + 2 slaves with automatic failover
- **Sentinel Monitoring**: 3 Sentinel instances with quorum of 2
- **Dual Access**: Connect from both Docker containers and localhost
- **Persistent Data**: Data persistence with Docker volumes
- **Security**: Password authentication on all instances
- **Docker Networking**: Optimized bridge network configuration

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│              redis-network (bridge)                     │
│                                                         │
│  ┌─────────────┐      ┌──────────────┐                 │
│  │redis-master │◄─────┤redis-slave-1 │                 │
│  │   :6479     │      │    :6479     │                 │
│  └──────▲──────┘      └──────────────┘                 │
│         │             ┌──────────────┐                 │
│         └─────────────┤redis-slave-2 │                 │
│                       │    :6479     │                 │
│                       └──────────────┘                 │
│                                                         │
│  ┌────────────────┐  ┌────────────────┐                │
│  │redis-sentinel-1│  │redis-sentinel-2│                │
│  │    :26479      │  │    :26479      │                │
│  └────────────────┘  └────────────────┘                │
│  ┌────────────────┐                                    │
│  │redis-sentinel-3│                                    │
│  │    :26479      │                                    │
│  └────────────────┘                                    │
└─────────────────────────────────────────────────────────┘
                        ▼
              Exposed to localhost
```

### Port Mapping

| Service          | Container Port | Host Port | Localhost Access     |
|-----------------|----------------|-----------|---------------------|
| redis-master    | 6479          | 6479      | `localhost:6479`    |
| redis-slave-1   | 6479          | 6480      | `localhost:6480`    |
| redis-slave-2   | 6479          | 6481      | `localhost:6481`    |
| redis-sentinel-1| 26479         | 26479     | `localhost:26479`   |
| redis-sentinel-2| 26479         | 26480     | `localhost:26480`   |
| redis-sentinel-3| 26479         | 26481     | `localhost:26481`   |

## 🚀 Quick Start

### Prerequisites

- Docker installed (20.10+)
- Docker Compose installed (2.0+)
- `redis-cli` (optional, for testing)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/benjaballah/redis-sentinel-docker.git
   cd redis-sentinel-docker
   ```

2. **Start the cluster**
   ```bash
   docker-compose up -d
   ```

3. **Verify the setup**
   ```bash
   # Check all containers are running
   docker-compose ps
   
   # Test sentinel connection
   redis-cli -h localhost -p 26479 -a yourmastersecretpassword SENTINEL masters
   
   # Get master address
   redis-cli -h localhost -p 26479 -a yourmastersecretpassword SENTINEL get-master-addr-by-name mymaster
   ```

   Expected output:
   ```
   1) "127.0.0.1"
   2) "6479"
   ```

### First Time Setup (Important!)

After configuration changes, clean sentinel data:

```bash
# Stop containers
docker-compose down

# Remove sentinel cached data
rm -rf sentinel-data-1/* sentinel-data-2/* sentinel-data-3/*

# Start fresh
docker-compose up -d
```

## ⚙️ Configuration

### Key Configuration Features

**Sentinel Configuration** (`sentinel-*.conf`):
- `sentinel announce-ip 127.0.0.1` - Announces localhost for external connections
- `sentinel announce-port` - Announces mapped host port
- `sentinel monitor mymaster 127.0.0.1 6479 2` - Monitors master with quorum of 2
- `sentinel resolve-hostnames yes` - Enables DNS resolution

**Redis Master** (`redis-master.conf`):
- `replica-announce-ip 127.0.0.1` - Announces localhost IP
- `replica-announce-port 6479` - Announces host port
- `bind 0.0.0.0` - Accepts connections from all interfaces
- `protected-mode no` - Allows external connections (use with authentication)

**Redis Slaves** (`redis-slave-*.conf`):
- `slaveof redis-master 6479` - Uses container name for replication
- `slave-read-only yes` - Prevents writes to slaves

### Security Settings

**Default password**: `yourmastersecretpassword`

⚠️ **Change this before production!** Update in all configuration files:
- `redis-master.conf`: `requirepass` and `masterauth`
- `redis-slave-*.conf`: `requirepass` and `masterauth`
- `sentinel-*.conf`: `requirepass`, `sentinel auth-pass`, and `sentinel sentinel-pass`

## 🔌 Connecting to Redis

### From Localhost (Application Running Outside Docker)

#### Using Sentinel (Recommended - Auto Failover)

**Python (redis-py)**:
```python
from redis.sentinel import Sentinel

sentinel = Sentinel(
    [
        ('localhost', 26479),
        ('localhost', 26480),
        ('localhost', 26481)
    ],
    sentinel_kwargs={'password': 'yourmastersecretpassword'},
    password='yourmastersecretpassword'
)

# Get master for writes
master = sentinel.master_for('mymaster', socket_timeout=0.1)
master.set('key', 'value')

# Get slave for reads
slave = sentinel.slave_for('mymaster', socket_timeout=0.1)
value = slave.get('key')
```

**Node.js (ioredis)**:
```javascript
const Redis = require('ioredis');

const sentinel = new Redis({
    sentinels: [
        { host: 'localhost', port: 26479 },
        { host: 'localhost', port: 26480 },
        { host: 'localhost', port: 26481 }
    ],
    name: 'mymaster',
    password: 'yourmastersecretpassword',
    sentinelPassword: 'yourmastersecretpassword'
});

await sentinel.set('key', 'value');
const value = await sentinel.get('key');
```

**PHP/Laravel (Predis)**:
```php
use Predis\Client;

$client = new Client([
    'tcp://localhost:26479',
    'tcp://localhost:26480',
    'tcp://localhost:26481'
], [
    'replication' => 'sentinel',
    'service' => 'mymaster',
    'parameters' => [
        'password' => 'yourmastersecretpassword',
    ],
]);

$client->set('key', 'value');
echo $client->get('key');
```

**Go (go-redis)**:
```go
import (
    "github.com/go-redis/redis/v8"
)

rdb := redis.NewFailoverClient(&redis.FailoverOptions{
    MasterName:    "mymaster",
    SentinelAddrs: []string{
        "localhost:26479",
        "localhost:26480", 
        "localhost:26481",
    },
    Password: "yourmastersecretpassword",
    SentinelPassword: "yourmastersecretpassword",
})
```

#### Direct Connection (Not Recommended - No Failover)

```bash
# Connect to master
redis-cli -h localhost -p 6479 -a yourmastersecretpassword

# Connect to slave-1 (read-only)
redis-cli -h localhost -p 6480 -a yourmastersecretpassword

# Connect to slave-2 (read-only)
redis-cli -h localhost -p 6481 -a yourmastersecretpassword
```

### From Inside Docker Network

When your application runs in the same Docker network:

**Option 1: Use Container Names**
```python
sentinel = Sentinel([
    ('redis-sentinel-1', 26479),
    ('redis-sentinel-2', 26479),
    ('redis-sentinel-3', 26479)
])
```

**Option 2: Use Host Machine (Works from both Docker and localhost)**
```python
sentinel = Sentinel([
    ('host.docker.internal', 26479),
    ('host.docker.internal', 26480),
    ('host.docker.internal', 26481)
])
```

### Laravel Configuration

**`.env` file**:
```env
REDIS_CLIENT=phpredis
REDIS_HOST=localhost
REDIS_PASSWORD=yourmastersecretpassword
REDIS_PORT=6479
REDIS_DB=0

# Sentinel configuration
REDIS_SENTINELS=localhost:26479,localhost:26480,localhost:26481
REDIS_SENTINEL_SERVICE=mymaster
```

**`config/database.php`**:
```php
'redis' => [
    'client' => env('REDIS_CLIENT', 'phpredis'),

    'default' => [
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_DB', '0'),
    ],

    'sentinel' => [
        [
            'host' => 'localhost',
            'port' => 26479,
            'password' => 'yourmastersecretpassword',
        ],
        [
            'host' => 'localhost',
            'port' => 26480,
            'password' => 'yourmastersecretpassword',
        ],
        [
            'host' => 'localhost',
            'port' => 26481,
            'password' => 'yourmastersecretpassword',
        ],
    ],
    
    'options' => [
        'replication' => 'sentinel',
        'service' => 'mymaster',
        'parameters' => [
            'password' => 'yourmastersecretpassword',
        ],
    ],
],
```

## 📚 Usage Examples

### Basic Operations

```bash
# Set a key on master
redis-cli -h localhost -p 6479 -a yourmastersecretpassword SET mykey "Hello World"

# Read from slave
redis-cli -h localhost -p 6480 -a yourmastersecretpassword GET mykey

# Select database
redis-cli -h localhost -p 6479 -a yourmastersecretpassword SELECT 1

# List all keys
redis-cli -h localhost -p 6479 -a yourmastersecretpassword KEYS '*'
```

### Working with Data Types

```bash
# Strings
SET user:1:name "John Doe"
GET user:1:name

# Hashes
HSET user:1 name "John" age 30 email "john@example.com"
HGETALL user:1

# Lists
LPUSH queue:tasks "task1" "task2" "task3"
LRANGE queue:tasks 0 -1

# Sets
SADD tags:post:1 "redis" "docker" "sentinel"
SMEMBERS tags:post:1

# Sorted Sets
ZADD leaderboard 100 "player1" 200 "player2" 150 "player3"
ZRANGE leaderboard 0 -1 WITHSCORES
```

## 🛠️ Management Commands

### Container Management

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# Restart a specific service
docker-compose restart redis-master

# View logs
docker-compose logs -f

# View logs for specific service
docker-compose logs -f redis-sentinel-1

# Check container status
docker-compose ps
```

### Accessing Containers

```bash
# Access Redis Master CLI
docker exec -it redis-master redis-cli -p 6479 -a yourmastersecretpassword

# Access Redis Slave CLI
docker exec -it redis-slave-1 redis-cli -p 6479 -a yourmastersecretpassword

# Access Sentinel CLI
docker exec -it redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword

# Access container shell
docker exec -it redis-master /bin/bash
```

### Sentinel Commands

```bash
# Get all monitored masters
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL masters

# Get master address
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL get-master-addr-by-name mymaster

# Get slaves information
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL slaves mymaster

# Get other sentinels
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL sentinels mymaster

# Check master status
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL master mymaster

# Force a failover (for testing)
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL failover mymaster
```

### Monitoring & Health Checks

```bash
# Check Redis info
docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword INFO replication

# Check sentinel info
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword INFO sentinel

# Ping test
docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword PING

# Monitor real-time commands
docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword MONITOR

# Get client list
docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword CLIENT LIST
```

### Network Inspection

```bash
# Get IP addresses of all containers
docker inspect -f '{{.Name}}: {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(docker ps -q)

# Inspect specific network
docker network inspect redis-sentinel-docker_redis-network

# Test connectivity between containers
docker exec redis-sentinel-1 ping -c 3 redis-master
```

## 🧪 Testing & Troubleshooting

### Testing High Availability

**1. Test Automatic Failover:**
```bash
# Stop the current master
docker stop redis-master

# Wait 5-10 seconds, then check new master
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL get-master-addr-by-name mymaster

# Restart old master (it will become a slave)
docker start redis-master

# Verify it's now a slave
docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword INFO replication
```

**2. Test Replication:**
```bash
# Write to master
docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword SET test_key "replication_test"

# Read from slave-1
docker exec redis-slave-1 redis-cli -p 6479 -a yourmastersecretpassword GET test_key

# Read from slave-2
docker exec redis-slave-2 redis-cli -p 6479 -a yourmastersecretpassword GET test_key
```

**3. Test Sentinel Communication:**
```bash
# Check if all sentinels see each other
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL sentinels mymaster
docker exec redis-sentinel-2 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL sentinels mymaster
docker exec redis-sentinel-3 redis-cli -p 26479 -a yourmastersecretpassword SENTINEL sentinels mymaster
```

### Common Issues & Solutions

#### Issue: Sentinel returns container name instead of localhost
**Problem**: Sentinel announces `redis-master` instead of `127.0.0.1`

**Solution**:
```bash
# Clear sentinel data and restart
docker-compose down
rm -rf sentinel-data-1/* sentinel-data-2/* sentinel-data-3/*
docker-compose up -d
```

#### Issue: Connection refused from localhost
**Problem**: Can't connect to Redis from host machine

**Solutions**:
1. Check ports are mapped in `docker-compose.yml`
2. Verify firewall allows connections:
   ```bash
   sudo ufw allow 6479/tcp
   sudo ufw allow 26479:26481/tcp
   ```
3. Check Docker is listening:
   ```bash
   netstat -tlnp | grep -E "(6479|26479|26480|26481)"
   ```

#### Issue: Authentication errors
**Problem**: "NOAUTH Authentication required" or "invalid password"

**Solutions**:
1. Verify password in all config files matches
2. Use `-a` flag or `AUTH` command:
   ```bash
   redis-cli -h localhost -p 6479 -a yourmastersecretpassword
   # OR
   redis-cli -h localhost -p 6479
   > AUTH yourmastersecretpassword
   ```

#### Issue: Replication not working
**Problem**: Slaves don't replicate data from master

**Solutions**:
1. Check replication status:
   ```bash
   docker exec redis-master redis-cli -p 6479 -a yourmastersecretpassword INFO replication
   ```
2. Verify slave configuration points to master
3. Check network connectivity between containers

#### Issue: Works in Docker but not from localhost
**Problem**: App works inside Docker but fails from host

**Solutions**:
1. Verify `sentinel announce-ip 127.0.0.1` in sentinel configs
2. Verify `replica-announce-ip 127.0.0.1` in master config
3. Use mapped ports (`26479`, `26480`, `26481`) not container port (`26479`)

### Debugging Commands

```bash
# Check container logs for errors
docker-compose logs redis-master | grep -i error
docker-compose logs redis-sentinel-1 | grep -i error

# Check network connectivity
docker exec redis-sentinel-1 nc -zv redis-master 6479

# Verify configuration files
docker exec redis-master cat /usr/local/etc/redis/redis.conf
docker exec redis-sentinel-1 cat /etc/redis/sentinel.conf

# Monitor sentinel events
docker exec redis-sentinel-1 redis-cli -p 26479 -a yourmastersecretpassword PSUBSCRIBE '*'
```

## 🔐 Production Considerations

### Security Hardening

1. **Change Default Password**:
   - Update all `.conf` files
   - Use strong, unique passwords
   - Consider using environment variables

2. **Network Security**:
   - Use firewall rules to restrict access
   - Consider using `bind 127.0.0.1` instead of `0.0.0.0` for production
   - Enable `protected-mode yes` with proper ACLs

3. **TLS/SSL**:
   - Enable Redis TLS for encrypted connections
   - Use certificates for authentication

4. **Redis ACLs** (Redis 6+):
   ```bash
   # Create limited user
   ACL SETUSER worker on >workerpassword ~jobs:* +@read +@write -@dangerous
   ```

### Performance Tuning

1. **Memory Management**:
   ```conf
   maxmemory 2gb
   maxmemory-policy allkeys-lru
   ```

2. **Persistence**:
   ```conf
   # RDB snapshots
   save 900 1
   save 300 10
   save 60 10000
   
   # AOF
   appendonly yes
   appendfsync everysec
   ```

3. **Replication Settings**:
   ```conf
   repl-diskless-sync yes
   repl-diskless-sync-delay 5
   ```

### Backup & Recovery

```bash
# Backup RDB file
docker cp redis-master:/data/dump.rdb ./backup/dump-$(date +%Y%m%d).rdb

# Restore from backup
docker cp ./backup/dump-20231120.rdb redis-master:/data/dump.rdb
docker-compose restart redis-master
```

### Monitoring & Alerting

**Key Metrics to Monitor**:
- Master/slave status
- Replication lag
- Memory usage
- Connected clients
- Commands per second
- Sentinel failover events

**Tools**:
- Redis Exporter + Prometheus + Grafana
- Redis Commander (web UI)
- RedisInsight (official GUI)

## 📖 Additional Resources

- [Redis Sentinel Documentation](https://redis.io/docs/management/sentinel/)
- [Redis Replication](https://redis.io/docs/management/replication/)
- [Redis Security](https://redis.io/docs/management/security/)
- [Redis Clients](https://redis.io/clients)

## 📄 License

This project is licensed under the terms specified in the LICENSE file.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

**Note**: Remember to change the default password `yourmastersecretpassword` before using in production!