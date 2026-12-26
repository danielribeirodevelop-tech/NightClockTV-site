<p align="center">
  <img src="appicon.jpg" alt="NightClockTV" width="120">
</p>

<h1 align="center">NightClockTV</h1>

<p align="center">
  Relógio noturno para <b>Android TV, tablets e celulares</b> — dígitos DSEG7 grandes, clima em tempo real
  (Open-Meteo, sem chave de API), temas, alarme e proteção anti-burn-in.<br>
  Java puro, sem Gradle e sem frameworks.
</p>

<p align="center">
  <a href="README.md">English</a>
</p>

---

## Screenshots

Capturados no emulador Android TV (1280×720), interface em inglês.

| | | |
|---|---|---|
| ![Tela principal](PROMO/01-clock-weather-en.png)<br><sub>Tela principal — relógio + clima</sub> | ![Configurações](PROMO/02-settings-menu-en.png)<br><sub>Configurações — temas rápidos e idioma</sub> | ![Cores e relógio](PROMO/03-settings-colors-clock-en.png)<br><sub>Cores personalizadas + relógio e tela</sub> |
| ![Proteção da tela](PROMO/04-settings-protection-en.png)<br><sub>Proteção da tela — anti-burn-in</sub> | ![Clima e cidade](PROMO/05-settings-weather-city-en.png)<br><sub>Clima, cidade e gráfico 24h</sub> | ![Busca de cidade](PROMO/06-city-search-en.png)<br><sub>Busca de cidade</sub> |
| ![Alarme](PROMO/07-settings-alarm-en.png)<br><sub>Seção alarme (premium)</sub> | ![Editor de alarme](PROMO/08-alarm-editor-en.png)<br><sub>Editor de alarme</sub> | ![Tema Deep Ocean](PROMO/09-main-theme-deep-ocean-en.png)<br><sub>Tema "Deep Ocean" aplicado</sub> |

## Funcionalidades

**Relógio**
- Dígitos DSEG7 grandes, tamanho ajustável de 60% a 140%
- Formato 12/24 h, segundos opcionais, dois-pontos piscantes
- Data e calendário mensal opcionais

**Clima**
- Open-Meteo via internet, sem chave de API; atualização periódica e manual
- Busca de cidade: lista curada + geocoding online (qualquer cidade do mundo)
- Vista 24 h em gráfico ou resumo

**Temas e cores**
- 6 temas rápidos (Amber Night, Deep Ocean, Warm White, Forest Green, Soft Violet, Purple Gray)
- Cor de fundo, cor dos itens e cor secundária personalizadas (color picker)
- Fontes e temas OLED — premium

**Alarme** *(premium)*
- Horário + dias da semana de repetição
- Som do app (gerado, 3 bipes de 1 kHz) ou ringtone do sistema
- Despertar suave (volume gradual), volume máximo configurável
- Alarmes exatos via `USE_EXACT_ALARM`

**Proteção da tela**
- Anti-burn-in em 2 fases (fundo + texto) com shuffle e intervalo configurável
- Dim noturno ajustável pelo remote (para cima/baixo)
- Dream/screensaver do sistema

**Dispositivos**
- Android TV: navegação por D-pad, launcher LEANBACK, banner de TV e UI para 10 pés
- Tablets e celulares: UI otimizada para toque (diálogos, linhas ≥48dp) e categoria de launcher para celular/tablet

**Idiomas**: inglês (padrão), português, francês, italiano, espanhol e chinês (simplificado), com troca em runtime.

**Premium** (compra única via Google Play Billing — `nightclocktv_premium`)
- Gratuito: relógio, calendário, clima e busca de cidade
- Premium: temas e cores personalizados, fontes, temas OLED, alarme e pular feriados
- Sem a Play Store o app degrada graciosamente: a seção de compra fica oculta e o gating permanece ativo

## Instalação

Sideload do APK assinado com `adb install -r NightClockTV.apk` (no Fire TV, habilite *Apps de origem desconhecida* e use adb via rede). Uma listagem na Google Play Store está em preparação.

## Versão atual

`v1.2.8` — Google Play Billing integrado; despertar suave com ramp de volume contínuo.

## Créditos

- [Open-Meteo](https://open-meteo.com) — clima e geocoding, sem chave de API
- [DSEG7](https://font.dashers.org) — fonte dos dígitos (SIL OFL)
- [Google Play Billing Library 9.2.1](https://developer.android.com/google/play/billing) — compras no app
