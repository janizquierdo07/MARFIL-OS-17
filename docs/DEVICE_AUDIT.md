
# MARFIL OS 17 — Auditoría del dispositivo

## 1. Identificación

- Proyecto: MARFIL OS 17
- Edición: Sweet Edition
- Fabricante: Xiaomi
- Modelo: Redmi Note 10 Pro
- Número de modelo declarado: M2101K6G
- Codename: sweet
- Región: Global
- RAM: 6 GB
- Almacenamiento: 128 GB
- Arquitectura: arm64-v8a
- Procesador: Qualcomm Snapdragon 732G

## 2. Sistema instalado durante la auditoría

- Android reportado: 17
- SDK: 37
- Tipo de compilación: user
- Fingerprint del sistema:
  Xiaomi/custom_sweet/sweet:17/CP2A.260605.016/eng.ci:user/release-keys
- Fingerprint del vendor:
  Redmi/sweet_global/sweet:13/TKQ1.221013.002/V14.0.9.0.TKFMIXM:user/release-keys
- Parche de seguridad reportado: 2026-11-01
- Particiones dinámicas: true
- Sistema actual declarado por el usuario: PixelOS

## 3. Recuperación y bootloader

- Recovery: OrangeFox
- Versión exacta: pendiente de confirmar
- Bootloader: el usuario declara que está desbloqueado mediante Mi Unlock.
- ro.boot.flash.locked: 1
- ro.boot.vbmeta.device_state: locked
- ro.boot.verifiedbootstate: green

IMPORTANTE:
Existe una contradicción entre el estado de desbloqueo declarado
por el usuario y las propiedades reportadas por Android.
Debe verificarse mediante una fuente independiente antes de
preparar cualquier procedimiento de instalación.

## 4. Información pendiente

- Modelo y variante exactos del firmware.
- Estado real del bootloader.
- Versión de OrangeFox.
- Mapa de particiones.
- Esquema A/B o A-only.
- Versión y procedencia del kernel.
- Compatibilidad de vendor y firmware con Android 17.
- Disponibilidad de árboles AOSP específicos para sweet.

## 5. Reglas de seguridad

1. No flashear compilaciones no verificadas.
2. No modificar particiones sin conocer su estructura.
3. No sustituir firmware sin comprobar compatibilidad.
4. Mantener una copia de seguridad recuperable.
5. Verificar integridad SHA-256 de los artefactos.
6. Comprobar que cada paquete corresponda exclusivamente
   al dispositivo sweet.

## 6. Estado de auditoría

Estado: PARCIAL.

Los datos anteriores proceden de las propiedades compartidas
por el usuario. Los componentes de hardware, firmware,
particiones y recuperación todavía requieren verificación.

MARFIL OS 17 no dispone todavía de una compilación instalable.
