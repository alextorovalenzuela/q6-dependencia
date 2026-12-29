# Q6 - OWASP Dependency-Check

## 1. Descripción del proyecto

Proyecto práctico orientado a la identificación y corrección de vulnerabilidades en dependencias de software mediante **OWASP Dependency-Check** y Gradle.

El objetivo es realizar un análisis de composición de software (SCA), identificar bibliotecas vulnerables, actualizar sus versiones y verificar que las vulnerabilidades detectadas hayan sido corregidas.

## 2. Tecnologías utilizadas

- Java 25
- Gradle
- OWASP Dependency-Check 13.1.0
- Apache Commons Configuration
- Apache Commons Lang
- Apache Commons Text
- JUnit 5 (configurado, sin pruebas automatizadas implementadas)

## 3. Configuración de OWASP Dependency-Check

Se integró el plugin de OWASP Dependency-Check en `build.gradle`.

```groovy
plugins {
    id 'java'
    id 'org.owasp.dependencycheck' version '13.1.0'
}
```

Se configuró un umbral de seguridad CVSS de 7.0 y el uso de una API Key de NVD mediante una variable de entorno:

```groovy
dependencyCheck {
    failBuildOnCVSS = 7.0

    nvd {
        apiKey = System.getenv('NVD_API_KEY') ?: ''
        delay = 4000
    }
}
```

Esta configuración permite que la tarea falle cuando se detectan vulnerabilidades que alcanzan el umbral establecido.

## 4. Diagnóstico inicial

En el primer análisis se identificaron cuatro vulnerabilidades en dos dependencias.

| Dependencia | Versión inicial | Vulnerabilidades |
|---|---|---:|
| commons-configuration2 | 2.8.0 | 3 |
| commons-lang3 | 3.12.0 | 1 |

### Vulnerabilidades identificadas

- CVE-2024-29131
- CVE-2024-29133
- CVE-2026-45205
- CVE-2025-48924

El análisis inicial terminó con el resultado:

```text
Found 4 vulnerabilities in project q6-dependencia

BUILD FAILED
```

La ejecución falló debido a que se detectó una vulnerabilidad cuyo CVSS superaba el umbral configurado.

## 5. Solución aplicada

Se actualizaron las dependencias vulnerables y se utilizaron restricciones de versiones de Gradle para controlar dependencias transitivas.

### Versiones iniciales y finales

| Dependencia | Versión inicial | Versión final |
|---|---|---|
| commons-configuration2 | 2.8.0 | 2.15.0 |
| commons-lang3 | 3.12.0 | 3.18.0 |
| commons-text | 1.10.0 | 1.10.0 |

Se utilizaron restricciones `constraints` para controlar las versiones transitivas:

```groovy
constraints {
    implementation('org.apache.commons:commons-lang3:3.18.0') {
        because 'Fix CVE-2025-48924'
    }

    implementation('org.apache.commons:commons-text:1.10.0') {
        because 'Fix CVE-2022-42889 (Text4Shell)'
    }
}
```

También se actualizó la dependencia directa `commons-configuration2` a la versión 2.15.0.

## 6. Resultados del análisis

Después de aplicar las correcciones, se volvió a ejecutar OWASP Dependency-Check.

Comando utilizado:

```powershell
.\gradlew.bat dependencyCheckAnalyze
```

Resultado:

```text
Found 0 vulnerabilities in project q6-dependencia

BUILD SUCCESSFUL
```

El análisis final no identificó vulnerabilidades conocidas aplicables en las dependencias detectadas.

Este resultado no garantiza la ausencia absoluta de vulnerabilidades, sino que no se encontraron vulnerabilidades conocidas aplicables durante el análisis.

## 7. Ejecución del análisis

Para ejecutar el análisis de seguridad:

```powershell
.\gradlew.bat dependencyCheckAnalyze
```

Para visualizar el árbol de dependencias:

```powershell
.\gradlew.bat dependencies --configuration runtimeClasspath
```

Para investigar una dependencia específica:

```powershell
.\gradlew.bat dependencyInsight --dependency commons-lang3 --configuration runtimeClasspath
```

Para compilar el proyecto:

```powershell
.\gradlew.bat clean build
```

## 8. Resultado de compilación

Se ejecutó correctamente la compilación del proyecto:

```text
BUILD SUCCESSFUL
```

Durante la ejecución Gradle informó:

```text
> Task :test NO-SOURCE
```

Esto significa que no se encontraron pruebas automatizadas para ejecutar. La compilación y construcción del proyecto finalizaron correctamente.

## 9. Informe generado

OWASP Dependency-Check genera un informe HTML en:

```text
build/reports/dependency-check-report.html
```

Este informe permite consultar las dependencias analizadas, vulnerabilidades identificadas, identificadores CVE y puntuaciones CVSS.

## 10. Evidencias

Las evidencias del ejercicio se encuentran en la carpeta `evidence/`.

Incluyen:

- Árbol de dependencias después de las correcciones.
- Análisis de dependencias específicas mediante `dependencyInsight`.
- Resultado del análisis final de OWASP Dependency-Check.
- Resultado de compilación del proyecto.

El diagnóstico inicial y las vulnerabilidades identificadas se document