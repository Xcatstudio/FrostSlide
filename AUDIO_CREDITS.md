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

## BMW M5 F90
The F90 uses a generated Sound exhaust effect (assets/source/music-12s-2dcc80141e30.wav, processed by tools/f90-audio.mjs) and synthesized V8 firing, boost and lift-off layers. This is a simulation, not an original manufacturer recording.

## Nissan 350Z
Generated Sound exhaust effect (assets/source/music-6s-3c55cadcd464.wav) processed with tools/350z-audio.mjs and mixed with procedural six-cylinder firing, intake and overrun. Simulated audio.

## Nissan Skyline GT-R R33 LM
Two original AudioGen effects provide the steady straight-six idle and loaded engine layers. The WAV and matching .dat sources are in assets/source (music-6s-b8cc31c6d6a6 and music-6s-a02347783f3a). Run node tools/skyline-audio.mjs to prepare the loops. Turbo whistle, boost and overrun are procedural. The result is a fictional simulation, not a manufacturer recording.

## Toyota Supra MK4

Три стилизованных слоя рядного шестицилиндрового двигателя для холостого хода, средней и высокой нагрузки подготовлены для этой версии с помощью AudioGen и обработки в игровой аудиосистеме. Файлы `assets/supra-idle.wav`, `assets/supra-mid.wav` и `assets/supra-high.wav` являются игровыми звуковыми эффектами, а не записью автомобиля Toyota.

## Toyota Mark II JZX90

Два оригинальных эффекта AudioGen для рядной «шестёрки» с турбонаддувом: ровный холостой ход и двигатель под нагрузкой. Исходные WAV и данные генерации находятся в `assets/source` под именами `music-5s-cd0a6f11c2df` и `music-5s-204a2ee77f99`. Скрипт `node tools/mark2-audio.mjs` готовит зацикленные игровые слои. Звук стилизован и не является записью настоящего Toyota Mark II.

## Бернаут

Звук пробуксовки шин на снегу и асфальте сгенерирован через OpenAI AudioGen. Для игрового микшера подготовлен зацикленный монофайл PCM 22,05 кГц.

## Фейерверки

Звук воздушного фейерверка создан в Sound. В игре используется монофайл PCM 22,05 кГц из assets/firework.wav. Микшер варьирует высоту и громкость отдельных залпов, добавляет стереопанораму и приглушает звук в салоне.

## Лесной пожар

Фон горящего леса создан в Sound. В игре используется зацикленная монофонограмма PCM 22,05 кГц из assets/wildfire.wav с плавным стыком. Громкость зависит от положения машины и приглушается в салоне.

## Сирена световой балки

Сирена создана в Sound и подготовлена как бесшовный моноцикл PCM 22,05 кГц. В салоне звук приглушается; громкость регулируется каналом «Эффекты».
