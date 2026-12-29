# Deploy Kafka on OpenShift using Ansible Scripts

Using the Strimzi operator (Kafka in KRaft mode, no ZooKeeper)

## Preparation

#### 1. Login on OpenShift

Do a login in Openshift console and run the command:

```bash 
oc login --token=sha256~P...k --server=https://c....containers.cloud.xxx.com:31234
```

#### 2. Cloning ansible-ibm-sterling from git

```bash 
git clone https://github.com/ibm-sterling-devops/ansible-ibm-sterling.git
```

#### 3. Set roles path

To run playbook the playbook

```bash 
cd ansible-ibm-sterling

export ANSIBLE_CONFIG=./ansible.cfg 
```

## Deploy Kafka

#### 1. Run the Playbook

To run the playbook

```bash 
ansible-playbook playbooks/tools/kafka.yml
```

The playbook runs two roles: [strimzi_operator](../../roles/strimzi_operator) (installs the operator) and [kafka](../../roles/kafka) (creates the Kafka cluster). To run only one of them:

```bash
ansible-playbook playbooks/tools/kafka.yml -e kafka_enabled=false            # only the operator
ansible-playbook playbooks/tools/kafka.yml -e strimzi_operator_enabled=false # only the Kafka cluster
```

The operator runs in the namespace `strimzi-operators` (`STRIMZI_OPERATOR_NAMESPACE`) and watches the Kafka namespace (`KAFKA_NAMESPACE`, default `sterling-kafka-strimzi`):

```bash
STRIMZI_OPERATOR_NAMESPACE=strimzi-operators KAFKA_NAMESPACE=sterling-kafka-strimzi \
  ansible-playbook playbooks/tools/kafka.yml
```

## Kafka URL (services and route)

Defaults: namespace `sterling-kafka-strimzi` (`KAFKA_NAMESPACE`) and cluster `sterling-kfk` (`KAFKA_CLUSTER_NAME`).

```bash
export KAFKA_NAMESPACE=sterling-kafka-strimzi
export KAFKA_CLUSTER_NAME=sterling-kfk

oc get svc -n $KAFKA_NAMESPACE | grep bootstrap
```

| Use | Address | Port | Security |
|---|---|---|---|
| Inside the cluster, no TLS (`small` only) | `<cluster>-kafka-bootstrap.<namespace>.svc` | 9092 | none |
| Inside the cluster, TLS | `<cluster>-kafka-bootstrap.<namespace>.svc` | 9093 | TLS + SCRAM-SHA-512 |
| Outside the cluster (OpenShift route) | `oc get route` host | 443 | TLS + SCRAM-SHA-512 |

Bootstrap server from the service (cluster internal):

```bash
echo "$(oc get svc ${KAFKA_CLUSTER_NAME}-kafka-bootstrap -n $KAFKA_NAMESPACE -o jsonpath='{.metadata.name}.{.metadata.namespace}.svc'):9092"
# sterling-kfk-kafka-bootstrap.sterling-kafka-strimzi.svc:9092
```

External bootstrap host (route) - use it with port `443`:

```bash
oc get route -n $KAFKA_NAMESPACE ${KAFKA_CLUSTER_NAME}-kafka-tls-bootstrap -o jsonpath='{.spec.host}'
```

The same values are in the Kafka status: `oc get kafka $KAFKA_CLUSTER_NAME -n $KAFKA_NAMESPACE -o jsonpath='{range .status.listeners[*]}{.name}{" "}{.addresses[0].host}:{.addresses[0].port}{"\n"}{end}'`

## Kafka user and password (Secret)

The role creates the `KafkaUser` `siuser` (`KAFKA_USER_NAME`, SCRAM-SHA-512). The Strimzi User Operator stores its credentials in a Secret with the **same name as the user**, in the Kafka namespace.

```bash
export KAFKA_USER_NAME=siuser

# user name
oc get secret $KAFKA_USER_NAME -n $KAFKA_NAMESPACE -o jsonpath='{.metadata.name}{"\n"}'

# password
oc get secret $KAFKA_USER_NAME -n $KAFKA_NAMESPACE -o jsonpath='{.data.password}' | base64 -d; echo

# ready-to-use JAAS line (org.apache.kafka.common.security.scram.ScramLoginModule ...)
oc get secret $KAFKA_USER_NAME -n $KAFKA_NAMESPACE -o jsonpath='{.data.sasl\.jaas\.config}' | base64 -d; echo
```

The password is random unless `KAFKA_USER_PASSWORD` is set before running the playbook. The role also keeps `<cluster>-credentials` (`username` and `password`) which is the source of the user password.

CA certificate to trust for the TLS listeners (9093 / route):

```bash
oc get secret ${KAFKA_CLUSTER_NAME}-cluster-ca-cert -n $KAFKA_NAMESPACE -o jsonpath='{.data.ca\.crt}' | base64 -d > kafka-ca.crt
```

Client properties (TLS + SCRAM) :

```properties
bootstrap.servers=<bootstrap host>:<port>
security.protocol=SASL_SSL
sasl.mechanism=SCRAM-SHA-512
sasl.jaas.config=<value of the sasl.jaas.config key>
ssl.truststore.type=PEM
ssl.truststore.location=kafka-ca.crt
```

## Environment Variable

For all environment variables

* Role [strimzi_operator](../../roles/strimzi_operator)
* Role [kafka](../../roles/kafka)