# TuneDock

旧称 / Former name / Nome anterior: **Akyn Now Playing Dock**

YouTubeで再生中の曲情報を取得し、OBS Studio上へ表示するためのWindows向けツールです。

A Windows tool that displays information about the currently playing YouTube track in OBS Studio.

Uma ferramenta para Windows que exibe no OBS Studio as informações da música reproduzida no YouTube.

---

## Languages

- [日本語](#日本語)
- [English](#english)
- [Português do Brasil](#português-do-brasil)

---

# 日本語

## 概要

TuneDockは、YouTubeで再生中の曲名などを取得し、OBS Studioのカスタムブラウザドックや配信画面へ表示するためのツールです。

主な機能：

- YouTubeで再生中の曲情報を取得
- OBS Studioのカスタムブラウザドックとして使用
- ブラウザーソースに曲名とサムネイルを表示
- 表示デザインの設定
- Setupで導入・修復、Uninstallで削除
- 診断TXTと報告用ログTXTの作成

## ダウンロードと導入

現在の配布候補は **TuneDock 2.0.0-candidate1-rev11** です。[Windows x64用ZIP](https://raw.githubusercontent.com/akyn171/AkynNowPlayingDock/ef5d9b512500d6d2afa0210a2e2df2ba8bdd03f1/candidate1-rev11.zip) ／ [変更点・SHA-256](https://github.com/akyn171/AkynNowPlayingDock/releases/tag/v2.0.0-candidate1-rev11)

OBSを終了し、ZIP全体を展開して `candidate1-rev11/Setup.exe` を開きます。`Payload` と `payload-manifest.sha256` はSetupと同じ場所に置いてください。Microsoft Edgeが必要です。OBSの自動登録はOBS 31以降の標準保存先に対応します。

rev11は未署名で、Windows Smart App Controlが配布本体を拒否した記録があります。該当する環境では署名対応版をお待ちください。実OBSでの配信・録画表示は未確認です。rev12は開発中です。

旧名の1.xを利用中の方は、[v1.2.9のZIPと導入手順](https://github.com/akyn171/AkynNowPlayingDock/releases/tag/v1.2.9)を参照してください。

## 不具合報告・改善提案

不具合報告や改善提案は、サポート用リポジトリから投稿してください。

[サポート・不具合報告・改善提案](https://github.com/akyn171/AkynNowPlayingDock-Support/issues/new/choose)

報告時には、可能な範囲で以下を添付してください。

- 使用バージョン
- 発生した問題
- 再現手順
- スクリーンショット
- 診断TXT
- 報告用ログTXT

## 注意事項

スクリーンショットやログファイルを公開する前に、個人情報、APIキー、メールアドレス、ユーザーフォルダ名などが含まれていないことを確認してください。

---

# English

## Overview

TuneDock retrieves information about the currently playing YouTube track and displays it in OBS Studio.

Main features:

- Retrieves information about the currently playing YouTube track
- Works as an OBS Studio custom browser dock
- Displays track information and artwork in an OBS browser source
- Customizable display design
- Installation and repair with Setup, removal with Uninstall
- Creates diagnostic TXT and support log TXT files

## Download and installation

**TuneDock 2.0.0-candidate1-rev11** is available for Windows x64. [Download the ZIP](https://raw.githubusercontent.com/akyn171/AkynNowPlayingDock/ef5d9b512500d6d2afa0210a2e2df2ba8bdd03f1/candidate1-rev11.zip) · [Release notes and SHA-256](https://github.com/akyn171/AkynNowPlayingDock/releases/tag/v2.0.0-candidate1-rev11)

Close OBS, extract the entire ZIP, and open `candidate1-rev11/Setup.exe`. Keep the Payload folder and payload-manifest.sha256 alongside Setup. Microsoft Edge is required. Automatic registration supports OBS 31 or later with its default configuration location.

This candidate is unsigned. Windows Smart App Control has blocked the supplied executable on a test PC. If Windows blocks it, wait for a signed version. Live streaming and recording with this build have not been verified in OBS. Rev12 is in development.

For the 1.x version under the former name, see the [v1.2.9 download and installation instructions](https://github.com/akyn171/AkynNowPlayingDock/releases/tag/v1.2.9).

## Bug reports and feature requests

Submit bug reports and feature requests through the support repository:

[Support, bug reports, and feature requests](https://github.com/akyn171/AkynNowPlayingDock-Support/issues/new/choose)

Please include as much of the following information as possible:

- App version
- Description of the problem
- Steps to reproduce
- Screenshots
- Diagnostic TXT
- Support log TXT

## Privacy notice

Before publishing screenshots or log files, make sure they do not contain personal information, API keys, email addresses, personal folder names, or other sensitive information.

---

# Português do Brasil

## Visão geral

O TuneDock obtém informações da música reproduzida no YouTube e as exibe no OBS Studio.

Principais funções:

- Obtém informações da música reproduzida no YouTube
- Funciona como um Dock de navegador personalizado do OBS Studio
- Exibe o título e a capa da música em uma fonte de navegador do OBS
- Permite personalizar o design da exibição
- Instalação e reparo pelo Setup e remoção pelo Uninstall
- Criação de TXT de diagnóstico e TXT de logs para suporte

## Download e instalação

O **TuneDock 2.0.0-candidate1-rev11** está disponível para Windows x64. [Baixar o ZIP](https://raw.githubusercontent.com/akyn171/AkynNowPlayingDock/ef5d9b512500d6d2afa0210a2e2df2ba8bdd03f1/candidate1-rev11.zip) · [Notas da versão e SHA-256](https://github.com/akyn171/AkynNowPlayingDock/releases/tag/v2.0.0-candidate1-rev11)

Feche o OBS, extraia todo o ZIP e abra `candidate1-rev11/Setup.exe`. Mantenha a pasta Payload e o arquivo payload-manifest.sha256 ao lado do instalador. É necessário ter o Microsoft Edge. O registro automático funciona no OBS 31 ou posterior com a configuração no local padrão.

Esta versão de teste não tem assinatura digital. O Smart App Control do Windows bloqueou o executável em um PC de teste. Se o Windows bloquear a execução, aguarde uma versão assinada. A transmissão e a gravação no OBS ainda não foram verificadas. A revisão 12 está em desenvolvimento.

Para a série 1.x com o nome anterior, consulte o [download e o guia da versão v1.2.9](https://github.com/akyn171/AkynNowPlayingDock/releases/tag/v1.2.9).

## Relatórios de erros e sugestões

Envie relatórios de erros e sugestões pelo repositório de suporte:

[Suporte, relatórios de erros e sugestões](https://github.com/akyn171/AkynNowPlayingDock-Support/issues/new/choose)

Inclua o máximo possível das seguintes informações:

- Versão do aplicativo
- Descrição do problema
- Passos para reproduzir
- Capturas de tela
- TXT de diagnóstico
- TXT de logs para suporte

## Aviso de privacidade

Antes de publicar capturas de tela ou arquivos de log, confirme que eles não contêm informações pessoais, chaves de API, endereços de e-mail, nomes de pastas pessoais ou outras informações confidenciais.

---

## Developer

Developed and maintained by [akyn171](https://github.com/akyn171).

Support repository: [TuneDock Support](https://github.com/akyn171/AkynNowPlayingDock-Support)
