# Colonia / Marcha — Gestor de Temporizadores Simultáneos (v3.1)

Webapp **stand-alone** (un solo `index.html`) mobile-first para gestionar múltiples temporizadores en dos categorías: **Colonia** y **Marcha**.

> Archivos base anteriores: `index.html`, `README.md`. Esta versión combina lo ya documentado con las últimas mejoras funcionales y de UX.

---

## Qué puedes hacer aquí
- Crear tantos temporizadores como quieras en **Colonia** y **Marcha**.
- **Persistencia de ejecución**: si un timer estaba corriendo y recargas, sigue corriendo (guardamos `running` + `targetAt`).
- **Notificaciones** del sistema:
  - Al **primer** finalizado.
  - **Cada 10s** hasta que interactúes (tocar el card, pausar, iniciar de nuevo, cerrar el modal).
- **Audio** + **TTS** (texto a voz) al finalizar:
  - Se fuerza la carga de voces y se hacen dos intentos rápidos para asegurar que **suene en la primera iteración**.
  - La primera iteración de alarma dura **2s** (sonido + destello visual).
- **Responsive** real: los timers se reubican entre contenedores mobile/desktop para que **nunca desaparezcan** al cambiar el tamaño/orientación.

---

## Novedades de v3.1 (sobre v3)

### 1) Ticker de “Próximo evento” en el header
- Muestra **en tiempo real** el temporizador **corriendo** con menor tiempo restante.
- Incluye **categoría**, **nombre** y **hh:mm:ss** en tipografía grande y atrapante.
- Si no hay timers en ejecución: *“Adelante, inicia un timer!”*.
- No es editable; se actualiza cada 500 ms.

### 2) Menú de “Ayuda” colapsable en Colonia
- El configurador **Ayuda (MM:SS)** ahora está dentro de un panel **colapsable** (“Config. Ayuda”), por defecto **cerrado** para no desparejar visualmente con Marcha.
- El valor se **sincroniza** entre mobile/desktop y se **guarda** en LocalStorage (`cm_colonia_help_ms`).

### 3) UX de inputs de Ayuda
- Al **click** o **focus**, se **selecciona todo** el número (igual que en los inputs de timer), para tipeo inmediato.
- Máscara numérica (máx. 99 para minutos, 59 para segundos).

---

## Funcionalidades por categoría (vigentes)

### Colonia
- **Botón Ayuda** visible **solo mientras corre**.
- Al pulsarlo, **reduce** el tiempo restante por el monto configurado (MM:SS).
- Mostrar **“Ayudas ×N”** mientras corre; se reinicia a 0 al iniciar de nuevo o tras finalizar.

### Marcha
- Dos botones **25%** y **50%**, visibles **solo mientras corre**.
- Reducen el tiempo restante del timer en el porcentaje indicado.

---

## Detalles técnicos y almacenamiento

### LocalStorage
- Estado general de timers: `colonia_marcha_timers_v3`
  - Por timer:  
    `name`, `hh`, `mm`, `ss`, `baseHH`, `baseMM`, `baseSS`, `running` (bool), `targetAt` (timestamp ms), `helps` (entero).
- Config global de Ayuda (Colonia): `cm_colonia_help_ms` (milisegundos).
- Permiso de notificaciones (bandera auxiliar): `cm_notify_granted`.

### Audio/TTS
- El **AudioContext** se inicia al primer `pointerdown`.
- Para TTS se usa `speechSynthesis` con **primed voices** y **doble intento** (160–400 ms) para robustecer la primera locución.

### Notificaciones
- Requieren **https** o **http://localhost**. No funcionan al abrir `file://`.
- Se oculta el botón de habilitar notificaciones **solo** si `Notification.permission === 'granted'`.

### Reflow responsive (bug histórico resuelto)
- Al cambiar entre mobile/desktop, se mueve cada `.timer-card` al contenedor visible; no se “pierden” timers.

### Rendimiento
- Guardado al LocalStorage **acelerado** (throttle) con `requestIdleCallback` / `setTimeout`.
- También guardamos cada ~5 s mientras un timer corre.

---

## Cómo ejecutar localmente
El API de notificaciones exige **origen seguro** o localhost.

### Opción 1 — Node
```bash
npx serve .
# abre la URL que imprime (típicamente http://localhost:3000)
