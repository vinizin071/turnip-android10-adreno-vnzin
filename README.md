# Turnip Android 10 — Adreno Project

Projeto experimental para disponibilizar builds do driver gráfico **Mesa Turnip** voltados a dispositivos Android 10 com GPU Qualcomm Adreno.

## Build de referência

- **Sistema:** Android 10
- **Arquitetura:** ARM64 (aarch64)
- **GPU de referência:** Adreno 630
- **Dispositivo testado:** Samsung Galaxy S9+ (Snapdragon 845)
- **Base de teste:** renderização de mapas, personagens e transformações funcionando, com redução significativa de glitches.

## Downloads

Os arquivos de driver serão publicados na aba **Releases** deste repositório. Use somente pacotes identificados como compatíveis com seu dispositivo e método de instalação.

## Aviso

Este projeto é experimental e não é uma distribuição oficial da Qualcomm, Google ou Mesa. Compatibilidade, estabilidade e desempenho podem variar conforme a GPU, versão do Android, ROM, kernel e aplicativo utilizado.

Faça backup antes de substituir qualquer driver. Não instale arquivos destinados a outra arquitetura ou GPU. Se ocorrerem falhas, restaure o driver original do dispositivo.

## Créditos

- [Mesa 3D](https://www.mesa3d.org/) — projeto de código aberto que inclui o driver Turnip.
- Comunidade Mesa/Turnip e contribuidores relacionados.

Consulte os termos de licença dos componentes incluídos em cada pacote.
