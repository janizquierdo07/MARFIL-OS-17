
# MARFIL OS 17 — Build Strategy

## 1. Objetivo

Desarrollar una ROM independiente basada en AOSP para
Xiaomi Redmi Note 10 Pro, codename sweet.

## 2. Filosofía de desarrollo

- Desarrollo desde AOSP.
- No utilizar PixelOS como base.
- Priorizar estabilidad y autonomía.
- Evitar overclock agresivo.
- Mantener compatibilidad con el hardware original.
- Utilizar herramientas gratuitas y de código abierto.

## 3. Arquitectura del proyecto

Componentes necesarios:

- Device tree: configuración específica de sweet.
- Vendor: bibliotecas y componentes propietarios compatibles.
- Kernel: código fuente compatible con el dispositivo.
- Hardware: HAL y componentes de funcionamiento.
- Product configuration: definición de MARFIL OS.

## 4. Entorno de compilación

Sistema recomendado: Linux x86-64.

Herramientas previstas:

- Git
- Repo
- Python
- Java según requisitos de la rama AOSP
- Android build system
- GNU Make
- Herramientas de compilación compatibles

La compilación en la nube deberá utilizar recursos gratuitos.
No se garantiza que los límites gratuitos permitan completar
una compilación Android completa.

## 5. Fases

1. Investigar disponibilidad de fuentes AOSP.
2. Auditar device tree, vendor y kernel.
3. Definir configuración marfil_sweet.
4. Preparar entorno de compilación.
5. Integrar MARFIL UI.
6. Incorporar aplicaciones compatibles.
7. Compilar y corregir errores.
8. Probar estabilidad y hardware.
9. Preparar instalador OrangeFox.
10. Verificar integridad y recuperación.

## 6. Google Fotos

Preferencias:

- Calidad de copia: Original.
- Copia automática por Wi-Fi.
- Copia automática por datos móviles.

El almacenamiento disponible depende de las condiciones
oficiales de la cuenta Google.

## 7. Seguridad

No generar ni distribuir paquetes de instalación hasta
verificar compatibilidad, particiones, firmware y recuperación.

## 8. Estado

Estado actual: PLANIFICACIÓN TÉCNICA.
No existe todavía una compilación instalable.
