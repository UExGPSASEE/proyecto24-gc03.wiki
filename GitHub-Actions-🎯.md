# Informe de Implementación de GitHub Actions

## 💡 Introducción

Este informe describe el proceso de implementación de **GitHub Actions** para la automatización de la integración continua (CI) en el proyecto, ambos en los repositorios que usan Maven y Next.js. La integración de GitHub Actions en un repositorio Maven causó varios errores, pero posteriormente se resolvieron los problemas y se configuró el flujo de trabajo correctamente para el proyecto de **Next.js**.

El objetivo de esta integración era automatizar tareas clave del ciclo de vida del desarrollo, como la instalación de dependencias y la construcción del proyecto, mejorando así la eficiencia y la calidad del código.

## ⚙️ Proceso de Implementación

### Repositorios de Contenidos y Funcionalidades Extra

Para configurar **GitHub Actions** en estos repositorios con **Maven**, se tuvo que añadir la opción al fichero YAML de `permissions: write-all` y activar el grafo de dependencias en la configuración del repositorio para permitir la compilación correcta.

### Problemas Iniciales con Maven

Cuando se integraron **GitHub Actions** en el repositorio de Usuarios, se experimentaron varios problemas relacionados con la ejecución de los comandos y la gestión de dependencias. En particular, los errores se presentaron durante el proceso de **ejecución de Maven** para la construcción del proyecto, lo que resultó en fallos en el flujo de trabajo. Los problemas incluyeron:

- **Dependencias incompatibles o mal configuradas** en el archivo `pom.xml`, lo que impedía la correcta ejecución del build.
- **Errores de configuración del plugin Maven** que causaban fallos en las etapas de instalación de recursos y pruebas.

### Solución de Problemas y Ajustes

El error al final residía en el uso de caracteres especiales en un fichero clave para la compilación. Para solucionarlo, se eliminaron dichos caracteres en un `bugfix` que después se unió con un `merge` a `main`.

### Verificación de los Resultados

Tras la reconfiguración, se ejecutó el workflow varias veces para verificar que todos los pasos funcionaran correctamente. Esta vez, el flujo de trabajo se ejecutó sin errores, y las tareas de integración continua y automatización del build fueron exitosas. Se validó que el código pasara correctamente por las pruebas automatizadas y que el proyecto se construyera según lo esperado.

## 👥 Implementación en el repositorio de la GUI
Dado que este repositorio se había implementado con Next.js en lugar de Maven, tuvimos que crearnos un archivo YAML completamente distinto para realizar la compilación. En este caso, conseguimos crearlo sin muchos problemas y añadirlo a `main`.

