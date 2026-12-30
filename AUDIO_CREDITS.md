# Звук текущей сборки

AudioGen создал звуки мотора в стиле BMW M3 E36, шин на снегу и зимнего ветра. Исходники находятся в assets/source. Для подготовки циклов запусти py tools/winter.py.

## Архивная запись предыдущей версии


Запись [BMWM3_01.wav](https://freesound.org/people/ikbenraar/sounds/415276/) — автор
**ikbenraar**, лицензия **Creative Commons Attribution 4.0**
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

Источник описан автором как BMW M3 на пустой взлётной полосе. В этом проекте
использованы короткие фрагменты примерно 22–24 и 80–82 секунды записи.
Они сведены в моно, понижены до 22,05 кГц, обрезаны и зациклены с коротким
сглаживанием края. В игре фрагменты смешиваются и меняют высоту по оборотам.
Это стилизованный звук конкретной записи, а не физически точная модель S50/S52.

Оригинальный скачанный MP3 preview хранится локально в
`assets/source/bmw-m3-original-preview.mp3`; для запуска игры он не нужен.
Для пересоздания производных WAV: `node tools/build-engine-audio.mjs 22 80 --write`
(нужен пакет `mpg123-decoder` в `tools/mpg`).

## BMW M5 E60
Three original AudioGen V10 effects for idle, medium load and high revs. Run node tools/m5-audio.mjs to prepare the loops from assets/source. M5Sound adds RPM-dependent firing pulses, intake, shift and overrun, tyres, wind, indicator relay and twin-tone horn. The radio and other traffic are shared.
