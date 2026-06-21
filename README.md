# ComfyUI Workflow Library 🎬

Kolekcja oficjalnych i zaawansowanych przepływów pracy (workflows) dla ComfyUI, zorganizowana według modeli.

---

## 📁 Struktura folderów

```
comfyui-workflows/
├── wan2.2/         # Workflows dla modelu WAN 2.2
├── flux2/          # Workflows dla modelu FLUX 2 (w przygotowaniu)
└── ltx2.3/         # Workflows dla modelu LTX Video 2.3 (w przygotowaniu)
```

---

## 🎥 WAN 2.2 – Generowanie wideo

WAN 2.2 (Wan Video) to zaawansowany model generowania wideo od Alibaba/Wan-AI. Dostępny w dwóch rozmiarach: **5B** (szybszy, mniejsze wymagania sprzętowe) i **14B** (wyższa jakość, większe GPU).

### 📂 `wan2.2/` – Opis plików

---

#### 🔵 Oficjalne workflows (comfyanonymous)

| Plik | Opis |
|------|------|
| `text_to_video_wan22_5B.json` | **Tekst → Wideo (WAN 2.2, 5B)** — Generuje wideo na podstawie opisu tekstowego. Wersja 5B jest szybsza i wymaga mniej pamięci VRAM (~10-12 GB). Idealna do szybkiego prototypowania. |
| `image_to_video_wan22_5B.json` | **Obraz → Wideo (WAN 2.2, 5B)** — Animuje podany obraz wejściowy. Model 5B pozwala na płynne ruchy z umiarkowanymi wymaganiami sprzętowymi. |
| `text_to_video_wan22_14B.json` | **Tekst → Wideo (WAN 2.2, 14B)** — Generuje wideo na podstawie opisu tekstowego. Wersja 14B oferuje wyższą jakość i lepsze rozumienie promptów, wymaga ~24 GB VRAM. |
| `image_to_video_wan22_14B.json` | **Obraz → Wideo (WAN 2.2, 14B)** — Animuje podany obraz wejściowy z najwyższą jakością. Model 14B zapewnia płynniejsze ruchy i lepszy realizm. |

---

#### 🟢 Oficjalny szablon Comfy-Org

| Plik | Opis |
|------|------|
| `ti2v_5B_official.json` | **Tekst + Obraz → Wideo (WAN 2.2, 5B, Comfy-Org)** — Oficjalny szablon workflow od zespołu Comfy-Org. Tryb TI2V (Text + Image to Video) łączy prompt tekstowy z obrazem referencyjnym, dając precyzyjną kontrolę nad treścią wideo. |

---

#### 🟡 Zaawansowane workflows (Kijai / ComfyUI-WanVideoWrapper)

| Plik | Opis |
|------|------|
| `kijai_5B_I2V.json` | **Obraz → Wideo — WIP (Kijai, 5B)** — Zaawansowany workflow image-to-video autorstwa Kijai, z rozszerzonym niestandardowym wrapperem WanVideoWrapper. Wersja WIP (Work in Progress) zawiera dodatkowe opcje konfiguracji niedostępne w oficjalnych workflowach. Wymaga zainstalowanego customowego node'a `ComfyUI-WanVideoWrapper`. |
| `kijai_5B_camera_control.json` | **Kontrola kamery — Fun Control (Kijai, 5B)** — Workflow umożliwiający sterowanie ruchem kamery podczas generowania wideo. Obsługuje tryb "Fun Control" — ruchy takie jak zoom, pan, tilt i orbita. Wymaga `ComfyUI-WanVideoWrapper`. |
| `kijai_5B_audio_10s.json` | **Obraz → Wideo z dźwiękiem, 10 sekund (Kijai/Ovi, 5B)** — Workflow generujący wideo trwające 10 sekund z synchronizacją audio. Oparty o model Ovi (Audio-to-Video), pozwala na generowanie wideo odpowiadającego na rytm i treść dźwięku wejściowego. Wymaga `ComfyUI-WanVideoWrapper`. |

---

## 🛠️ Wymagania

### Modele WAN 2.2
- **WAN 2.2 5B:** ~10–12 GB VRAM (karty: RTX 3090, 4090, A100)
- **WAN 2.2 14B:** ~24+ GB VRAM (karty: A100 80GB, H100)

### Wymagane niestandardowe węzły (Custom Nodes)
Dla workflowów Kijai wymagany jest:
- [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) — węzeł autorstwa Kijai dla zaawansowanych funkcji WAN Video

---

## 📦 Instalacja

1. Sklonuj to repozytorium lub pobierz wybrane pliki JSON
2. Otwórz ComfyUI w przeglądarce
3. Przeciągnij plik `.json` na obszar roboczy ComfyUI (drag & drop) lub użyj menu **Load**
4. Zainstaluj brakujące modele i węzły wskazane w workflow

---

## 🔗 Źródła

- [comfyanonymous/ComfyUI_examples](https://github.com/comfyanonymous/ComfyUI_examples) — oficjalne przykłady od twórcy ComfyUI
- [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates) — oficjalne szablony od organizacji Comfy-Org
- [kijai/ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) — zaawansowane workflows od Kijai

---

*Biblioteka jest regularnie aktualizowana. Foldery `flux2/` i `ltx2.3/` zostaną uzupełnione w kolejnych wersjach.*
