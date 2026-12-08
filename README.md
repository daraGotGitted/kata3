# Kata 3 - Consumo de un servicio web y serialización JSON

## Objetivo de la entrega
El objetivo de esta kata consiste en consumir un servicio API y tratar peticiones con JSON.

## Cómo compilar y ejecutar
Compilar y ejecutar desde entorno Idea Intellij.

## Dependencias y versión de JDK
JDK Version 27

org.json 20260814<br>
com.google.code.gson 2.15.0<br>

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
Rep-1: Implementación de soporte a distintos idiomas por parte de la API.<br>
Rep-2: Reducción de la clase Fact<br>
Rep-3: Filtro por longitud para el método getFacts<br>

## Evidencias de verificación o pruebas realizadas

Resultado de ejecución

```
[
  {
    "id": 4,
    "fact": "One in every 9000 people is an albino."
  }
]
Random fact: You spend 7 years of your life in the bathroom. 
Fact of the day: In den 1970er Jahren gehörten Bierflaschen zur Ausstattung von Spielzeug-Sets mit Bauarbeitern der Marke Playmobil 
```
