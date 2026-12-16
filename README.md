# Projeto RiseBR — Dados do cliente Android

Este repositório hospeda o pacote público de dados usado pelo launcher Android do Campina Roleplay. O APK consulta o manifesto [`data.json`](https://raw.githubusercontent.com/windsonlins8520/projetorisebr/main/data.json), que informa a versão, a URL do pacote, seu tamanho e o SHA-256.

A versão publicada é [`v1.0.0`](https://github.com/windsonlins8520/projetorisebr/releases/tag/v1.0.0). O asset [`game-data.zip`](https://github.com/windsonlins8520/projetorisebr/releases/download/v1.0.0/game-data.zip) tem 1.502.419.778 bytes e SHA-256 `040ea2f6f17e7b9f3012bb9054f717d9fa78a35deff123ca526b49ff4ed4949b`.

Preferências e estado locais do usuário (`SAMP/settings.ini`, `.bc2_estado` e `.bc_dados.json`) foram excluídos do pacote público. O instalador preserva esses arquivos locais e extrai os dados de jogo a partir da pasta `files/` do ZIP.
