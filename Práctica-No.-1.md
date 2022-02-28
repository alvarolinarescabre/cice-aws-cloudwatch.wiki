# Práctica No. 1

## Para el Role:
- Cree un rol en IAM que según los siguientes pasos:

1. Abra la consola de IAM.
2. Vaya al panel de navegación y seleccione Roles.
3. Elija crear un Role.
4. En la opción de "Choose the service that will use this role" Ejila **EC2**.
5. Haga clic en Next: Permissions.
6. En la lista de permisos busque el siguiente permiso: **CloudWatchAgentServerPolicy** y seleccionelo.
7. Haga Next en Tags.
8. Haga Next en Review.
9. Coloquelé cómo nombre de Role el siguiente: **CloudWatchAgentServerRole**.
10. Confirme que la política seleccionada es la correcta **(CloudWatchAgentServerPolicy)**.
11. Cree el Role.


***


## Para la instancia y el Agente Unificado:
- Creé una instancia con Amazon Linux 2, del tipo free-tier en la VPC default y **_ASEGURESE_** que en el **Step 3: Configure Instance Details** haya seleccionado el role anteriormente creado **(CloudWatchAgentServerRole)** en la opción de **IAM Role**.
- Permita la conexión al puerto SSH (22) en la instancia.
- Abra una conexión SSH en la nueva instancia.
- Instale el Agente Unificado de Cloudwatch con el siguiente comando:

```
$ sudo yum install amazon-cloudwatch-agent
```
- Una vez instalado el agente, cree el siguiente fichero de configuración con el siguiente comando:

```
$ sudo nano /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

- El contenido del fichero de configuración es el siguiente:

```
{
  "agent": {
    "metrics_collection_interval": 10,
    "logfile": "/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log"
  },
  "metrics": {
    "namespace": "CICE",
    "metrics_collected": {
      "cpu": {
        "resources": [
          "*"
        ],
        "measurement": [
          {"name": "cpu_usage_idle", "rename": "CPU_USAGE_IDLE", "unit": "Percent"},
          {"name": "cpu_usage_nice", "unit": "Percent"},
          "cpu_usage_guest"
        ],
        "totalcpu": false,
        "metrics_collection_interval": 10,
        "append_dimensions": {
          "customized_dimension_key_1": "customized_dimension_value_1",
          "customized_dimension_key_2": "customized_dimension_value_2"
        }
      },
      "disk": {
        "resources": [
          "/",
          "/tmp"
        ],
        "measurement": [
          {"name": "free", "rename": "DISK_FREE", "unit": "Gigabytes"},
          "total",
          "used"
        ],
         "ignore_file_system_types": [
          "sysfs", "devtmpfs"
        ],
        "metrics_collection_interval": 60,
        "append_dimensions": {
          "customized_dimension_key_3": "customized_dimension_value_3",
          "customized_dimension_key_4": "customized_dimension_value_4"
        }
      },
      "diskio": {
        "resources": [
          "*"
        ],
        "measurement": [
          "reads",
          "writes",
          "read_time",
          "write_time",
          "io_time"
        ],
        "metrics_collection_interval": 60
      },
      "swap": {
        "measurement": [
          "swap_used",
          "swap_free",
          "swap_used_percent"
        ]
      },
      "mem": {
        "measurement": [
          "mem_used",
          "mem_cached",
          "mem_total"
        ],
        "metrics_collection_interval": 1
      },
      "net": {
        "resources": [
          "eth0"
        ],
        "measurement": [
          "bytes_sent",
          "bytes_recv",
          "drop_in",
          "drop_out"
        ]
      },
      "netstat": {
        "measurement": [
          "tcp_established",
          "tcp_syn_sent",
          "tcp_close"
        ],
        "metrics_collection_interval": 60
      },
      "processes": {
        "measurement": [
          "running",
          "sleeping",
          "dead"
        ]
      }
    },
    "append_dimensions": {
      "ImageId": "${aws:ImageId}",
      "InstanceId": "${aws:InstanceId}",
      "InstanceType": "${aws:InstanceType}",
      "AutoScalingGroupName": "${aws:AutoScalingGroupName}"
    },
    "aggregation_dimensions" : [["ImageId"], ["InstanceId", "InstanceType"], ["d1"],[]],
    "force_flush_interval" : 30
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log",
            "log_group_name": "amazon-cloudwatch-agent.log",
            "log_stream_name": "amazon-cloudwatch-agent.log",
            "timezone": "UTC"
          },
          {
            "file_path": "/var/log/messages",
            "log_group_name": "/var/log/messages",
            "log_stream_name": "/var/log/messages",
            "timezone": "Local"
          },
          {
            "file_path": "/var/log/secure",
            "log_group_name": "/var/log/secure",
            "log_stream_name": "/var/log/secure",
            "timezone": "Local"
          }
        ]
      }
    },
    "log_stream_name": "my_log_stream_name",
    "force_flush_interval" : 15
  }
}
```

- Guardelo y habilite e inicie el servicio del Agente Unificado de CloudWatch:

### Para habilitarlo:
```
$ sudo systemctl enable amazon-cloudwatch-agent
```

### Para iniciarlo:
```
$ sudo systemctl start amazon-cloudwatch-agent
```

### Para revisarlo:
```
$ sudo systemctl status amazon-cloudwatch-agent
```

### Para verificar que todo esta OK ejecute el siguiente comando:

```
$ sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

## Para ver los logs y las métricas personalizadas en CloudWatch:
- Vaya a CloudWatch en la consola de AWS.
- En el menú de la derecha expanda **Logs** y seleccione **Log Groups**, allí debería estar los tres los configurados.
- En el menú de la derecha expanda **Metrics** y seleccione **All Metrics**, allí debería ver en **Custom Namespaces** uno llamado **CICE** y es dónde están las métricas de la instancia creada en esta práctica.


## Para finalizar:
- Eliminar la instancia y el role.


### Enlaces de interes:
- [https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/download-cloudwatch-agent-commandline.html](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/download-cloudwatch-agent-commandline.html)
- [https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
- [https://aws.amazon.com/premiumsupport/knowledge-center/cloudwatch-push-metrics-unified-agent/](https://aws.amazon.com/premiumsupport/knowledge-center/cloudwatch-push-metrics-unified-agent/)
- [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html#attach-iam-role](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html#attach-iam-role)