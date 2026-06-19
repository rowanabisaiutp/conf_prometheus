# Implementación de Prometheus en VPS (AlmaLinux 8)

Guía completa para instalar y configurar Prometheus y herramientas de monitoreo en un VPS con AlmaLinux 8 (RHEL-based), sin Docker, directo en el sistema.

---

## Requisitos previos

Antes de instalar, verificar el estado del servidor:

```bash
# Arquitectura del sistema (debe ser x86_64)
uname -m

# Sistema operativo
cat /etc/os-release

# Espacio en disco (mínimo 5 GB libres recomendado)
df -h

# RAM disponible (mínimo 512 MB libres)
free -h

# Puerto 9090 libre
ss -tlnp | grep 9090

# Estado del firewall
firewall-cmd --state   # Si usa firewalld
ufw status             # Si usa ufw
```

### Requisitos mínimos

| Recurso | Mínimo | Recomendado |
|---------|--------|-------------|
| RAM | 512 MB libres | 1 GB+ |
| Disco | 5 GB libres | 10 GB+ |
| Puerto | 9090 libre | — |
| Arch | x86_64 | x86_64 |

> ⚠️ Si el disco está al 80%+ de uso, usar retención de `7d` o `15d` en lugar de `30d`.

---

## 1. Prometheus

Prometheus es el sistema de recolección y almacenamiento de métricas. Scrapea endpoints `/metrics` de los exporters y guarda los datos en su propio formato TSDB.

### Instalación

```bash
# Crear usuario del sistema (sin home, sin shell)
useradd --no-create-home --shell /bin/false prometheus

# Descargar binario (verificar última versión en github.com/prometheus/prometheus/releases)
cd /tmp
curl -LO https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-amd64.tar.gz
tar xvf prometheus-2.52.0.linux-amd64.tar.gz
cd prometheus-2.52.0.linux-amd64

# Mover binarios
cp prometheus /usr/local/bin/
cp promtool /usr/local/bin/
chown prometheus:prometheus /usr/local/bin/prometheus
chown prometheus:prometheus /usr/local/bin/promtool

# Crear directorios de configuración y datos
mkdir /etc/prometheus
mkdir /var/lib/prometheus

# Copiar archivos de configuración base
cp -r consoles/ /etc/prometheus/
cp -r console_libraries/ /etc/prometheus/
cp prometheus.yml /etc/prometheus/
chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
```

### Configuración `/etc/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Prometheus se monitorea a sí mismo
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Métricas del host (CPU, RAM, disco, red)
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

  # Métricas de contenedores Docker (si aplica)
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['localhost:8080']
```

### Servicio systemd

Crear `/etc/systemd/system/prometheus.service`:

```ini
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=15d
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable prometheus
systemctl start prometheus
systemctl status prometheus
```

### Verificar

```bash
# Desde tu máquina local via SSH tunnel
ssh -L 9090:localhost:9090 root@tu-vps-ip

# Luego abrir en el navegador
http://localhost:9090
```

En **Status → Targets** todos los jobs deben aparecer en estado `UP`.

---

## 2. Node Exporter

Expone métricas del sistema operativo del host: CPU, RAM, disco, red, procesos, etc.

### Instalación

```bash
cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
tar xvf node_exporter-1.8.0.linux-amd64.tar.gz
cd node_exporter-1.8.0.linux-amd64

# Crear usuario y mover binario
useradd --no-create-home --shell /bin/false node_exporter
cp node_exporter /usr/local/bin/
chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

### Servicio systemd

Crear `/etc/systemd/system/node_exporter.service`:

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter \
  --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable node_exporter
systemctl start node_exporter
systemctl status node_exporter
```

Expone métricas en: `http://localhost:9100/metrics`

---

## 3. Grafana

Visualización de métricas con dashboards. Se conecta a Prometheus como datasource.

### Instalación (AlmaLinux/RHEL)

```bash
# Agregar repositorio oficial
cat <<EOF | tee /etc/yum.repos.d/grafana.repo
[grafana]
name=grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
EOF

dnf install grafana -y

systemctl daemon-reload
systemctl enable grafana-server
systemctl start grafana-server
systemctl status grafana-server
```

Grafana corre en el puerto `3000`. Credenciales iniciales: `admin` / `admin` (te pedirá cambiarla al primer login).

### Configurar Prometheus como datasource

1. Entrar a `http://localhost:3000`
2. **Connections → Data sources → Add new**
3. Seleccionar **Prometheus**
4. URL: `http://localhost:9090`
5. Click **Save & test**

### Dashboards recomendados (importar por ID)

| Dashboard | ID |
|-----------|-----|
| Node Exporter Full | `1860` |
| Docker containers (cAdvisor) | `893` |
| Prometheus Stats | `358` |

Importar en: **Dashboards → Import → pegar ID → seleccionar datasource**

---

## 4. cAdvisor (opcional, para Docker)

Expone métricas de contenedores Docker: CPU, memoria, red por container.

### Instalación

```bash
# Descargar binario
curl -LO https://github.com/google/cadvisor/releases/download/v0.49.1/cadvisor-v0.49.1-linux-amd64 -o /usr/local/bin/cadvisor
chmod +x /usr/local/bin/cadvisor

useradd --no-create-home --shell /bin/false cadvisor
```

### Servicio systemd

Crear `/etc/systemd/system/cadvisor.service`:

```ini
[Unit]
Description=cAdvisor
After=network.target

[Service]
User=root
ExecStart=/usr/local/bin/cadvisor \
  --port=8080
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable cadvisor
systemctl start cadvisor
```

Expone métricas en: `http://localhost:8080/metrics`

---

## 5. Alertmanager (opcional)

Gestiona y enruta alertas generadas por Prometheus hacia canales como email, Slack, PagerDuty, etc.

### Instalación

```bash
cd /tmp
curl -LO https://github.com/prometheus/alertmanager/releases/download/v0.27.0/alertmanager-0.27.0.linux-amd64.tar.gz
tar xvf alertmanager-0.27.0.linux-amd64.tar.gz
cd alertmanager-0.27.0.linux-amd64

useradd --no-create-home --shell /bin/false alertmanager
cp alertmanager /usr/local/bin/
cp amtool /usr/local/bin/
chown alertmanager:alertmanager /usr/local/bin/alertmanager

mkdir /etc/alertmanager
cp alertmanager.yml /etc/alertmanager/
chown -R alertmanager:alertmanager /etc/alertmanager
```

### Configuración básica `/etc/alertmanager/alertmanager.yml`

```yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'web.hook'

receivers:
  - name: 'web.hook'
    webhook_configs:
      - url: 'http://127.0.0.1:5001/'
```

### Integrar con Prometheus

Agregar al `prometheus.yml`:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - localhost:9093
```

---

## Puertos utilizados

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| Prometheus | 9090 | UI y API |
| Node Exporter | 9100 | Métricas del host |
| Grafana | 3000 | UI de dashboards |
| cAdvisor | 8080 | Métricas de Docker |
| Alertmanager | 9093 | UI y API de alertas |

> ⚠️ Todos los puertos deben estar vinculados a `localhost` únicamente. Usar Nginx como reverse proxy con SSL para exponer Grafana públicamente.

---

## Nginx reverse proxy para Grafana

```nginx
server {
    listen 443 ssl;
    server_name monitoring.tu-dominio.com;

    ssl_certificate /etc/letsencrypt/live/tu-dominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tu-dominio.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

---

## Comandos útiles

```bash
# Ver logs de un servicio
journalctl -u prometheus -f
journalctl -u node_exporter -f
journalctl -u grafana-server -f

# Recargar configuración de Prometheus sin reiniciar
curl -X POST http://localhost:9090/-/reload

# Validar prometheus.yml antes de aplicar
promtool check config /etc/prometheus/prometheus.yml

# Ver estado de todos los servicios
systemctl status prometheus node_exporter grafana-server
```

---

## Stack recomendado por etapas

| Etapa | Herramientas | Propósito |
|-------|-------------|-----------|
| Básico | Prometheus + Node Exporter | Métricas del host |
| Visualización | + Grafana | Dashboards |
| Docker | + cAdvisor | Métricas de containers |
| Alertas | + Alertmanager | Notificaciones |
