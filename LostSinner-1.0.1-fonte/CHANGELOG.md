## 1.0.1 (não testado no jogo)
- Build atualizado para Silksong 1.1.33339 (Sea of Sorrow) e Unity 6000.0.61.
- Bibliotecas do jogo agora vêm do feed silksong-modding (nuget.config).
- Espera os assets carregarem antes de modificar o chefe.
- Proteções contra mudanças em estados, bundles e texturas do jogo.
- Corrige a transição do corte duplo para a investida na fase 2.

# Lost Sinner Changelog

## [1.0.0] - 2025-10-06

### Added

- Make corpse voice also distorted

### Changed

- Unlock all crest slots in save file

## [0.4.1] - 2025-09-18

### Changed

- Slightly modify how asset bundle loading is done (incremental performance boost?)

## [0.4.0] - 2025-09-17

### Added

- Added Thunderstore assets

### Changed

- Increased number of total pins so patterns are consistent
- Made second phase pin delay slightly slower (0.38 seconds vs 0.33 seconds)
- Project structure refactor

### Fixed

- Fixed damage for multihit attacks when Barbed Bracelet is equipped

## [0.3.0] - 2025-09-15

### Changed

- Updated README with links

### Fixed

- Force recycle all prefabs used by boss to prevent NREs
- Force unload manually loaded bundles to prevent load errors

## [0.2.0] - 2025-09-14

### Added
- Increase complexity of pin patterns

### Changed
- Updated some sprites in atlases

## [0.1.0] - 2025-09-12

### Changed
- Adapted to fit actual mod

## [0.0.0] - 2025-08-20

### Added
- Initial project setup