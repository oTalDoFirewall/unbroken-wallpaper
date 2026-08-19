<div align="center">

# 🖥️ Unbroken Wallpaper

### *"Eles bloquearam os .exe. Eles bloquearam a troca de wallpaper. Eles não bloquearam o Python."*

![License](https://img.shields.io/badge/license-Custom%20Open%20Source-blue)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows)
![Made with](https://img.shields.io/badge/made%20with-Python%20%7C%20HTML-yellow?logo=python)
![Status](https://img.shields.io/badge/status-Unbroken-success)

**by [oTalDoFirewall](https://github.com/oTalDoFirewall)**

🇬🇧 [English](#-english) • 🇧🇷 [Português](#-português) • 🇪🇸 [Español](#-español)

</div>

---

<a name="-english"></a>
## 🇬🇧 English

### 🔥 The Story

I work at a company where the IT team locks everything down: no `.exe` files can be executed, and — for some cursed reason — **changing the desktop wallpaper is completely blocked** at the system level. No right-click, no Settings app, nothing.

So instead of accepting a corporate-grey desktop forever, I built **Unbroken Wallpaper**: a way to turn a *live video* into my desktop background using nothing but Python, a local HTTP server, and Microsoft Edge (which, ironically, IT never blocks). No `.exe`, no installer, no admin rights, no wallpaper-changing API call. Just a script that quietly tucks a browser window behind your icons.

If your IT department also thinks it can stop you with a Group Policy... it can't. 😌

### ⚙️ How It Works

1. A tiny local **HTTP server** serves a folder (`site/`) containing an `index.html` page with a fullscreen, looping, muted `<video>` tag pointing at `video.mp4`.
2. **Microsoft Edge** is launched in `--app` mode (a borderless browser window) pointed at that local server.
3. A Python script uses the **Windows API** (via `ctypes`) to find that Edge window, strip its borders/title bar, resize it to fullscreen, and **reparent it into `WorkerW`** — the hidden window layer that sits *behind* your desktop icons, where Windows normally draws the wallpaper.
4. Result: your "wallpaper" is now a real, live, playing video — sitting exactly where a static image would, invisible to any policy that only blocks `.exe` files or the wallpaper Settings page.

### 📦 Folder Structure

You **must** follow this exact structure for the scripts to work out of the box:

```
wallpaper-web/
│
├── wallpaper.py          ← turns the Edge window into your wallpaper
│
└── site/
    ├── index.html         ← the page that plays the video
    └── video.mp4           ← your video (filename MUST be exactly "video.mp4")
```

> ⚠️ **Important:** the video file must always be named `video.mp4`. If you want to change your wallpaper video, replace the file (keeping the same name) and **restart the whole program** (both CMD windows).

### ▶️ How to Use

You need **two separate CMD windows** open at the same time.

**CMD 1 — start the local wallpaper server:**
```bash
cd /d "%USERPROFILE%\wallpaper-web" && python -m http.server 8080 --bind 127.0.0.1 --directory site
```
Keep this window open the entire time your wallpaper is active — it's what serves the video to Edge.

**CMD 2 — turn Edge into the wallpaper:**
```bash
cd /d "%USERPROFILE%\wallpaper-web" && python wallpaper.py
```
This finds the Edge window, strips its chrome, and drops it behind your icons.

### 🔁 Restarting / Stopping Everything

If you need to fully reset (e.g., after swapping the video file):

```bash
:: 1. Kill the wallpaper Edge process
taskkill /IM msedge.exe /F

:: 2. Restart the server
cd /d "%USERPROFILE%\wallpaper-web" && python -m http.server 8080 --bind 127.0.0.1 --directory site

:: 3. In another CMD, restart the wallpaper script
cd /d "%USERPROFILE%\wallpaper-web" && python wallpaper.py
```

### 🧾 Command Reference

| Command | What it does |
|---|---|
| `python -m http.server 8080 --bind 127.0.0.1 --directory site` | Starts a local-only HTTP server on port 8080, serving only the `site/` folder |
| `python wallpaper.py` | Launches Edge pointed at the local server, then hijacks the window into the desktop's `WorkerW` layer |
| `taskkill /IM msedge.exe /F` | Force-kills all Edge processes — use this to fully stop the wallpaper |

### 🛠️ Requirements

- Windows 10/11
- Python 3.x installed and on `PATH`
- Microsoft Edge installed (default install locations are auto-detected)
- No admin rights required, no `.exe` files, no installers

### 📜 License & Credits

This project is **open source** and free to use, modify, and share — with two conditions:

- ✅ **Give credit** to the original creator: **[oTalDoFirewall](https://github.com/oTalDoFirewall)**
- 🚫 **Do NOT sell** this project or any derivative of it.

Everything else — fork it, remix it, improve it, use it to fight your own oppressive IT department — go for it. That's the whole point.

---

<a name="-português"></a>
## 🇧🇷 Português

### 🔥 A História

Eu trabalho em uma instituição onde o time de TI trava tudo: nenhum arquivo `.exe` pode ser executado e, por algum motivo amaldiçoado, **a troca do wallpaper da área de trabalho é completamente bloqueada** a nível de sistema. Sem botão direito, sem app de Configurações, nada.

Então, ao invés de aceitar uma área de trabalho cinza-corporativa para sempre, eu criei o **Unbroken Wallpaper**: uma forma de transformar um *vídeo ao vivo* no meu papel de parede usando nada além de Python, um servidor HTTP local e o Microsoft Edge (que, ironicamente, o TI nunca bloqueia). Sem `.exe`, sem instalador, sem privilégio de admin, sem chamar nenhuma API de troca de wallpaper. Só um script que discretamente encaixa uma janela do navegador atrás dos seus ícones.

Se o seu TI também acha que consegue te impedir com uma Group Policy... não consegue. 😌

### ⚙️ Como Funciona

1. Um pequeno **servidor HTTP** local serve uma pasta (`site/`) contendo uma página `index.html` com uma tag `<video>` em tela cheia, em loop e mutada, apontando para `video.mp4`.
2. O **Microsoft Edge** é aberto em modo `--app` (uma janela de navegador sem bordas) apontando para esse servidor local.
3. Um script Python usa a **Windows API** (via `ctypes`) para encontrar essa janela do Edge, remover suas bordas/barra de título, redimensioná-la para tela cheia e **reparentá-la dentro do `WorkerW`** — a camada de janela oculta que fica *atrás* dos ícones da área de trabalho, onde o Windows normalmente desenha o wallpaper.
4. Resultado: seu "papel de parede" agora é um vídeo real, ao vivo, rodando — exatamente onde uma imagem estática ficaria, invisível para qualquer política que só bloqueie arquivos `.exe` ou a página de Configurações de wallpaper.

### 📦 Estrutura de Pastas

Você **precisa** seguir essa estrutura exata para os scripts funcionarem direto:

```
wallpaper-web/
│
├── wallpaper.py          ← transforma a janela do Edge no seu wallpaper
│
└── site/
    ├── index.html         ← a página que reproduz o vídeo
    └── video.mp4           ← seu vídeo (o nome DEVE ser exatamente "video.mp4")
```

> ⚠️ **Importante:** o arquivo de vídeo deve sempre se chamar `video.mp4`. Se quiser trocar o vídeo do wallpaper, substitua o arquivo (mantendo o mesmo nome) e **reinicie todo o programa** (os dois CMDs).

### ▶️ Como Usar

Você precisa de **dois CMDs separados** abertos ao mesmo tempo.

**CMD 1 — iniciar o servidor do wallpaper:**
```bash
cd /d "%USERPROFILE%\wallpaper-web" && python -m http.server 8080 --bind 127.0.0.1 --directory site
```
Deixe essa janela aberta o tempo todo enquanto o wallpaper estiver ativo — é ela que entrega o vídeo para o Edge.

**CMD 2 — transformar o Edge em wallpaper:**
```bash
cd /d "%USERPROFILE%\wallpaper-web" && python wallpaper.py
```
Isso encontra a janela do Edge, remove o "chrome" dela e a joga atrás dos seus ícones.

### 🔁 Reiniciando / Parando Tudo

Se precisar resetar tudo (por exemplo, depois de trocar o arquivo de vídeo):

```bash
:: 1. Mata o processo do Edge do wallpaper
taskkill /IM msedge.exe /F

:: 2. Reinicia o servidor
cd /d "%USERPROFILE%\wallpaper-web" && python -m http.server 8080 --bind 127.0.0.1 --directory site

:: 3. Em outro CMD, reinicia o script do wallpaper
cd /d "%USERPROFILE%\wallpaper-web" && python wallpaper.py
```

### 🧾 Referência de Comandos

| Comando | O que faz |
|---|---|
| `python -m http.server 8080 --bind 127.0.0.1 --directory site` | Inicia um servidor HTTP local (apenas 127.0.0.1) na porta 8080, servindo somente a pasta `site/` |
| `python wallpaper.py` | Abre o Edge apontando pro servidor local e sequestra a janela para a camada `WorkerW` da área de trabalho |
| `taskkill /IM msedge.exe /F` | Força o encerramento de todos os processos do Edge — use para parar o wallpaper completamente |

### 🛠️ Requisitos

- Windows 10/11
- Python 3.x instalado e no `PATH`
- Microsoft Edge instalado (locais de instalação padrão são detectados automaticamente)
- Não precisa de privilégio de admin, nem `.exe`, nem instaladores

### 📜 Licença & Créditos

Este projeto é **open source** e livre para usar, modificar e compartilhar — com duas condições:

- ✅ **Dê os créditos** ao criador original: **[oTalDoFirewall](https://github.com/oTalDoFirewall)**
- 🚫 **NÃO venda** este projeto ou qualquer derivado dele.

Todo o resto — faça fork, remixe, melhore, use para lutar contra o seu próprio TI opressor — fique à vontade. É exatamente esse o propósito.

---

<a name="-español"></a>
## 🇪🇸 Español

### 🔥 La Historia

Trabajo en una institución donde el equipo de TI bloquea todo: no se puede ejecutar ningún archivo `.exe` y, por alguna razón maldita, **cambiar el fondo de pantalla del escritorio está completamente bloqueado** a nivel de sistema. Sin clic derecho, sin app de Configuración, nada de nada.

Entonces, en lugar de aceptar un escritorio gris corporativo para siempre, creé **Unbroken Wallpaper**: una forma de convertir un *video en vivo* en mi fondo de pantalla usando nada más que Python, un servidor HTTP local y Microsoft Edge (que, irónicamente, TI nunca bloquea). Sin `.exe`, sin instalador, sin permisos de administrador, sin llamar ninguna API de cambio de wallpaper. Solo un script que discretamente esconde una ventana del navegador detrás de tus íconos.

Si tu equipo de TI también cree que puede detenerte con una Group Policy... no puede. 😌

### ⚙️ Cómo Funciona

1. Un pequeño **servidor HTTP** local sirve una carpeta (`site/`) que contiene una página `index.html` con una etiqueta `<video>` en pantalla completa, en bucle y silenciada, apuntando a `video.mp4`.
2. **Microsoft Edge** se abre en modo `--app` (una ventana de navegador sin bordes) apuntando a ese servidor local.
3. Un script de Python usa la **Windows API** (mediante `ctypes`) para encontrar esa ventana de Edge, quitarle los bordes/barra de título, redimensionarla a pantalla completa y **reasignarla dentro de `WorkerW`** — la capa de ventana oculta que se encuentra *detrás* de los íconos del escritorio, donde Windows normalmente dibuja el fondo de pantalla.
4. Resultado: tu "fondo de pantalla" ahora es un video real, en vivo, reproduciéndose — exactamente donde estaría una imagen estática, invisible para cualquier política que solo bloquee archivos `.exe` o la página de Configuración de fondo de pantalla.

### 📦 Estructura de Carpetas

**Debes** seguir esta estructura exacta para que los scripts funcionen de inmediato:

```
wallpaper-web/
│
├── wallpaper.py          ← convierte la ventana de Edge en tu wallpaper
│
└── site/
    ├── index.html         ← la página que reproduce el video
    └── video.mp4           ← tu video (el nombre DEBE ser exactamente "video.mp4")
```

> ⚠️ **Importante:** el archivo de video siempre debe llamarse `video.mp4`. Si quieres cambiar el video del wallpaper, reemplaza el archivo (manteniendo el mismo nombre) y **reinicia todo el programa** (ambas ventanas de CMD).

### ▶️ Cómo Usar

Necesitas **dos ventanas de CMD separadas** abiertas al mismo tiempo.

**CMD 1 — iniciar el servidor del wallpaper:**
```bash
cd /d "%USERPROFILE%\wallpaper-web" && python -m http.server 8080 --bind 127.0.0.1 --directory site
```
Deja esta ventana abierta todo el tiempo mientras el wallpaper esté activo — es la que le sirve el video a Edge.

**CMD 2 — convertir Edge en el wallpaper:**
```bash
cd /d "%USERPROFILE%\wallpaper-web" && python wallpaper.py
```
Esto encuentra la ventana de Edge, le quita el "chrome" y la coloca detrás de tus íconos.

### 🔁 Reiniciar / Detener Todo

Si necesitas reiniciar todo por completo (por ejemplo, después de cambiar el archivo de video):

```bash
:: 1. Matar el proceso de Edge del wallpaper
taskkill /IM msedge.exe /F

:: 2. Reiniciar el servidor
cd /d "%USERPROFILE%\wallpaper-web" && python -m http.server 8080 --bind 127.0.0.1 --directory site

:: 3. En otra ventana de CMD, reiniciar el script del wallpaper
cd /d "%USERPROFILE%\wallpaper-web" && python wallpaper.py
```

### 🧾 Referencia de Comandos

| Comando | Qué hace |
|---|---|
| `python -m http.server 8080 --bind 127.0.0.1 --directory site` | Inicia un servidor HTTP local (solo 127.0.0.1) en el puerto 8080, sirviendo únicamente la carpeta `site/` |
| `python wallpaper.py` | Abre Edge apuntando al servidor local y secuestra la ventana hacia la capa `WorkerW` del escritorio |
| `taskkill /IM msedge.exe /F` | Fuerza el cierre de todos los procesos de Edge — úsalo para detener el wallpaper por completo |

### 🛠️ Requisitos

- Windows 10/11
- Python 3.x instalado y en el `PATH`
- Microsoft Edge instalado (las ubicaciones de instalación predeterminadas se detectan automáticamente)
- No requiere permisos de administrador, ni `.exe`, ni instaladores

### 📜 Licencia y Créditos

Este proyecto es **de código abierto** y libre para usar, modificar y compartir — con dos condiciones:

- ✅ **Da crédito** al creador original: **[oTalDoFirewall](https://github.com/oTalDoFirewall)**
- 🚫 **NO vendas** este proyecto ni ningún derivado de él.

Todo lo demás — haz fork, remixa, mejora, úsalo para pelear contra tu propio TI opresor — adelante. Ese es exactamente el propósito.

---

<div align="center">

**Made out of pure spite for corporate IT policies.** 🔥

*Feito com puro rancor de políticas de TI corporativas.* 🔥

*Hecho con puro rencor hacia las políticas de TI corporativas.* 🔥

</div>
