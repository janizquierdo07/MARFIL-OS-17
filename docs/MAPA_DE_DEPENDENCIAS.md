
# MARFIL OS 17 — Mapa de dependencias

## Plataforma
VoltageOS / Android 17
https://github.com/VoltageOS/manifest
Rama: 17

## Dispositivo
device/xiaomi/sweet
https://github.com/VoltageOS-Devices/device_xiaomi_sweet
Rama: 17.0

## Vendor
vendor/xiaomi/sweet
https://github.com/VoltageOS-Devices/vendor_xiaomi_sweet
Rama: 17.0

## Kernel
kernel/xiaomi/sweet
https://github.com/VoltageOS-Devices/kernel_xiaomi_sm6150
Rama: 17

Configuración localizada:
arch/arm64/configs/vendor/sweet.config

Pendiente:
resolver TARGET_KERNEL_CONFIG y verificar
el proceso de combinación de configuraciones.

## Dependencias adicionales

- device/voltage/sepolicy
- hardware/qcom-caf
- vendor/voltage
- vendor/oneplus/dolby
- vendor/miuicamera-sweet (condicional)

Las ramas exactas deben verificarse antes de integrarlas.

## Árbol común SM6150

No integrar todavía.
No se ha localizado una rama 17 compatible.

## Estado

Mapa inicial de dependencias.
No representa todavía un manifiesto de compilación validado.
