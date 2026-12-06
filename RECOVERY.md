# Recovery — Youtube-upload

Источник истины — Git-репозиторий и тег релиза, а не папка на рабочем диске.

## Источник

- Recovery-репозиторий: `https://github.com/Frommer-droid/Youtube-upload-recovery.git`
- Тег релиза: `v<X.Y.Z>`
- Точка восстановления: commit `<COMMIT_SHA>`

## Восстановление

```powershell
git clone https://github.com/Frommer-droid/Youtube-upload-recovery.git D:\dev\Youtube-upload
cd D:\dev\Youtube-upload
git checkout v<X.Y.Z>
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
$env:PATH = "$env:SystemRoot\System32"
.\.venv\Scripts\python.exe -m PyInstaller .\Build_Tools\YouTubePrivateUploader.spec --noconfirm --distpath .\Build_Tools\dist --workpath .\Build_Tools\build
.\.venv\Scripts\python.exe .\Build_Tools\post_build.py
```

Ожидаемый результат:

```text
D:\dev\Youtube-upload\YouTubePrivateUploader\YouTubePrivateUploader.exe
D:\dev\Youtube-upload\YouTubePrivateUploader\VERSION
```

Проверка:

```powershell
Get-Content .\YouTubePrivateUploader\VERSION
Test-Path .\YouTubePrivateUploader\YouTubePrivateUploader.exe
```

`post_build.py` сохраняет пользовательские данные и заменяет программную часть.
В чистом клоне пользовательских данных нет, поэтому сборка создаёт чистую папку.

## Installer

Installer не входит в recovery build. Он собирается отдельным проектным скриптом
из чистой staging-копии после проверки сборки.

## Личные данные

В Git не хранятся `settings.json`, логи, кэш, история и другие пользовательские
файлы. После восстановления приложение стартует с настройками по умолчанию.
Личные настройки восстанавливаются отдельно из backup.
