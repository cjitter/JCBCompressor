# Changelog

## 1.0.1
### Added
- Caché interna de parámetros Gen y helpers APVTS ↔ Gen para sincronización segura (`rebuildGenParameterLookup`, `enqueueAllParametersForAudioThread`, `pushGenParamByName`).

### Changed
- Restauración de estado ahora sincroniza todos los parámetros con Gen mediante un único encolado seguro.
- La carga de presets envía los valores al motor DSP usando `pushGenParamByName`, eliminando escrituras directas a Gen.
- Clamps mínimos coherentes aplicados a `d_ATK` y `e_REL` en carga de estado y presets.
- Flujo de sincronización interno consolidado para mayor estabilidad.

### Removed
- Código heredado relacionado con sincronización manual y escrituras antiguas a Gen que ya no correspondían al plugin.

## 1.0.0
- Versión inicial.