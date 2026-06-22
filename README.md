# 🏥 Administración de Centro de Cómputo – InnovaHealth

## 📌 Descripción

Proyecto de administración de centros de cómputo para una clínica de salud (InnovaHealth), aplicando buenas prácticas de infraestructura híbrida, monitoreo, seguridad y continuidad del negocio.

## 🎯 Objetivo

Diseñar, implementar y administrar la infraestructura tecnológica de un centro de cómputo que garantice la disponibilidad, seguridad y eficiencia operativa de los servicios críticos de salud.

## 🏗️ Arquitectura de infraestructura

### Infraestructura híbrida
- **75% Cloud** (AWS/Azure) – aplicaciones, escalabilidad, DRP
- **25% On-premise** – bases de datos críticas, autenticación, seguridad

### Diagrama de red
[Incluye aquí tu diagrama de red si lo tienes]

## 🛠️ Tecnologías y herramientas utilizadas

| Área | Herramientas |
|------|--------------|
| **Monitoreo** | Zabbix (dashboards, alertas, métricas) |
| **Virtualización** | VMware Workstation |
| **Backups** | Script Bash, PostgreSQL, AWS S3 Glacier |
| **Seguridad** | ISO 27001, ISO 27005, BCP/DRP |
| **Redes** | Cableado estructurado, VLANs, redundancia |
| **Inventario** | Hardware (Dell, HP), software (PostgreSQL, Active Directory) |

## 📊 Monitoreo con Zabbix

- **Métricas monitoreadas:**
  - Servidores: CPU, RAM, disco, temperatura, uptime
  - Bases de datos: conexiones activas, queries lentos, lag de replicación
  - Red: latencia inter-VLAN, ancho de banda, pérdida de paquetes
  - Aplicaciones: tiempo de respuesta API, disponibilidad de videollamadas

- **Alertas y SLA:**
  - Tabla de escalamiento (Nivel 1 a 4)
  - Tiempos de respuesta: P1 (<10 min), P2 (<30 min), P3 (<2h), P4 (<24h)
  - SLA garantizado: 99.9%

## 🔐 Seguridad y cumplimiento

- **ISO 27001**: Controles de seguridad implementados (MFA, cifrado, logs)
- **ISO 27005**: Análisis de riesgos y tratamiento
- **BCP/DRP**: Planes de continuidad y recuperación ante desastres
- **RTO/RPO definidos**:
  - Servidor BD Principal: RTO 1h, RPO 15min
  - LMS (Moodle): RTO 4h, RPO 1h
  - Plataforma de Pagos: RTO 2h, RPO 15min

## 📋 Inventario de hardware y software

### Hardware principal
| Equipo | Modelo | Especificaciones | Ubicación |
|--------|--------|------------------|-----------|
| Servidor BD Principal | Dell PowerEdge R740 | 2x Xeon Gold, 256GB RAM, 8TB SSD | Rack A1 |
| Servidor Réplica | Dell PowerEdge R740 | 2x Xeon Gold, 256GB RAM, 8TB SSD | Rack A2 |
| Servidor Autenticación | HP ProLiant DL360 Gen10 | Xeon Silver, 64GB RAM, 2TB SSD | Rack A3 |
| NAS Backup | Synology RS2421+ | 12 bahías, 48TB usable | Rack A4 |

### Software principal
| Software | Tipo | Licencias | Costo Anual |
|----------|------|-----------|-------------|
| PostgreSQL | DBMS | Open Source | $0 |
| Active Directory | Autenticación | 50 usuarios | $1,200 |
| Duo Security MFA | Seguridad | 50 usuarios | $1,800 |
| AWS Services | Cloud | Pay-as-you-go | $68,400 |

## ⚙️ Automatización de respaldos

Script en Bash para backup incremental de PostgreSQL:

- ✅ Backup completo diario (00:00)
- ✅ Backup incremental cada 15 minutos (cumple RPO)
- ✅ Cifrado AES-256 antes de subir a la nube
- ✅ Sincronización a AWS S3 Glacier
- ✅ Rotación automática (retención 7 días)
- ✅ Verificación de integridad y notificaciones de errores

## 🔄 Protocolo de escalamiento ante fallos

| Nivel | Quién Reporta | Quién Responde | Tiempo | Acciones |
|-------|--------------|----------------|--------|----------|
| Nivel 1 | Zabbix/Usuario | Técnico Soporte | < 2h | Troubleshooting básico |
| Nivel 2 | Ticket P2 | Admin Sistemas | < 30min | Análisis logs, ajustes |
| Nivel 3 | Ticket P1 | Jefe Centro Cómputo | < 10min | Activación failover |
| Nivel 4 | Incidente catastrófico | CTO + Comité | Inmediato | Activación BCP |

## 📄 Documentación adjunta

- Script de backup automatizado (Bash)
- Bitácora de mantenimiento (registro de incidencias)
- Diagrama de red (topología)
- Inventario de hardware y software
- Plan de Continuidad del Negocio (BCP)
- Plan de Recuperación ante Desastres (DRP)

## 👤 Autor

**Nelson Fabricio Bodero Pin**  
🔧 Tecnólogo en Redes | Estudiante de Ingeniería en Sistemas Inteligentes  
📧 fabriciobodero@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/nelson-fabricio-bodero-pin-70b8b485)  
🐙 [GitHub](https://github.com/nbodero-netizen)  
📅 Proyecto realizado en 2025
