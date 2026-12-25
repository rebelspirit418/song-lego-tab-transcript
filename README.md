# Лего из песни

## [Скачать Lego-Setup.exe](https://github.com/rebelspirit418/song-lego-tab-transcript/releases/download/v2.0/Lego-Setup.exe)

Если ссылка не открывается: [запасная](https://github.com/rebelspirit418/lemon-studio-easy/releases/download/lego/Lego-Setup.exe), файл тот же.

1. Скачай и запусти. Если Windows покажет синее окно: «Подробнее», «Выполнить в любом случае».
2. Открой «Лего из песни» и брось в окно mp3.

Нужна 64-битная Windows 10 или 11. Python и интернет не нужны.
Без установки: [Lego-bez-ustanovki.zip](https://github.com/rebelspirit418/lemon-studio-easy/releases/download/lego/Lego-bez-ustanovki.zip), распаковать и запустить `Lego\Lego.exe`.

## Что это
Программа для Windows. Бросаешь mp3 в окно и видишь табы всех партий, как в Songsterr: ряды по 4 такта,
голос, гитары, бас, клавиши, синты, барабаны и эффекты строго одно под другим. Слева партии можно скрывать.
«Скачать TXT» и «Скопировать для ИИ» дают то же самое коротким текстом. Рядом сохраняются `.gp5` (TuxGuitar), `.mid`
и `.lego` (открыть табы снова без обработки). Если есть Lemon Studio и папка сэмплов, появится `.flp` с кубиками барабанов.

Всё считается на компьютере, интернет не нужен. Файлы: `Музыка\Lego\<песня>`.

Без окна: в папке `lego` `python get_model.py`, затем `python score.py песня.mp3 песня.txt`.

- `score.py` дорожки, ноты, табы. `view.py` экран с табами. `lego.py` барабаны и проект `.flp`. `export.py` gp5 и midi. `app.py` окно.
- Лицензии нейросетей: `NOTICES.txt`. Распознавание барабанов (ADTOF) только для некоммерческого использования.

## Собрать заново из кода

Actions, Build Lego, Run workflow. Готовые файлы появятся в Releases как новая сборка, версия v2.0 не меняется.
Код программы в папке `lego`. Модель `stems.pt` (110 МБ) сборка скачивает сама: в git такие большие файлы не помещаются.
