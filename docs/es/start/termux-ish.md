---
url: /es/start/termux-ish.md
---

# Instalar x-cmd en Termux e iSH

🎯 Este documento describe cómo instalar `x-cmd` en los entornos Termux de Android e iSH de iOS.

:::warning
El soporte de `x-cmd` para Termux de Android e iSH de iOS todavía está en desarrollo.
:::

## Objetivos

Las razones para iniciar este trabajo:

1. Es un reto
2. Algunos usuarios ya lo han probado y han dado su opinión en las incidencias relacionadas
3. Estos entornos tienen problemas de rendimiento más evidentes, lo que ayuda a evaluarlos y mejorarlos de forma más eficaz

Igual que en los sistemas BSD, la mayoría de las funciones y programas TUI escritos en Shell y AWK funcionan con normalidad. Los problemas se concentran sobre todo en la compatibilidad de ciertos paquetes binarios.

## iOS iSH

iSH es un entorno de shell Linux que funciona en iOS, disponible para descargar en la App Store.

Estado actual:
- La instalación de `pkg` tiene problemas
- Los problemas de rendimiento son evidentes (incluso en un iPhone 14 Pro)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

Termux es un entorno de shell Linux que funciona en Android, disponible para descargar en Google Play Store.

Vota sobre la urgencia de adaptar Termux: [¿Más soporte para Termux?](https://github.com/x-cmd/x-cmd/discussions/218)
