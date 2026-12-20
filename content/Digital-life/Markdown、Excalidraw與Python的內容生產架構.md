---
title: Markdown、Excalidraw與Python的內容生產架構
aliases: []
tags:
  - digital-life
  - word
  - ppt
  - python
level: 1
link:
note:
published: false
---
0>將文件與簡報生產「管線化」：**內容、圖片、排版樣式解耦**。

![[Markdown、Excalidraw與Python的內容生產架構 2026-11-07.excalidraw.svg]]
%%[[Markdown、Excalidraw與Python的內容生產架構 2026-11-07.excalidraw|🖋 Edit in Excalidraw]]%%

## Architecture

| **工具**           | **功能**  | **說明**   | **人工** | **Agent 協作**     |
| ---------------- | ------- | -------- | ------ | ---------------- |
| **Markdown**     | **文案**  | 大綱、論點、段落 | 梳理邏輯架構 | 擴寫、潤飾            |
| **Excalidraw**   | **概念圖** | 流程圖、架構圖  | 畫布拖曳微調 | 產出 excaldraw 基底圖 |
| **CSV + Python** | **數據圖** | 趨勢、統計圖   | 審核圖表結論 | 寫 python 繪圖腳本    |
| **Pandoc**       | **轉換**  | 母片、樣式    | 維護參考範本 |                  |
