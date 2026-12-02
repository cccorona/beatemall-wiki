---
layout: page
title: Mecánicas
description: Reloj de simulación a 60 ticks por segundo, pausa y animaciones por ticks en BeatEmAll.
image: /assets/og/home.png
---

## Simulación por ticks

La simulación avanza a 60 ticks por segundo, independiente del framerate y del `timeScale` de Unity. Pausar detiene los ticks de simulación.

## Animación por ticks

Cada animación define cuántos ticks dura cada frame y si se repite (loop). Por eso la velocidad de una animación no depende de la velocidad de render.
