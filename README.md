# Implantación de un Sistema de Recogida de Logs, Correlación y Análisis con ELK

## 📝 Descripción General
Este proyecto forma parte del módulo de "Bastionado de Redes y Sistemas". Consiste en el despliegue y configuración de un entorno de red virtualizado diseñado para la monitorización, recogida y análisis de logs mediante el Stack ELK. La infraestructura integra un servidor web vulnerable por diseño (WordPress), protegido por un firewall local y monitorizado por un Sistema de Detección de Intrusos (IDS). Todos los eventos de sistema, red y alertas de seguridad se envían a una instancia en la nube para su correlación y visualización.

## 🎯 Objetivos
* Desplegar una topología de red simulada utilizando GNS3.
* Configurar un servidor Ubuntu con la pila LAMP y WordPress, asegurando la máquina con políticas restrictivas de iptables.
* Implementar el IDS Snort en modo inline (bridge) para interceptar y analizar el tráfico de red dirigido al servidor web.
* Centralizar la ingesta de logs (Apache, Syslog, Iptables y Snort) desde las máquinas virtuales hacia la nube utilizando Filebeat.
* Crear una consola de búsqueda y correlación en Elastic Cloud para aprender las funcionalidades operativas del producto.

## 🛠️ Tecnologías y Herramientas
* **Virtualización de Redes**: GNS3.
* **Sistemas Operativos**: Máquinas Virtuales Ubuntu Linux.
* **Servicios Web (Pila LAMP)**: Apache, MySQL, PHP, WordPress.
* **Seguridad y Bastionado**: iptables (Firewall), Snort (NIDS).
* **Monitorización y Análisis (SIEM)**: Elastic Cloud Serverless (alojado en AWS), Kibana, Filebeat (Agente de recolección).

## 🗺️ Topología y Arquitectura
El entorno simulado consta de los siguientes componentes interconectados:
* Una **VM Cliente** conectada a un Switch principal para generar tráfico.
* Una **VM con Snort** que actúa como puente transparente (bridge entre las interfaces eth0 y eth1), ubicada estratégicamente entre el switch y el servidor final.
* Una **VM Ubuntu** que aloja la base de datos y la aplicación WordPress.
* Conexión de salida a **Cloud1** para el envío de telemetría a los servidores de Elastic en la nube.

## ⚙️ Detalles de Implementación Destacados
* **Bastionado con iptables**: Se establecieron políticas por defecto DROP para el tráfico de entrada y reenvío, permitiendo exclusivamente tráfico de loopback, conexiones ya establecidas y los puertos necesarios para el servicio: 80 (HTTP), 443 (HTTPS) y 22 (SSH).
* **Monitorización con Snort**: Configurado para ejecutarse como demonio en modo NIDS, monitorizando la red interna y guardando los registros de alertas para su posterior ingesta.
* **Agentes Filebeat**: Se configuraron módulos específicos para leer flujos de archivos clave como `/var/log/apache2/access.log`, `/var/log/syslog`, `/var/log/kern.log` y `/var/log/snort/alert`, etiquetando los eventos y enviándolos autenticados al clúster de Elasticsearch.

## 📄 Documentación Completa
Para profundizar en los comandos exactos de instalación, la configuración detallada de los ficheros y ver capturas del dashboard de Kibana analizando eventos de red y fallos de autenticación, puedes consultar la memoria técnica completa del proyecto:

[Enlace al Informe Técnico en Google Drive](https://docs.google.com/document/d/1gyAKG3GA6oca9_R_xvtRe-0PwITfUTdPJjM-QIzJBMg/edit?usp=sharing)

## ⚠️ Aviso Legal / Ética
*Este proyecto se ha realizado con fines puramente académicos y educativos en un entorno de laboratorio controlado. Las técnicas de monitorización e intrusión documentadas no deben utilizarse en infraestructuras de terceros sin autorización explícita.*
