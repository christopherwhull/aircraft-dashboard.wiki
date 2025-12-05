# S3 Storage Strategy

Why AirSquawk uses S3 (MinIO) for aircraft position data and how buckets are organized for scalable, configurable storage of large amounts of historical data.

## Why S3?

### Traditional File System Challenges

**Problem 1: File Proliferation**
```
# After 1 month at 5-minute intervals:
positions/
├── 2025-12-01/
│   ├── positions_000000.json  (8,640 files per day)
│   ├── positions_000500.json
│   ├── ...
│   └── positions_235500.json
├── 2025-12-02/
└── ...  (30 days × 8,640 = 259,200 files!)
```

**Problem 2: No Built-in Lifecycle Management**
- Manual cleanup scripts required
- Risk of filling disk
- No automatic archival to cheaper storage

**Problem 3: Limited Scalability**
- Single filesystem limits
- No easy distribution across nodes
- Backup complexity increases with file count

**Problem 4: Poor Network Access**
- NFS/SMB performance issues with many small files
- No native HTTP access
- Complex remote access setup

### S3 Advantages

#### 1. **Object Storage Model**
- No filesystem limits on object count
- Flat namespace with hierarchical key prefixes
- Designed for billions of objects

#### 2. **HTTP API**
- Native REST API
- Easy integration with any language
- Built-in authentication and access control

#### 3. **Lifecycle Policies**
```json
{
  "Rules": [{
    "Id": "Archive old positions",
    "Status": "Enabled",
    "Transitions": [{
      "Days": 30,
      "StorageClass": "GLACIER"
    }],
    "Expiration": {
      "Days": 365
    }
  }]
}
```

#### 4. **Scalability**
- Distributed storage backend
- Automatic load balancing
- No single point of failure (with replication)

#### 5. **Cost-Effective**
- Pay only for storage used
- Cheaper tiers for infrequent access
- Compression-friendly

#### 6. **Tooling Ecosystem**
- AWS CLI / MinIO Client (`mc`)
- SDKs for every language
- Integration with analytics tools (Athena, Presto)

#### 7. **Replication & Backup**
- Built-in versioning
- Cross-region replication
- Point-in-time recovery

## MinIO: Self-Hosted S3

AirSquawk uses **MinIO** as a self-hosted, S3-compatible object storage server.

### Why MinIO?

| Feature | MinIO | AWS S3 | Traditional FS |
|---------|-------|--------|----------------|
| **Cost** | Free (self-hosted) | Pay per GB | Free (hardware cost) |
| **Privacy** | Complete control | Data on AWS | Complete control |
| **S3 API** | ✅ Full compatibility | ✅ Native | ❌ Not supported |
| **Performance** | ~10 GB/s (NVMe) | ~5 GB/s | Varies |
| **Scalability** | Petabyte scale | Exabyte scale | Limited |
| **Lifecycle** | ✅ Built-in | ✅ Built-in | ❌ Manual |
| **Replication** | ✅ Multi-site | ✅ Cross-region | ⚠️ rsync/custom |

### MinIO Setup

**Installation:**
```bash
# Linux
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
./minio server /mnt/data --console-address :9001

# Docker
docker run -d \
  -p 9000:9000 \
  -p 9001:9001 \
  -e MINIO_ROOT_USER=admin \
  -e MINIO_ROOT_PASSWORD=password123 \
  -v /mnt/data:/data \
  minio/minio server /data --console-address :9001
```

**Access:**
- **API:** http://localhost:9000
- **Console:** http://localhost:9001

## Bucket Organization

### Primary Buckets

#### 1. `piaware-history` (Read Bucket)
**Purpose:** Historical position data from aircraft tracker

**Structure:**
```
piaware-history/
├── positions/
│   └── YYYY/
│       └── MM/
│           └── DD/
│               └── HH/
│                   ├── positions_HHMMSS.json
│                   ├── positions_HHMMSS.json
│                   └── ...
└── flights/
    └── YYYY/
        └── MM/
            └── DD/
                ├── flight_<hex>_<timestamp>.json
                └── ...
```

**Example Paths:**
```
positions/2025/12/04/15/positions_150000.json  (3:00:00 PM)
positions/2025/12/04/15/positions_150500.json  (3:05:00 PM)
positions/2025/12/04/15/positions_151000.json  (3:10:00 PM)

flights/2025/12/04/flight_a0a644_153045.json
flights/2025/12/04/flight_abc123_154512.json
```

**Retention:** Indefinite (or lifecycle policy)

**Size Estimation:**
- ~50-200 aircraft visible
- ~5-minute upload interval
- ~10-50 KB per file
- **Daily:** ~1,440 files × 30 KB = ~43 MB/day
- **Monthly:** ~1.3 GB/month
- **Yearly:** ~15.7 GB/year

#### 2. `piaware-history-write` (Write Bucket)
**Purpose:** High-throughput write bucket for aircraft tracker

**Why Separate?**
- **Performance:** Dedicated bucket reduces lock contention
- **Security:** Tracker has write-only access, server has read-only
- **Maintenance:** Can clear/rebuild without affecting reads

**Sync Strategy:**
```bash
# Periodic sync from write bucket to read bucket
mc mirror piaware-history-write/positions piaware-history/positions
```

#### 3. `airline-logos`
**Purpose:** Airline logo images

**Structure:**
```
airline-logos/
├── v1logos/
│   ├── AAL.png  (American Airlines)
│   ├── UAL.png  (United Airlines)
│   └── DAL.png  (Delta)
└── v2logos/
    ├── AAL.jpg
    ├── UAL.jpg
    └── DAL.jpg
```

**API Access:**
```javascript
// Server endpoint
GET /api/v1logos/:airlineCode
GET /api/v2logos/:airlineCode
```

#### 4. `media-pack`
**Purpose:** Static media assets (screenshots, documentation images)

**Structure:**
```
media-pack/
├── screenshots/
│   ├── live-tab.png
│   ├── heatmap-tab.png
│   ├── flights-tab.png
│   └── ...
└── assets/
    ├── airsquak.jpg  (logo)
    └── ...
```

## Data Lifecycle

### Hot Data (0-7 days)
**Storage:** In-memory position cache + S3
**Access:** WebSocket + API
**Cost:** High (memory + fast storage)

```javascript
// Server loads last 7 days on startup
const positionCache = new PositionCache(s3, buckets);
await positionCache.loadHistoricalData();
```

### Warm Data (7-30 days)
**Storage:** S3 standard tier
**Access:** API on-demand
**Cost:** Medium

```bash
# Query specific hour
mc cat piaware-history/positions/2025/12/01/15/positions_150000.json
```

### Cold Data (30-365 days)
**Storage:** S3 infrequent access or Glacier
**Access:** Batch analytics
**Cost:** Low

```json
{
  "Transition": {
    "Days": 30,
    "StorageClass": "STANDARD_IA"
  }
}
```

### Archived Data (365+ days)
**Storage:** Glacier Deep Archive
**Access:** Rare (compliance/historical analysis)
**Cost:** Very low (~$1/TB/month)

```json
{
  "Transition": {
    "Days": 365,
    "StorageClass": "DEEP_ARCHIVE"
  }
}
```

## Configuration

**config.js:**
```javascript
module.exports = {
  s3: {
    endpoint: 'http://localhost:9000',
    region: 'us-east-1',
    credentials: {
      accessKeyId: 'minioadmin',
      secretAccessKey: 'minioadmin'
    },
    forcePathStyle: true  // Required for MinIO
  },
  buckets: {
    readBucket: 'piaware-history',
    writeBucket: 'piaware-history-write',
    logosBucket: 'airline-logos',
    mediaBucket: 'media-pack'
  }
};
```

**Environment Variables:**
```bash
export MINIO_ENDPOINT=http://localhost:9000
export MINIO_ACCESS_KEY=minioadmin
export MINIO_SECRET_KEY=minioadmin
export READ_BUCKET=piaware-history
export WRITE_BUCKET=piaware-history-write
```

## Access Patterns

### 1. Real-time Writes (Tracker → S3)
```python
# Python tracker uploads every 5 minutes
s3_client.put_object(
    Bucket='piaware-history-write',
    Key=f'positions/{year}/{month}/{day}/{hour}/positions_{timestamp}.json',
    Body=json.dumps(positions),
    ContentType='application/json'
)
```

**Throughput:** ~10-50 KB every 5 minutes = ~0.2 KB/s average

### 2. Cache Loading (S3 → Server)
```javascript
// Server loads 7 days on startup
const keys = await listS3Files(bucket, prefix, maxKeys=10000);
for (const key of keys) {
    const data = await downloadAndParseS3File(bucket, key);
    positionCache.addPositions(data.positions);
}
```

**Throughput:** ~100-500 MB during startup, then incremental

### 3. Historical Queries (API → S3)
```javascript
// User requests specific time range
GET /api/positions?start=2025-12-01T00:00:00Z&end=2025-12-01T23:59:59Z

// Server fetches from S3
const files = listFilesInDateRange(start, end);
const positions = await Promise.all(files.map(downloadAndParse));
```

**Throughput:** ~1-10 MB/query typical

### 4. Batch Analytics (Analytics Tool → S3)
```bash
# AWS Athena / Presto query
SELECT hex, COUNT(*) as position_count
FROM piaware_positions
WHERE date >= '2025-12-01' AND date <= '2025-12-31'
GROUP BY hex
ORDER BY position_count DESC;
```

**Throughput:** Scans GBs-TBs depending on date range

## Performance Optimization

### 1. Partitioning by Time
```
positions/YYYY/MM/DD/HH/  ← 4-level hierarchy
```

**Benefits:**
- Fast date range queries
- Easy to apply lifecycle policies by date
- Parallel processing per hour/day

### 2. Object Size
**Target:** 10-50 KB per object

**Too Small (<1 KB):**
- High overhead (metadata vs data)
- More API calls required

**Too Large (>10 MB):**
- Slower individual requests
- Higher memory usage
- Less granular querying

### 3. Compression
```python
# Compress before upload
import gzip
compressed = gzip.compress(json.dumps(positions).encode())
s3_client.put_object(..., Body=compressed, ContentEncoding='gzip')
```

**Savings:** ~60-80% reduction in storage costs

### 4. Caching Strategy
```javascript
// 3-tier cache
┌─────────────────┐
│  Memory Cache   │  Last 7 days (fast)
│  500MB - 2GB    │
└────────┬────────┘
         │ Cache miss
         ↓
┌─────────────────┐
│  Redis Cache    │  Last 30 days (medium)
│  (Optional)     │
└────────┬────────┘
         │ Cache miss
         ↓
┌─────────────────┐
│  S3 Storage     │  All historical (slow)
│  Unlimited      │
└─────────────────┘
```

### 5. Parallel Uploads/Downloads
```javascript
// Upload multiple files concurrently
await Promise.all(
    files.map(f => s3.putObject({ Bucket, Key: f.key, Body: f.data }))
);
```

## Monitoring

### Storage Metrics
```bash
# MinIO console: http://localhost:9001
# Check bucket sizes, request rates, error rates

# CLI
mc admin info local
mc du local/piaware-history
```

### API Metrics
```javascript
// Track in server
globalCache = {
    s3Reads: 0,
    s3Writes: 0,
    s3Errors: 0,
    lastRead: null,
    lastWrite: null
};

// Expose via API
GET /api/cache-status
```

### Alerts
```bash
# Disk usage
df -h /mnt/data
# Alert if >80% full

# S3 errors
journalctl -u aircraft-tracker | grep "S3 Error"
# Alert if >1% error rate
```

## Cost Analysis

### Hardware Costs (Self-hosted MinIO)
| Storage | Cost | Capacity |
|---------|------|----------|
| 1 TB HDD | $40 | 1 TB |
| 1 TB SSD | $100 | 1 TB |
| 2 TB NVMe | $200 | 2 TB |

**Example:** 2TB NVMe can store ~10 years of data at 500 MB/day

### AWS S3 Costs (Cloud)
| Tier | Cost/GB/month | Retrieval Cost |
|------|---------------|----------------|
| Standard | $0.023 | Free |
| Infrequent Access | $0.0125 | $0.01/GB |
| Glacier | $0.004 | $0.03/GB |
| Deep Archive | $0.00099 | $0.02/GB + wait |

**Example:** 1 TB of data
- **Standard:** $23.60/month
- **Glacier:** $4.10/month
- **MinIO (self-hosted):** $0/month (after hardware)

## Disaster Recovery

### Backup Strategy

#### 1. Local Backup
```bash
# Sync S3 to local disk
mc mirror local/piaware-history /backup/s3-backup/
```

#### 2. Remote Replication
```bash
# MinIO site replication
mc admin replicate add local remote
```

#### 3. Cloud Backup
```bash
# Sync to AWS S3 Glacier
aws s3 sync s3://piaware-history/ s3://backup-glacier/ \
    --storage-class GLACIER
```

### Recovery Procedures

**Scenario 1: Lost Object**
```bash
# Restore from versioning
mc cp --version-id <version> local/piaware-history/positions/... /tmp/restore/
```

**Scenario 2: Bucket Corruption**
```bash
# Restore from backup
mc mirror /backup/s3-backup/ local/piaware-history/
```

**Scenario 3: Complete Failure**
```bash
# Rebuild from remote replica
mc mirror remote/piaware-history/ local/piaware-history/
```

## Advanced Features

### 1. Event Notifications
```javascript
// MinIO webhook on new object
mc event add local/piaware-history arn:minio:sqs::1:webhook \
    --event put --prefix positions/

// Trigger Lambda/function on upload
```

### 2. Object Locking
```bash
# Compliance mode (immutable)
mc retention set --default COMPLIANCE local/piaware-history
```

### 3. Encryption
```bash
# Server-side encryption
mc encrypt set sse-s3 local/piaware-history
```

### 4. Bucket Policies
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": ["arn:aws:iam:::user/tracker"]},
    "Action": ["s3:PutObject"],
    "Resource": ["arn:aws:s3:::piaware-history-write/*"]
  }, {
    "Effect": "Allow",
    "Principal": {"AWS": ["arn:aws:iam:::user/server"]},
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": ["arn:aws:s3:::piaware-history/*"]
  }]
}
```

## Migration Strategies

### From Filesystem to S3
```bash
# Bulk upload
mc mirror /var/log/aircraft/positions/ local/piaware-history/positions/

# Verify
mc ls --recursive local/piaware-history/positions/ | wc -l
```

### From AWS S3 to MinIO
```bash
# Direct copy
aws s3 sync s3://aws-bucket/ s3://minio-bucket/ \
    --endpoint-url http://localhost:9000
```

### From MinIO to AWS S3 (Cloud Migration)
```bash
# Sync to cloud
mc mirror local/piaware-history/ s3/aws-piaware-history/
```

## See Also

- [Data Flow Architecture](Data-Flow-Architecture) - Complete data flow diagram
- [Aircraft Tracker](Aircraft-Tracker) - How tracker uploads to S3
- [MinIO Setup Guide](MINIO_SETUP) - Detailed MinIO installation
- [Configuration Reference](https://github.com/christopherwhull/aircraft-dashboard/blob/feature/manage-minio-safety/CONFIGURATION.md) - config.js S3 settings
