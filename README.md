# ---

**SDP: Sistema de Planeación \- Universidad del Caribe**

El **SDP** es una plataforma web integral diseñada para el Departamento de Planeación de la Universidad del Caribe. Su objetivo principal es optimizar y automatizar la generación de reportes trimestrales, reduciendo la carga administrativa y mejorando la precisión de la información.

## **Tecnologías Utilizadas**

El proyecto emplea un stack moderno y robusto dividido en cuatro capas principales:

| Capa | Tecnologías |
| :---- | :---- |
| **Frontend** | React, TypeScript, Vite, Material UI (MUI) |
| **Backend** | Django, Django Rest Framework, Python |
| **Dashboard** | Apache Superset, Docker |
| **Base de Datos** | PostgreSQL |

## ---

**Estructura del Proyecto**

La arquitectura del repositorio está organizada de forma modular para facilitar el mantenimiento de cada componente:

* **/backend**: Lógica de negocio, API REST y gestión de datos con Django.  
* **/frontend**: Interfaz de usuario interactiva construida con React y TypeScript.  
* **/superset**: Configuración y despliegue de Apache Superset mediante Docker.  
* **/dashboards**: Archivos de metadatos y configuraciones de los tableros visuales.  
* **/querys**: Scripts SQL necesarios para la inicialización de valores y esquemas en la base de datos.

## ---

**🛠️ Requisitos Previos**

Para ejecutar este proyecto localmente, asegúrate de tener instalado:

* Python 3.x  
* Node.js (v18+) & npm/yarn  
* Docker & Docker Compose (para Superset)  
* PostgreSQL

## ---

**Configuración Rápida**

### **1\. Backend**

Bash

cd backend  
python \-m venv venv  
source venv/bin/activate  \# En Windows: venv\\Scripts\\activate  
pip install \-r requirements.txt  
python manage.py migrate  
python manage.py runserver

### **2\. Frontend**

Bash

cd frontend  
npm install  
npm run dev

### **3\. Dashboards (Superset)**

El sistema de visualización corre sobre Docker para garantizar consistencia:

Bash

cd superset  
docker-compose up \-d

## ---

**Visualización de Datos**

El sistema integra **Apache Superset** para la generación de indicadores clave de rendimiento (KPIs), permitiendo a la universidad visualizar el progreso institucional en tiempo real a través de los metadatos almacenados en la carpeta /dashboards.

---

