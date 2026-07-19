# Spring Boot Template Repository

Repositorio base utilizado como plantilla para la creación automática de proyectos Spring Boot mediante GitHub Actions.

Esta plantilla permite generar automáticamente la estructura inicial de un proyecto Spring Boot utilizando como referencia el nombre del repositorio creado.

El objetivo principal es estandarizar la creación de nuevos proyectos, evitando configuraciones manuales repetitivas y asegurando una estructura inicial homogénea.

---

# Características

Al crear un nuevo repositorio utilizando esta plantilla, GitHub Actions genera automáticamente:

* Clase principal de Spring Boot.
* Clase inicial de pruebas.
* Estructura de paquetes Java.
* Configuración inicial de `application.yaml`.
* Actualización automática del archivo `pom.xml`.
* Organización inicial basada en arquitectura por capas.

La estructura generada incluye:

```
controller
service
repository
model
dto
config
exception
```

---

# Tecnologías utilizadas

* Java 17+
* Spring Boot
* Maven
* GitHub Actions

---

# Requisitos previos

Antes de utilizar esta plantilla es necesario tener instaladas las siguientes herramientas:

* Java JDK 17 o superior.
* Apache Maven.
* Git.
* Cuenta con permisos para crear repositorios desde GitHub Template Repository.

---

# Instalación y configuración de Java

Validar la instalación:

```bash
java -version
```

Ejemplo esperado:

```text
java version "17.x.x"
```

Se recomienda utilizar Java 17 o superior para garantizar compatibilidad con las versiones actuales de Spring Boot.

---

# Instalación y configuración de Maven

Validar la instalación:

```bash
mvn -version
```

Ejemplo esperado:

```text
Apache Maven 3.9.x
Java version: 17.x.x
```

---

# Instalación manual de Maven

Descargar Maven desde:

```
https://maven.apache.org/download.cgi
```

Extraer el contenido en una ubicación local.

Ejemplo Windows:

```
C:\apache-maven-3.9.x
```

Crear variable de entorno:

```
MAVEN_HOME=C:\apache-maven-3.9.x
```

Agregar al PATH:

```
%MAVEN_HOME%\bin
```

Validar nuevamente:

```bash
mvn -version
```

---

# Clonar el repositorio plantilla

Para descargar la plantilla:

```bash
git clone https://github.com/<organizacion>/<repositorio-template>.git
```

Ingresar al proyecto:

```bash
cd <repositorio-template>
```

Validar la compilación:

```bash
mvn clean install
```

---

# Configurar repositorio como Template Repository

Para utilizar este repositorio como plantilla de GitHub se debe habilitar la opción Template Repository.

## Pasos

Ingresar al repositorio en GitHub.

Seleccionar:

```
Settings
```

Luego:

```
General
```

Buscar:

```
Template repository
```

Activar:

```
☑ Template repository
```

Guardar cambios.

Después de habilitarlo aparecerá la opción:

```
Use this template
```

Esta opción permitirá crear nuevos repositorios basados en esta estructura.

---

# Crear un nuevo proyecto utilizando la plantilla

Ejemplo:

Repositorio plantilla:

```
springboot-template
```

Nuevo proyecto:

```
springboot-user-service
```

Proceso:

1. Seleccionar:

```
Use this template
```

2. Crear el nuevo repositorio.

3. GitHub copiará automáticamente:

```
.github
src
pom.xml
README.md
```

El workflow de GitHub Actions iniciará automáticamente la generación de la estructura.

---

# Primer ejecución del Workflow de GitHub Actions

Cuando un repositorio es creado por primera vez utilizando esta plantilla, el primer workflow puede fallar.

Este comportamiento es esperado.

La razón es que GitHub crea nuevos repositorios con permisos restringidos para GitHub Actions.

El workflow necesita permisos de escritura porque realiza:

```
git add .
git commit
git push
```

para guardar la estructura generada automáticamente.

---

# Configurar Workflow Permissions

Dentro del nuevo repositorio:

Ingresar a:

```
Settings
```

Después:

```
Actions
```

Luego:

```
General
```

Buscar:

```
Workflow permissions
```

Cambiar:

```
Read repository contents permission
```

por:

```
Read and write permissions
```

Debe quedar:

```
☑ Read and write permissions
```

Guardar cambios.

---

# Ejecutar nuevamente el Workflow

Después de cambiar los permisos:

1. Ir al repositorio.

2. Seleccionar:

```
Actions
```

3. Abrir el workflow:

```
Initialize Spring Boot Structure
```

4. Entrar a la ejecución que falló.

5. Seleccionar:

```
Re-run jobs
```

o:

```
Re-run failed jobs
```

Después de esto GitHub Actions tendrá permisos suficientes para modificar el repositorio.


# Ejemplo de generación automática

Supongamos que creamos un repositorio:

```
springboot-user-service
```

El workflow obtiene:

```
PROJECT_NAME=user-service
```

y genera:

```
src
├── main
│   ├── java
│   │   └── com
│   │       └── example
│   │           └── user_service
│   │               │
│   │               ├── UserServiceApplication.java
│   │               │
│   │               ├── controller
│   │               ├── service
│   │               ├── repository
│   │               ├── model
│   │               ├── dto
│   │               ├── config
│   │               └── exception
│   │
│   └── resources
│       └── application.yaml
│
└── test
    └── java
        └── com
            └── example
                └── user_service
                    └── UserServiceApplicationTests.java
```

---

# Actualización automática del pom.xml

El workflow modifica automáticamente:

```xml
<groupId>com.example</groupId>
<artifactId>user-service</artifactId>
<name>user-service</name>
```

Cada proyecto generado tendrá su propio identificador basado en el nombre del repositorio.

---

# Ejecutar el proyecto generado

Ingresar al nuevo proyecto:

```bash
cd springboot-user-service
```

Compilar:

```bash
mvn clean install
```

Ejecutar:

```bash
mvn spring-boot:run
```

La aplicación iniciará por defecto en:

```
http://localhost:8080
```

---

# Endpoint inicial generado

La plantilla incluye un controlador inicial:

```
GET /hello
```

Respuesta:

```
Hello World Scaffolding Template
```

Este endpoint solamente sirve como validación inicial de que la aplicación levantó correctamente.

---

# Flujo recomendado de trabajo

## Repositorio plantilla

Este repositorio debe utilizarse únicamente como base.

Los cambios estructurales deben realizarse aquí.

Ejemplo:

Agregar una nueva carpeta:

```
security
```

o modificar configuraciones comunes.

---

## Nuevos proyectos

Los nuevos proyectos deben crearse utilizando:

```
Use this template
```

No se recomienda clonar directamente la plantilla para iniciar nuevos desarrollos.

---

# Consideraciones importantes

* La plantilla solamente afecta proyectos creados posteriormente.
* Los proyectos existentes no reciben cambios automáticamente.
* Cada nuevo repositorio debe realizar la configuración inicial de permisos de GitHub Actions.
* El primer workflow puede fallar hasta habilitar permisos de escritura.

---

# Mantenimiento

Para actualizar la plantilla:

1. Modificar este repositorio.
2. Validar la generación correcta.
3. Crear nuevos proyectos utilizando nuevamente:

```
Use this template
```

Mantener esta plantilla actualizada garantiza una estructura uniforme para todos los proyectos Spring Boot generados.

---

# Crear Personal Access Token (PAT)

## Importante

Además de configurar los permisos de GitHub Actions, es necesario generar un **Personal Access Token (PAT)**.

Este token será utilizado para autenticar las operaciones automáticas realizadas por GitHub Actions.

El PAT permitirá:

* Crear commits automáticos.
* Realizar `git push`.
* Actualizar archivos generados.
* Modificar la estructura del repositorio.

---

# Crear un PAT en GitHub

Ingresar a GitHub:

```
Settings
```

Seleccionar:

```
Developer settings
```

Luego:

```
Personal access tokens
```

Seleccionar:

```
Tokens (classic)
```

Crear:

```
Generate new token
```

Elegir:

```
Generate new token (classic)
```

---

# Permisos requeridos del PAT

Al crear el token habilitar:

## Workflow

Activar:

```
☑ workflow
```

Este permiso permite interacción con GitHub Actions.

---

## Repository permissions

Activar:

```
☑ repo
☑ write:packages
```

Incluye permisos para:

```
repo:status
repo_deployment
public_repo
repo:invite
```

Para repositorios privados se requiere acceso completo al repositorio.

---

# Nombre recomendado del token

Utilizar un nombre descriptivo:

Ejemplo:

```
springboot-template-workflow-token
```

Configurar una fecha de expiración de acuerdo con las políticas de seguridad de la organización.

---

# Guardar el token

GitHub mostrará un valor similar a:

```
ghp_xxxxxxxxxxxxxxxxxxxxx
```

El token solamente será visible una vez.

Guardar el valor en un lugar seguro.

Nunca almacenar el token directamente en el código fuente.

---

# Configuración de usuario Git para GitHub Actions

## Importante

Importante dentro de .github/workflows cambiar esta información por la de su cuenta git.

Dentro del step - name: Commit structure para correcta ejecución:

```bash
git config user.name "YOUR_USER"
git config user.email "YOUR MAIL"
```

---