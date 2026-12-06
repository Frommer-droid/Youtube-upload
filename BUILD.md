# Build — Youtube-upload

## Требования

- Windows 10/11 x64
- Python 3.12+
- Git
- PyInstaller устанавливается из requirements

## Окружение

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

## Сборка

```powershell
$env:PATH = "$env:SystemRoot\System32"
.\.venv\Scripts\python.exe -m PyInstaller .\Build_Tools\YouTubePrivateUploader.spec --noconfirm --distpath .\Build_Tools\dist --workpath .\Build_Tools\build
.\.venv\Scripts\python.exe .\Build_Tools\post_build.py
```

Результат:

```text
D:\dev\Youtube-upload\YouTubePrivateUploader\YouTubePrivateUploader.exe
D:\dev\Youtube-upload\YouTubePrivateUploader\VERSION
```

## Проверка

```powershell
Get-Content .\YouTubePrivateUploader\VERSION
Test-Path .\YouTubePrivateUploader\YouTubePrivateUploader.exe
```

## Installer

Installer собирается отдельным проектным скриптом из чистой staging-копии.
Recovery build его не создаёт.

## Ограничения

- Clean clone не содержит `settings.json`, логи, кэш и историю.
- `post_build.py` не должен включать личные данные в сборку.

