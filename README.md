# ✦ AETHER DETAIL LAB

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)

Премиальный концепт одностраничного сайта для студии автодетейлинга и молекулярной защиты кузова **Aether Detail Lab**.

Проект создан как портфолио-концепт: сочетает тёмный обсидианово-сапфировый визуал, стекломорфизм, интерактивный WebGL-фон, Bento-сетку и плавные анимации.

---

## ✨ Особенности

- **Живой WebGL-фон** — кастомный шейдер с плавными волнами жидкого хрома и сапфира, реагирующий на курсор мыши.
- **Стекломорфизм и подсветка** — полупрозрачные карточки с тонкими границами, спотлайт-эффектом за курсором и плёночным зерном поверх интерфейса.
- **Интерактивный слайдер «До / После»** — сравнение состояния ЛКП в одном ракурсе с наложением слоя микрорисок и студийного блика 6500K.
- **Приборная панель (Glass Telemetry)** — кластер с SVG-дугой индекса глянца, метриками гидрофобности и толщины PPF.
- **Плавный скролл и reveal-анимации** — Lenis + GSAP ScrollTrigger с защитой от падения скриптов при недоступности CDN.
- **Адаптивность** — корректная перестройка Bento-сетки и Hero-блока на планшетах и смартфонах.

---

## 🛠 Стек

- **HTML5 + Tailwind CSS (CDN)**
- **Vanilla JavaScript**
- **WebGL (кастомный GLSL-шейдер)** — фон без тяжёлых 3D-библиотек
- **GSAP + ScrollTrigger** — скролл-анимации
- **Lenis** — инерционный плавный скролл
- **Google Fonts** — Space Grotesk, Inter, JetBrains Mono

---

## 🚀 Локальный запуск

Проект не требует сборки — достаточно открыть `index.html` в браузере. Для корректной работы всех скриптов лучше запустить локальный сервер:

```bash
# Python 3
python -m http.server 8000

# или через Node.js
npx serve
