# Práctica: Gestión de Servidores con Ansible

**Estudiante:** Mariely Florian 2025-1184  
**Materia:** Electiva 2

## Objetivo de la práctica
Automatizar la configuración de servidores Linux (Ubuntu 24.04) mediante el uso de Ansible y Docker, gestionando tareas como la creación de directorios, generación de archivos de información y ejecución de comandos condicionales según el sistema operativo.

## Instrucciones de ejecución

1. **Iniciar los servidores:**
   ```bash
   docker compose up -d
   ```  

2. **Ejecutar el playbook de Ansible:**
   ```bash
   docker exec -it server1 ansible-playbook -i /tmp/inventory.ini /tmp/playbook.yml
   ``` 

## Evidencia de ejecución exitosa
![Resultado del Playbook](resultado.png)