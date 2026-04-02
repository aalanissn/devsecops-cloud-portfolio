# devsecops-cloud-portfolio
DevSecOps cloud portfolio with CI/CD, IaC (Terraform/Ansible), Azure &amp; multicloud practices.


# Proyecto Cloud en Azure – DevOps / DevSecOps Portfolio

Este repositorio forma parte de mi **portafolio profesional DevOps / DevSecOps**.  
El objetivo es demostrar **conocimiento práctico** en CI/CD, cloud, infraestructura como código y seguridad, utilizando un **tenant propio de Microsoft Azure** y control de versiones en GitHub.

---

## 🎯 Objetivo del Proyecto

Diseñar, desplegar y operar una aplicación web en Azure aplicando prácticas **DevOps y DevSecOps**, integrando:

- Automatización CI/CD
- Infraestructura como Código (IaC)
- Seguridad desde el diseño
- Buenas prácticas de administración cloud
- Preparación para entornos multicloud

El enfoque del proyecto es **operacional y realista**, no únicamente académico.

---

## 🧱 Arquitectura – High Level

🟦 **Cloud Provider**
- Microsoft Azure (tenant propio)

🧰 **DevOps / DevSecOps**
- CI/CD: GitHub Actions y/o Azure DevOps
- Control de versiones: GitHub
- Observabilidad: Azure Monitor (básico)

🏗️ **Infraestructura**
- Terraform (en fases posteriores)
- Automatización de configuración con Ansible

🔐 **Seguridad**
- RBAC (principio de mínimo privilegio)
- Gestión de secretos
- Seguridad integrada al pipeline
- Prácticas alineadas a Kubernetes Security (CKS)

> La arquitectura evoluciona progresivamente conforme avanza el roadmap técnico.

---

## 🗺️ Roadmap del Proyecto

Este repositorio se desarrolla de forma incremental:

- [x] Creación de tenant y suscripción en Azure
- [x] Inicialización del repositorio GitHub
- [ ] Pipeline CI/CD para despliegue automatizado (AZ-400)
- [ ] Despliegue de aplicación web en Azure
- [ ] Administración y configuración de recursos Azure (AZ-104)
- [ ] Infraestructura como código con Terraform
- [ ] Automatización y hardening con Ansible
- [ ] Preparación para seguridad en Kubernetes (CKS)
- [ ] Documentación de decisiones de seguridad

---

## 🎓 Relación con Certificaciones

Este proyecto integra conocimientos prácticos adquiridos en las siguientes certificaciones y laboratorios:

- ✅ **AZ-400 – Designing and Implementing Microsoft DevOps Solutions**
- ✅ **AZ-204 – Azure Developer Associate** (labs y proyectos realizados)
- 🔄 **AZ-104 – Azure Administrator Associate** (en progreso)
- ✅ **OCI Foundations** (aprobada)
- 🔄 **Terraform / Ansible** (roadmap en ejecución)
- 📌 Preparación futura: **CKS (Kubernetes Security)** y **LPIC (Linux Security)**

El foco es **demostrar habilidades reales**, no solo badges de certificación.

---

## 📂 Estructura del Repositorio

/docs
├─ architecture.md
├─ security-decisions.md
└─ lessons-learned.md
/pipelines
└─ ci-cd.yml
/infrastructure
└─ terraform/
/app
└─ (aplicación web – en desarrollo)


> El repositorio se mantiene **vivo y en crecimiento**, reflejando aprendizaje continuo y mejoras progresivas.

---

## 🔐 Seguridad y Buenas Prácticas

Desde el inicio del proyecto se tienen en cuenta:

- Gestión segura de secretos
- Control de acceso basado en roles (RBAC)
- Separación de responsabilidades
- Automatización segura en pipelines
- Documentación de decisiones técnicas y de seguridad

Más detalles en `docs/security-decisions.md`.

---

## 🧠 Filosofía del Proyecto

- Infraestructura **reproducible**
- Automatización antes que operación manual
- Seguridad como parte del pipeline
- Decisiones técnicas documentadas
- Portafolio enfocado a entornos reales de trabajo

---

## 📌 Estado Actual

🚧 Proyecto en construcción  
📈 Actualización progresiva conforme se completan certificaciones, laboratorios y nuevos despliegues.

---

## 👤 Autora

**Alanis S. Mayela Alejandra**  
DevOps / DevSecOps Engineer  
Cloud • CI/CD • IaC • Seguridad • Multicloud

📫 Contacto y más proyectos próximamente
