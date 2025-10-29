# 🎮 Idea del Juego - Mazmorra por Turnos

## 📖 Sinopsis

**Mazmorra** es un juego de estrategia por turnos donde tomas el rol de un aventurero explorando mazmorras generadas proceduralmente. Cada decisión importa en combates tácticos que requieren planeación y estrategia.

## 🕹️ Jugabilidad Central

### Sistema de Turnos por Fases
- **Fase Jugador**: Planificar, mover y actuar
- **Fase Enemigos**: IA se mueve y ataca inteligentemente
- **Fase Eventos**: Actualizaciones del mundo

### Progresión por Árbol
```tree
Nodo Raíz (Nivel 1)
├── Nodo Bosque (Nivel 2)
│   ├── Claridad Antigua (Nivel 3)
│   └── Templo Olvidado (Nivel 3)
├── Nodo Cuevas (Nivel 2)
│   ├── Abismo Profundo (Nivel 3) [JEFE]
│   └── Minas Abandonadas (Nivel 3)
└── Nodo Ruinas (Nivel 2)
    └── Ciudad Perdida (Nivel 3)
```

### 📈 Escalado por Profundidad
- **Enemigos**: +2 niveles por nodo de profundidad  
- **Recompensas**: +50% oro y experiencia
- **Dificultad**: Ajustada progresivamente

## 🏹 Sistemas Principales

### 🗺️ Generación de Mazmorras
- Salas conectadas con pasillos
- Enemigos, cofres y trampas distribuidos proceduralmente

### ⚔️ Combate Táctico
- Posicionamiento estratégico (flanqueo)
- Diferentes tipos de ataque (cuerpo a cuerpo, distancia)
- Sistema de daño y defensa

### 💰 Economía
- Oro de enemigos y cofres
- Comerciante con pociones y objetos
- Progresión de personaje

## 👥 Personajes

### Jugador
- **Salud**: 100
- **Ataque**: 12
- **Defensa**: 8
- **Movimiento**: 2 casillas/turno

### Enemigos
| Tipo | Movimiento | Daño | Vida |
|------|------------|------|-------|
| Esqueleto | 1 | 8-12 | 40 |
| Orco | 1 | 12-16 | 60 |
| Arquero | 2 | 10-14 | 35 |

## 🎯 Público Objetivo
- Jugadores casuales (20-30 min/sesión)
- Amantes de estrategia por turnos
- Fans de roguelikes y progresión procedural