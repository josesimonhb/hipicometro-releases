# Hipicómetro Releases

Repositorio público destinado **exclusivamente a lanzamientos oficiales** de **Hipicómetro Mobile** (APK firmado y archivo `version.json`).

> No contiene código fuente, credenciales ni datos reales.

## URL estable de consulta

La aplicación en la tablet consulta la última versión publicada en:

```text
https://github.com/josesimonhb/hipicometro-releases/releases/latest/download/version.json
```

## Formato de `version.json`

```json
{
  "version": "1.0.0",
  "versionCode": 1,
  "apkUrl": "https://github.com/josesimonhb/hipicometro-releases/releases/download/v1.0.0/hipicometro-1.0.0.apk",
  "sha256": "<hash-sha256-del-apk-en-minusculas>",
  "notes": "Resumen breve de cambios de esta versión.",
  "mandatory": false,
  "releasedAt": "2026-12-18T00:00:00Z"
}
```

### Descripción de campos

- `version`: versión visible (formato semántico `X.Y.Z`).
- `versionCode`: entero incremental (`1`, `2`, `3`…) que debe coincidir con el `versionCode` de Android. La app compara este valor para detectar actualizaciones.
- `apkUrl`: URL directa de descarga del `.apk` firmado adjunto al Release.
- `sha256`: hash SHA-256 en hexadecimal (minúsculas) para verificar la integridad del APK antes de abrir el instalador.
- `notes`: notas breves que verá el usuario en el aviso de actualización.
- `mandatory`: `true` si la actualización es obligatoria, `false` si es opcional.
- `releasedAt`: fecha/hora ISO-8601 de publicación.

## Cómo publicar una nueva versión manualmente

1. Compila y firma el APK release en tu equipo (`hipicometro-X.Y.Z.apk`), incrementando `version` y `versionCode`.
2. Calcula su checksum SHA-256:
   ```bash
   sha256sum hipicometro-X.Y.Z.apk
   ```
3. Actualiza `version.json` con la nueva `version`, `versionCode`, `apkUrl`, `sha256`, `notes`, `mandatory` y `releasedAt`.
4. En GitHub, abre **Releases → Draft a new release**.
5. Crea el tag **`vX.Y.Z`** (por ejemplo `v1.0.0`) y completa el título y descripción.
6. Adjunta ambos archivos:
   - `hipicometro-X.Y.Z.apk`
   - `version.json`
7. Marca el Release como *latest* y haz clic en **Publish release**.

## Regla crítica de firma

Firma **todas** las versiones del APK con el **mismo keystore**. Si cambia la firma, Android no permitirá actualizar encima y obligará a desinstalar la app (perdiendo la base de datos SQLite local).
