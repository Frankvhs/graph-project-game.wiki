# Sprites Convention

## Estructura de Archivos

### Formato de Nomenclatura
```
[entidad]/[estado]_[direccion]_[indice].png
```

### Componentes de la Estructura:
- **`[entidad]`**: Tipo de personaje o objeto (ej: `player`, `slime`, `ghost`, `npc_01`)
- **`[estado]`**: Acción que realiza la entidad (ej: `idle`, `walk`, `attack`)
- **`[direccion]`**: Orientación del sprite (ej: `left`, `right`, `up`, `down`)
- **`[indice]`**: Número secuencial para frames de animación (ej: `01`, `02`, `03`)

---

## Estados de Animación para Personajes

### Estados Principales Definidos:

#### 🛑 **idle** - Estado de Reposo
- **Descripción**: Personaje quieto sin movimiento
- **Características**: 
  - Incluye animaciones sutiles (respiración, movimientos AFK)
  - Mantiene la pose natural del personaje
  - Transición suave hacia otros estados

#### 🚶 **walk** - Estado de Movimiento
- **Descripción**: Personaje en desplazamiento
- **Características**:
  - Ciclo de animación para caminar/correr
  - Variaciones según dirección
  - Múltiples frames para fluidez

---

## 🧭 Sistema de Direcciones

### Subestados Direccionales
Cada estado principal puede combinarse con direcciones específicas:

| Estado | Direcciones Disponibles | Ejemplos |
|--------|------------------------|----------|
| `idle` | `left`, `right`, `up`, `down` | `idle_left`, `idle_up` |
| `walk` | `left`, `right`, `up`, `down` | `walk_left`, `walk_down` |

### Propósito:
- Mantener coherencia visual en la orientación del personaje
- Facilitar transiciones entre movimientos
- Mejorar la experiencia de juego

---

## Ejemplo de `player/`

```
assets/graphics/sprites/player/
├── idle_left_01.png
├── idle_left_02.png
├── idle_right_01.png
├── idle_right_02.png
├── idle_up_01.png
├── idle_up_02.png
├── idle_down_01.png
├── idle_down_02.png
├── walk_left_01.png
├── walk_left_02.png
├── walk_left_03.png
├── walk_right_01.png
├── walk_right_02.png
├── walk_right_03.png
├── walk_up_01.png
├── walk_up_02.png
├── walk_up_03.png
├── walk_down_01.png
├── walk_down_02.png
└── walk_down_03.png
```

### Flujo de Trabajo:
1. Identificar la entidad (`player`, `enemy_01`, etc.)
2. Determinar el estado actual (`idle`, `walk`, etc.)
3. Seleccionar dirección según input del usuario (si aplica)
4. Ciclar entre los frames correspondientes

---

## Otras consideraciones

### Expansión Futura:
- Nuevos estados: `attack`, `jump`, `death`
- Estados especiales: `idle_hurt`, `walk_slow`

### Tips
- Mantener numeración consistente en los índices
- Usar misma cantidad de frames para animaciones similares
- Documentar cualquier excepción a la convención