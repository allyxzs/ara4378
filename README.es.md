# 🎙️ ARA 4378 · Guía · Detrás de cámaras

[![CI](https://github.com/allyxzs/ara4378/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4378/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara4378/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara4378/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara4378/)

## Acerca de
Agente local-first y trilingüe para **Detrás de cámaras** en el rol de **Guía**. Registra momentos y arma la retrospectiva.

- 🎙️ Diario de rodaje
- 🎙️ Lista de utilería
- 🎙️ Continuidad
- 🎙️ Fiesta de cierre

## Captura
![ARA 4378 screenshot](docs/screenshot.png)

## Demostración
![ARA 4378 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Herramienta educativa: no descarga ni redistribuye obras protegidas.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara4378.cr` with specs in `spec/ara4378_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
