kafka
=====

Create a Kafka cluster managed by the [Strimzi](https://strimzi.io/) operator, for the Sterling Kafka integrations. The operator itself is installed by the role [strimzi_operator](../strimzi_operator), which must run first and must watch `kafka_namespace` (the operator can run in a different namespace).

The cluster is created in **KRaft mode** (no ZooKeeper) with one `KafkaNodePool` (`dual-role`: controller + broker, 3 replicas), using the `kafka.strimzi.io/v1` API served by Strimzi 1.x.

Many parts of this role were based on the kafka role from the ibm-mas project. Thanks David Parker (@durera).

The role:

1. selects the storage class (RWO) for the Kafka volumes;
2. creates the namespace, waits for the Strimzi CRDs and reads the Kafka versions supported by the operator (`STRIMZI_KAFKA_IMAGES` of its ClusterServiceVersion), falling back to the latest one when `kafka_version` is not supported;
3. creates the metrics ConfigMap, PodMonitors, the `Kafka` + `KafkaNodePool` resources, the `KafkaUser` (SCRAM-SHA-512, secret `<kafka_user_name>`) and, when the Grafana v5 CRDs exist, the dashboards.

Listeners (`small`): `plain` 9092 (internal, no TLS, no authentication), `internal` 9093 (TLS + SCRAM) and `tls` 9094 (OpenShift Route, TLS + SCRAM). `large` has no `plain` listener.

Role Variables
--------------

| Variable | Environment variable | Default | Description |
|---|---|---|---|
| `kafka_version` | `KAFKA_VERSION` | `4.3.2` | Kafka version; replaced by the latest version supported by the installed operator if unsupported |
| `kafka_namespace` | `KAFKA_NAMESPACE` | `sterling-kafka-strimzi` | Namespace of the Kafka cluster (must be watched by the operator) |
| `kafka_cluster_name` | `KAFKA_CLUSTER_NAME` | `sterling-kfk` | Kafka cluster name |
| `kafka_cluster_size` | `KAFKA_CLUSTER_SIZE` | `small` | `small` (4Gi, 500m request / 2 CPU limit per node) or `large` (8Gi / 4 CPU per node) |
| `kafka_storage_class` | `KAFKA_STORAGE_CLASS` | auto-detected (`storage_class_matrix`) | Storage class of the Kafka volumes |
| `kafka_storage_size` | `KAFKA_STORAGE_SIZE` | `100Gi` | Size of each Kafka volume |
| `kafka_user_name` | `KAFKA_USER_NAME` | `siuser` | Kafka user |
| `kafka_user_password` | `KAFKA_USER_PASSWORD` | random | Kafka user password (an existing secret is reused) |

Example Playbook
----------------

```yaml
- hosts: localhost
  any_errors_fatal: true
  roles:
    - strimzi_operator
    - kafka
```

License
-------

EPL-2.0
