# Patito Online Judge: pruebas E2E con Selenium

[English](README.md) · Español

Pruebas automatizadas de extremo a extremo (E2E) para el [juez virtual Patito](https://github.com/OnlineJudgeBo/patito-client-web): la web de estudiantes y el [panel de administración](https://github.com/OnlineJudgeBo/patito-admin-front). Usa Java, Selenium WebDriver y Cucumber (BDD), con el patrón **Page Object Model**.

## Requisitos

- Java 11 o superior (mejor 17 o 21).
- El stack de Patito corriendo en local, por ejemplo con [`patito-production-deploy`](https://github.com/OnlineJudgeBo/patito-production-deploy): web en <http://localhost:8082/oj/> y panel en <http://localhost:8083/admin/>. Las URLs se cambian en `src/test/resources/application.properties`.

Para empezar con una base limpia, `scripts/reset-test-db.sh` borra y vuelve a crear la base `jol` del contenedor `patito-db` con los datos de prueba de `scripts/database/`. No lo corras contra una base real.

## Ejecutar

```bash
./gradlew executeBDDTests                     # todos los escenarios
./gradlew executeBDDTests -Dtags="@smoke"     # solo un tag
./gradlew executeBDDTests -Denv=dev           # ambiente de application.properties (por defecto dev)
./gradlew reExecuteBDDTests                   # repite los escenarios que fallaron
./gradlew checkstyleTest                      # estilo de código
```

Los reportes quedan en `build/reports/cucumber/cucumber.html` y las capturas en `build/reports/screenshots/`.

## Estructura del proyecto

```text
.
├── build.gradle                  dependencias y tareas
├── config/checkstyle/            reglas de Checkstyle
├── scripts/                      base de datos de prueba
└── src/test/
    ├── java/bo/juezvirtual/automation/
    │   ├── config/               lectura de propiedades
    │   ├── driver/               ciclo de vida del WebDriver
    │   ├── pages/                Page Objects (login, problemas, concursos...)
    │   ├── steps/                pasos de Cucumber por módulo y hooks
    │   ├── tests/                clase base
    │   ├── utils/                esperas, datos de usuarios y capturas
    │   └── runners/              runner de Cucumber
    └── resources/
        ├── features/             escenarios en Gherkin
        ├── testcases/            archivos .in para subir casos
        ├── testdata/             usuarios de prueba (JSON)
        └── application.properties
```
