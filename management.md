##  Install RabbitMQ (Ubuntu)

```bash
sudo apt update
sudo apt install -y erlang rabbitmq-server
sudo systemctl enable rabbitmq-server
sudo systemctl start rabbitmq-server
```
Check status:
```bash
sudo systemctl status rabbitmq-server
```
##  Enable Management Plugin
```bash
sudo rabbitmq-plugins enable rabbitmq_management
```
Access UI:
http://SERVER_IP:15672

##  Create Admin User
```bash
sudo rabbitmqctl add_user admin StrongPassword123
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
```
Remove default user:
```bash
sudo rabbitmqctl delete_user guest
```
##  Virtual Hosts
Create vhosts:
```bash
sudo rabbitmqctl add_vhost /dev
sudo rabbitmqctl add_vhost /staging
sudo rabbitmqctl add_vhost /prod
```bash
Assign permissions:
```bash
sudo rabbitmqctl set_permissions -p /prod admin ".*" ".*" ".*"
```
##  Virtual Hosts
| Exchange Type | Use Case              |
| ------------- | --------------------- |
| direct        | Exact routing         |
| topic         | Pattern-based routing |
| fanout        | Broadcast             |
| headers       | Metadata routing      |

##  Durable & Persistent Messages  
Best practice for production

. Durable exchange
. Durable queue
. Persistent messages

Example (Python):
```bash
channel.queue_declare(queue='orders', durable=True)
channel.basic_publish(
    exchange='',
    routing_key='orders',
    body=message,
    properties=pika.BasicProperties(delivery_mode=2)
)

```
##  Acknowledgements & Prefetch
Enable ACK:
```bash
channel.basic_ack(delivery_tag=method.delivery_tag)
```
Limit unacked messages:
```bash
channel.basic_qos(prefetch_count=5)
```
##  Monitoring RabbitMQ
Key Metrics

Queue depth
Unacked messages
Memory usage
Disk usage
Consumer count
Node health
Tools
RabbitMQ Management UI
Prometheus + Grafana
Datadog
CloudWatch (AWS)

##  Alerting
**Trigger alerts when:**

  Queue size is too high
  Consumers = 0
  Memory > 80%
  Disk < 20%
  Node is down

##  High Availability (HA)
Quorum Queues
```bash
rabbitmqctl set_policy quorum "^orders" \
'{"queue-type":"quorum"}' --apply-to queues
```

Benefits:

Data replication
Automatic leader election
Safe failover

##  Scaling RabbitMQ
Vertical Scaling

Increase RAM

Use fast SSD disks

Horizontal Scaling

Cluster multiple nodes

Use quorum queues

Consumer Scaling

Add more consumers

Tune prefetch count

##  Security Best Practices
Disable guest user

Use strong passwords

Use TLS/SSL

Restrict firewall ports
| Port  | Purpose       |
| ----- | ------------- |
| 5672  | AMQP          |
| 15672 | Management UI |
| 25672 | Clustering    |

##  Security Best Practices
Export definitions:
```bash
rabbitmqctl export_definitions /backup/rabbitmq.json

```
Restore:
```bash
rabbitmqctl import_definitions /backup/rabbitmq.json
```
Messages are not backed up, only configuration.

##  Common Troubleshooting
Queue Growing

Consumer down

Slow processing

Wrong routing key

High Memory
```bash
rabbitmq-diagnostics memory_breakdown
```

Messages Stuck

Unacked messages

High prefetch count
