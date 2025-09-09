# ScreenRecorder (Windows)

Gravador simples de tela em Python que captura frames da área de trabalho e salva em vídeo. O script atual grava somente vídeo (sem áudio) usando OpenCV; abaixo há instruções para gravar áudio interno em sincronia usando FFmpeg.

## Visão geral
- Captura a tela inteira com `pyautogui`
- Converte para BGR e escreve com `OpenCV` em `XVID` (`vídeo.avi`)
- Taxa de quadros configurável (`fps = 30` por padrão)
- Para a gravação ao pressionar `ESC`

Arquivo principal: `main.py`

```python
fps = 30
resolucao_tela = tuple(pyautogui.size())
codec = cv2.VideoWriter_fourcc(*"XVID")
video = cv2.VideoWriter("vídeo.avi", codec, fps, resolucao_tela)
# Loop até pressionar ESC...
```

> Observação: OpenCV não grava áudio. Para áudio interno sincronizado com o vídeo, use FFmpeg (veja abaixo).

## Requisitos
- Windows 10/11
- Python >= 3.12
- Dependências Python (via `pyproject.toml`):
  - `opencv-python`
  - `pyautogui`
  - `keyboard`
  - `numpy`

## Instalação
Você pode usar `uv` (recomendado) ou `pip`.

### Usando uv
1. Instale o `uv` (se necessário): consulte `https://docs.astral.sh/uv/`
2. No diretório do projeto:
   ```bash
   uv sync
   ```

### Usando pip
1. Crie e ative um ambiente virtual (opcional, mas recomendado):
   ```bash
   python -m venv .venv
   .venv\\Scripts\\activate
   ```
2. Instale as dependências a partir do `pyproject.toml` (ou instale uma a uma):
   ```bash
   pip install keyboard numpy opencv-python pyautogui
   ```

## Como usar
1. Execute o script:
   ```bash
   python main.py
   ```
2. A gravação inicia imediatamente.
3. Pressione `ESC` para encerrar a gravação.
4. O arquivo final será salvo como `vídeo.avi` no diretório do projeto.

## Configurações úteis
- Ajuste `fps` no início do `main.py` para 24/30/60 conforme sua necessidade.
- Se o uso de CPU estiver alto, considere inserir um pequeno `sleep` por frame para respeitar o `fps` alvo e aliviar carga:
  ```python
  import time
  time.sleep(1 / fps)
  ```
- Em monitores 4K/hiDPI, a captura pode ficar pesada. Reduza `fps` ou use um encoder de linha de comando (FFmpeg) para melhor eficiência.

## Áudio interno sincronizado (FFmpeg)
OpenCV não captura áudio. A maneira mais robusta de obter áudio interno sincronizado é deixar o FFmpeg gravar a tela e o áudio juntos.

### 1) Descobrir o dispositivo de áudio (DirectShow)
Liste dispositivos:
```bash
ffmpeg -list_devices true -f dshow -i dummy
```
Procure por algo como "Stereo Mix", "Speakers", ou dispositivos virtuais (ex.: VB-CABLE). Anote exatamente o nome.

### 2) Gravar tela + áudio com FFmpeg
Grave a tela (gdigrab) e o áudio (dshow) no mesmo arquivo, garantindo sincronização:
```bash
ffmpeg -y \
  -f gdigrab -framerate 30 -draw_mouse 1 -i desktop \
  -f dshow -i audio="NOME_DO_SEU_DISPOSITIVO" \
  -c:v libx264 -preset veryfast -crf 23 -pix_fmt yuv420p \
  -c:a aac -b:a 160k -ar 48000 \
  -async 1 -vsync 1 \
  video.mp4
```
Ajuste `-framerate` para seu `fps` desejado e troque `NOME_DO_SEU_DISPOSITIVO` pelo nome listado no passo anterior.

### 3) Chamando o FFmpeg via Python
Se preferir iniciar a captura FFmpeg a partir do seu script Python:
```python
import subprocess

ffmpeg_cmd = [
    "ffmpeg", "-y",
    "-f", "gdigrab", "-framerate", "30", "-draw_mouse", "1", "-i", "desktop",
    "-f", "dshow", "-i", "audio=Stereo Mix (Realtek ...)",  # troque pelo nome correto
    "-c:v", "libx264", "-preset", "veryfast", "-crf", "23", "-pix_fmt", "yuv420p",
    "-c:a", "aac", "-b:a", "160k", "-ar", "48000",
    "-async", "1", "-vsync", "1",
    "video.mp4"
]

subprocess.run(ffmpeg_cmd)
```

### Alternativa: mux posterior (menos recomendado)
Você pode gravar o vídeo com este script e o áudio separadamente, e depois “juntar”:
```bash
ffmpeg -r 30 -i video_sem_audio.avi -i audio.wav -c:v copy -c:a aac -shortest video_final.mp4
```
Essa abordagem pode sofrer com drift de sincronização. Prefira o FFmpeg gravando tudo junto.

## Dicas e solução de problemas
- Se `keyboard` não detectar `ESC`, execute o terminal como administrador no Windows.
- Se `vídeo.avi` não abrir, tente outro player (ex.: VLC) ou mude o codec/contêiner (ex.: gerar `video.mp4` via FFmpeg).
- Em máquinas com múltiplos monitores, o `gdigrab` captura a área virtual completa. Para focar em uma janela/área específica, consulte as opções `-offset_x/-offset_y/-video_size` do FFmpeg.
- Se o `ffmpeg` não é reconhecido, instale-o e adicione ao `PATH`: `https://ffmpeg.org/`.

## Estrutura do projeto
```
main.py
pyproject.toml
README.md
uv.lock
vídeo.avi
```

## Licença
Uso pessoal/educacional. Ajuste conforme suas necessidades.
