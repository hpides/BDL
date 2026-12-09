# etcd

## Setting Up an etcd Cluster

We want to set up an etcd cluster running on nodes { `node01`, `node02`}. Therefore, steps relevant for setting up one etcd server instance need to be performed on both nodes { `node01`, `node02`}.

First, we create a config file that sets up our etcd cluster on nodes { `node01`, `node02`}. Therefore, create the file `/opt/etcd/etcd.conf.yml` with the following content. Make sure to replace `<node ip>` with the IP address of the node and `<instance name>` with a semantic name, e.g., `instance01` on `node01`.
In `initial-cluster`, list all cluster members: replace `<instance name 1>`/`<node ip 1>` and `<instance name 2>`/`<node ip 2>` with the names and IP addresses of both nodes. This line must be identical on both nodes, and each node's `name` must appear in it.

`etcd.conf.yml`:

```yaml
# This is the configuration file for the etcd server.

# Human-readable name for this member.
name: '<instance name>'

# Path to the data directory.
data-dir: /opt/etcd/tmp

# Path to the dedicated wal directory.
wal-dir:

# Number of committed transactions to trigger a snapshot to disk.
snapshot-count: 10000

# Time (in milliseconds) of a heartbeat interval.
heartbeat-interval: 100

# Time (in milliseconds) for an election to timeout.
election-timeout: 1000

# Raise alarms when backend size exceeds the given quota. 0 means use the
# default quota.
quota-backend-bytes: 0

# List of comma separated URLs to listen on for peer traffic.
listen-peer-urls: http://<node ip>:2380

# List of comma separated URLs to listen on for client traffic.
listen-client-urls: http://<node ip>:2379,http://127.0.0.1:2379

# Maximum number of snapshot files to retain (0 is unlimited).
max-snapshots: 5

# Maximum number of wal files to retain (0 is unlimited).
max-wals: 5

# Comma-separated white list of origins for CORS (cross-origin resource sharing).
cors:

# List of this member's peer URLs to advertise to the rest of the cluster.
# The URLs needed to be a comma-separated list.
initial-advertise-peer-urls: http://<node ip>:2380

# List of this member's client URLs to advertise to the public.
# The URLs needed to be a comma-separated list.
advertise-client-urls: http://<node ip>:2379

# DNS domain used to bootstrap initial cluster.
discovery-srv:

# Comma separated string of initial cluster configuration for bootstrapping.
initial-cluster: <instance name 1>=http://<node ip 1>:2380,<instance name 2>=http://<node ip 2>:2380

# Initial cluster token for the etcd cluster during bootstrap.
initial-cluster-token: 'etcd-cluster'

# Initial cluster state ('new' or 'existing').
initial-cluster-state: 'new'

# Reject reconfiguration requests that would cause quorum loss.
strict-reconfig-check: false

# Enable runtime profiling data via HTTP server
enable-pprof: true

client-transport-security:
  # Path to the client server TLS cert file.
  cert-file:

  # Path to the client server TLS key file.
  key-file:

  # Enable client cert authentication.
  client-cert-auth: false

  # Path to the client server TLS trusted CA cert file.
  trusted-ca-file:

  # Client TLS using generated certificates
  auto-tls: false

peer-transport-security:
  # Path to the peer server TLS cert file.
  cert-file:

  # Path to the peer server TLS key file.
  key-file:

  # Enable peer client cert authentication.
  client-cert-auth: false

  # Path to the peer server TLS trusted CA cert file.
  trusted-ca-file:

  # Peer TLS using generated certificates.
  auto-tls: false

  # Allowed CN for inter peer authentication.
  allowed-cn:

  # Allowed TLS hostname for inter peer authentication.
  allowed-hostname:

# The validity period of the self-signed certificate, the unit is year.
self-signed-cert-validity: 1

# Log level: 'debug', 'info', 'warn', 'error', 'panic', or 'fatal'.
log-level: error

logger: zap

# Specify 'stdout' or 'stderr' to skip journald logging even when running under systemd.
log-outputs: [stderr]

# Force to create a new one member cluster.
force-new-cluster: false

auto-compaction-mode: periodic
auto-compaction-retention: "1"

# Limit etcd to a specific set of tls cipher suites
cipher-suites: [
  TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
  TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
]

# Limit etcd to specific TLS protocol versions
tls-min-version: 'TLS1.2'
tls-max-version: 'TLS1.3'
```

Start the etcd server with the following command.

```bash
etcd --config-file /opt/etcd/etcd.conf.yml
```

Assuming everything is configured correctly and the server will not crash, this command will not automatically terminate. Therefore, you will not be able to interact with the corresponding bash session anymore unless you terminate the command. Also note that the server in each session shuts down when you close the session. Feel free to run the command in background (or a `tmux` session). For this tutorial, it is sufficient to run it in foreground.

Start etcd on both nodes. The cluster becomes available once both members are running.

Start a new bash session on Pi `node01` and add a key-value pair and query the data afterward.

```bash
etcdctl put helloWorld "Hello world!"
etcdctl get helloWorld
```

Start a new bash session on Pi `node02` and query the key-value pair added on `node01` before.

```bash
etcdctl get helloWorld
```

ssh into `node05` of the physical Pi cluster. An etcd client from this node now shall run requests against the etcd cluster running on {`node01`, `node02`}. Per default, `etcdctl` sends requests to an etcd server running on the local host. However, `--endpoints` allows specifying other endpoints. With the following command, the client will send requests to the etcd cluster's servers running on { `node01` , `node02`}.

Run the following command to retrieve the data of the previously added key-value pair.

```bash
etcdctl --endpoints=10.0.0.1:2379,10.0.0.2:2379 get helloWorld
```
