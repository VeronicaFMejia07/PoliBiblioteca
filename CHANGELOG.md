# Changelog

Todos los cambios relevantes de PoliBiblioteca se documentan aquí.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y versionado según [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

## [3.0.0] - 2026-12-03
### Added
- Pipeline de GitLab CI (`.gitlab-ci.yml`) con etapas build, test y publish (`0c8ef41`).
- Generación del `.env` con `DB_PATH` dentro del job de pruebas (`b1d4994`).
- Publicación de las imágenes `poli-biblioteca-api` y `poli-biblioteca-frontend`
  en GitLab Container Registry y Docker Hub (`c2c09b6`).
### Fixed
- Rutas de los Dockerfile en GitLab CI: `backend/api` y `frontend` (`9c087e3`).
- Prueba controlada: se comentó `DB_PATH` en el backend para provocar un
  pipeline fallido (`3ca21ce`) y se corrigió (`5d93af1`).

## [2.0.0] - 2026-11-19
### Added
- `jenkins/Dockerfile` con la imagen de Jenkins (`7a1a725`).
- `Jenkinsfile` con la configuración del pipeline (`13520c8`).
- Prueba de guardar y leer un libro en el Jenkinsfile (`49f3f8a`).
### Changed
- Cambio del nombre de la aplicación (`406d9d5`).
### Fixed
- Prueba controlada: se rompió el Jenkinsfile (`a700f09`) y se corrigió (`bdeb592`).

## [1.1.0] - 2026-11-05
### Added
- Pipeline de CI en GitHub Actions (`38d746e`).
### Fixed
- Prueba controlada: se forzó un fallo del pipeline (`850a00e`) y se corrigió (`ac112c1`).

## [1.0.0] - 2026-11-05
### Added
- Estructura de carpetas del proyecto (`4b38223`).
- Frontend en Angular (`5d0dc98`) con interfaz y lógica para registrar libros (`287c0db`).
- Proxy del frontend hacia la API (`d391e27`).
- Backend en FastAPI (`283a567`) con base de datos SQLite (`c918dde`).
- Dockerfile del frontend (`28135fd`) y del backend (`57a3390`).
- Plantilla `.env` y README (`891edd0`).
- `docker-compose.yml` con healthcheck y volumen persistente (`6ffee2a`).

[Unreleased]: https://github.com/VeronicaFMejia07/PoliBiblioteca/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/VeronicaFMejia07/PoliBiblioteca/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/VeronicaFMejia07/PoliBiblioteca/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/VeronicaFMejia07/PoliBiblioteca/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/VeronicaFMejia07/PoliBiblioteca/releases/tag/v1.0.0