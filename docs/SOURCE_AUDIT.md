
# MARFIL OS 17 — Source Audit

## Objetivo

Evaluar fuentes abiertas para Xiaomi Redmi Note 10 Pro (sweet).

## Base Android

- Proyecto de referencia: VoltageOS
- Rama de manifiesto: 17
- Referencia AOSP declarada: android-17.0.0_r1
- Estado: localizada, pendiente de compilación.

## Device Tree

Repositorio:
https://github.com/VoltageOS-Devices/device_xiaomi_sweet

Rama investigada: 17.0

Estado: localizada.
Compatibilidad completa: pendiente de auditoría.

## Kernel

Repositorio:
https://github.com/VoltageOS-Devices/kernel_xiaomi_sm6150

Estado: localizado.
Configuración de sweet: pendiente de verificar.
Versión y configuración de kernel: pendientes.

## Vendor

Repositorio:
https://github.com/VoltageOS-Devices/vendor_xiaomi_sweet

Estado: localizado.
Blobs y dependencias: pendientes de verificar.
Compatibilidad con firmware instalado: pendiente.

## Dependencias comunes

Repositorio:
https://github.com/VoltageOS-Devices/device_xiaomi_sm6150-common

Estado: localizado.
Rama Android 17: pendiente de confirmar.

## Criterios de aceptación

1. Confirmar ramas compatibles entre componentes.
2. Verificar procedencia y licencias.
3. Revisar dependencias del manifiesto.
4. Confirmar compatibilidad con firmware de sweet.
5. Comprobar compilación sin errores.
6. Realizar pruebas antes de generar un ZIP instalable.

## Estado general

INVESTIGACIÓN INICIAL.

No se han integrado todavía estas fuentes en MARFIL OS.
No existe una compilación instalable.

## Resultados de revisión técnica

### Device Tree
Repositorio: VoltageOS-Devices/device_xiaomi_sweet
Rama: 17.0
Estado: localizada.

### Vendor
Repositorio: VoltageOS-Devices/vendor_xiaomi_sweet
Rama: 17.0
Estado: localizado. Blobs pendientes de revisión.

### Device Tree común
Repositorio: VoltageOS-Devices/device_xiaomi_sm6150-common
Rama visible: 16.2
Estado: no validado para Android 17.
No integrar hasta localizar una rama compatible.

### Kernel
Repositorio: VoltageOS-Devices/kernel_xiaomi_sm6150
Estado: repositorio localizado.
Configuración específica para sweet: no confirmada.

### Conclusión
No existe todavía una combinación de fuentes
completamente validada para MARFIL OS 17.

Siguiente tarea:
identificar el kernel y el árbol común correctos,
verificar dependencias y preparar el manifiesto
de compilación.
