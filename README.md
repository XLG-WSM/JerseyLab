# Jersey Lab

Player portraits and team jerseys for **Esports Manager 2026** on Windows. Jersey Lab is an optional add-on for [UI RELOADED](https://www.nexusmods.com/esportsmanager2026/mods/155). You can choose a season-specific portrait and show players in their current club’s jersey.

**[Download Jersey Lab](https://github.com/XLG-WSM/JerseyLab/releases/latest/download/UI-Reloaded-1.0.0-JerseyLab.zip)** · [All releases](https://github.com/XLG-WSM/JerseyLab/releases)

## Installation

Jersey Lab **2.6.1** requires **UI RELOADED 1.0.0**. Python is included.

1. Install UI RELOADED and close the game. If you have an earlier version of Jersey Lab, back up your custom kits and move the old `UIReloaded/JerseyLab` folder outside the game directory.
2. Download `UI-Reloaded-1.0.0-JerseyLab.zip` from the release assets. GitHub’s automatic **Source code** downloads contain only documentation.
3. Extract the `UIReloaded` folder next to `EsportsManager.exe`. Merge folders and check that `UIReloaded/JerseyLab/catalog.json` exists.
4. Launch the game and open **Settings → Kits & photos**. Kits are enabled for your club by default.

## Установка

Jersey Lab **2.6.1** — дополнение для смены формы и фотографий игроков. Требуется **UI RELOADED 1.0.0**. Python уже в комплекте.

1. Установите UI RELOADED и закройте игру. Если обновляете Jersey Lab, сохраните копию своих комплектов и перенесите старую папку `UIReloaded/JerseyLab` за пределы папки игры.
2. Скачайте `UI-Reloaded-1.0.0-JerseyLab.zip` в разделе **Releases**. В архивах **Source code** лежит только документация.
3. Распакуйте папку `UIReloaded` рядом с `EsportsManager.exe`. Объедините одноимённые папки и проверьте наличие файла `UIReloaded/JerseyLab/catalog.json`.
4. Запустите игру и откройте **Настройки → Форма и фото**. Для вашего клуба смена формы включена по умолчанию.

## Package information

Installation and removal instructions are in `INSTALL-JERSEY.txt`. Third-party notices and model references are in `UIReloaded/JerseyLab/NOTICE.txt`. The add-on uses the [ONNX conversion](https://huggingface.co/Xenova/segformer_b2_clothes) of [SegFormer B2 Clothes](https://huggingface.co/mattmdjaga/segformer_b2_clothes).
