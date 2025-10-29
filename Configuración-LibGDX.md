## 📋 Prerrequisitos
- Java JDK 17 o superior
- Git
- IDE (VS Code recomendado)

## 🚀 Configuración Rápida

### 1. Clonar Proyecto
```bash
git clone https://github.com/Frankvhs/graph-project-game.git
cd graph-project-game
./gradlew.bat o ./gradlew desktop:run
```

### 2. Posibles Errores

### Error: "Unable to download toolchain"
#### En gradle.properties:
```bash
org.gradle.java.installations.auto-download=false
```

### Error: Gradle Build Failed
```bash
./gradlew clean
./gradlew --refresh-dependencies
```


- 📋 [Estado del Proyecto](Estado-del-Proyecto) - Progreso y roadmap

## 📁Estructura
```text
graph-project-game/
├── core/          # Lógica principal
├── lwjgl3/        # Módulo escritorio  
├── assets/        # Recursos
└── build.gradle   # Configuración
```

### Flujo de inicialización del proyecto

1. Se utilizó como guía la [documentación de LibGDX](https://libgdx.com/wiki/)
2. El proyecto se inicializará con la [herramienta indicada por la documentación](https://github.com/libgdx/gdx-liftoff/releases/tag/v1.14.0.0).
3. [WIP]...