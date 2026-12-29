strimzi_operator
================

Install the [Strimzi](https://strimzi.io/) Kafka operator with OLM (community-operators catalog, default channel of the PackageManifest). The Kafka clusters are created by the role `kafka`.

The operator namespace can be different from the namespaces where the Kafka clusters run: the OperatorGroup targets the watched namespaces.

The role fails if Red Hat AMQ Streams is installed (same CRDs).

Role Variables
--------------

| Variable | Environment variable | Default | Description |
|---|---|---|---|
| `strimzi_operator_namespace` | `STRIMZI_OPERATOR_NAMESPACE` | `strimzi-operators` | Namespace of the operator |
| `strimzi_watch_namespaces` | `STRIMZI_WATCH_NAMESPACES` (comma separated) | `KAFKA_NAMESPACE`, else `sterling-kafka-strimzi` | Namespaces watched by the operator (created if missing) |

Example Playbook
----------------

```yaml
- hosts: localhost
  roles:
    - strimzi_operator
    - kafka
```

License
-------

EPL-2.0
