# Kata 3 - Consumo de un servicio web y serialización JSON

## Objetivo de la entrega
El objetivo de esta kata consiste en consumir un servicio API y tratar peticiones con JSON.

## Dependencias y versión de JDK
JDK Version 27

org.json version 20260814
com.google.code.gson version 2.15.0

## Estructura de la entrega y clases principales
```
├── pom.xml
├── src
│   ├── main
│   │   ├── java
│   │   │   ├── Main.java
│   │   │   └── ulpgc
│   │   │       └── software
│   │   │           ├── Fact.java
│   │   │           └── FactManager.java
│   │   └── resources
│   └── test
│       └── java
└── target
    ├── classes
    │   ├── Main.class
    │   └── ulpgc
    │       └── software
    │           ├── Fact.class
    │           ├── FactManager$enumLanguage.class
    │           ├── FactManager$enumType.class
    │           └── FactManager.class
    └── generated-sources
        └── annotations
```

## Enlace al vídeo explicativo de máximo 7 minutos

## Descripción breve de cómo se repitió la kata
Rep-1: Implementación de soporte a distintos idiomas por parte de la API.
Rep-2: Reducción de la clase Fact
Rep-3: Filtro por longitud para el método getFacts

## Evidencias de verificación o pruebas realizadas
