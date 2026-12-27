# Crystal para TempoTec V3 Blaze (experimental)

Firmware OTA modificado a partir del archivo `v3_analog_2025.upt` proporcionado
por el usuario. Incluye dos cambios:

- Crystal se inicia directamente y se evita el reinicio automático de `sonix_launch`.
- Se desactiva la opción de menú que solicita cambiar a Sonix y se eliminan los
  binarios Sonix independientes del arranque.

## Descarga

Descarga [`v3_crystal_only_fixed.upt`](./v3_crystal_only_fixed.upt) desde este
repositorio (botón **Download raw file**).

SHA-256:

```text
cd0e9969cc55a3b503063652ade68b70286079445100c90afe3f381f93f99b1a
```

## Aviso

**No está probado en un reproductor físico.** La imagen fue reconstruida y se
verificaron sus metadatos y checksum, pero no se ha comprobado la instalación ni
el arranque en el dispositivo. Instálala solo si aceptas el riesgo; conserva
una copia del firmware original y utiliza el método de actualización habitual
del V3 Blaze. No la uses en otros modelos.

El firmware original identifica Crystal OS como GPLv3 y hace referencia a sus
fuentes:

- <https://github.com/iialets/Crystal-OS>
- <https://github.com/carmine-bin/sonix-player-tempotec-v3-blaze>
