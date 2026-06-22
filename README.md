# ComfyUI Workflow Library 🎬

Kolekcja oficjalnych i zaawansowanych przepływów pracy (workflows) dla ComfyUI, zorganizowana według modeli.

---

## 📁 Struktura folderów

```
comfyui-workflows/
├── wan2.2/         # Workflows dla modelu WAN 2.2 (8 plików)
├── flux2/          # Workflows dla FLUX.2 Klein + FLUX.1 Dev (13 plików)
├── ltx2.3/         # Workflows dla LTX Video 2.3 (11 plików)
└── flux_kontext/   # Workflows dla FLUX.1 Kontext (5 plików)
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

*Biblioteka jest regularnie aktualizowana. Ostatnia aktualizacja: dodano FLUX.2 Klein, LTX 2.3 i Flux Kontext workflows.*


---

## 🖼️ FLUX.2 Klein – Generowanie i edycja obrazów

FLUX.2 Klein to nowa rodzina modeli od Black Forest Labs do generowania i edycji obrazów. Dostępna w wariantach 4B i 9B.

### 📂 `flux2/` – Opis plików

| Plik | Opis |
|------|------|
| `flux2_klein_t2i.json` | Text-to-image (9B base) |
| `flux2_klein_image_edit_9b_distilled.json` | Edycja obrazu (9B distilled) |
| `flux2_klein_image_edit_9b_base.json` | Edycja obrazu (9B base) |
| `flux2_klein_image_edit_4b_distilled.json` | Edycja obrazu (4B distilled) |
| `flux2_klein_image_edit_4b_base.json` | Edycja obrazu (4B base) |
| `flux2_klein_9b_kv_image_edit.json` | Edycja obrazu z KV cache (9B) |
| `flux2_t2i.json` | FLUX.2 standard text-to-image |
| `flux2_t2i_9b.json` | FLUX.2 text-to-image 9B |
| `flux2_base.json` | FLUX.2 podstawowy workflow |
| `flux2_fp8.json` | FLUX.2 FP8 skwantyzowany |
| `api_flux2.json` | FLUX.2 przez BFL API |
| `api_flux2_max_sofa_swap.json` | FLUX.2 Max zamiana sofy (demo API) |
| `flux1_dev_t2i.json` | FLUX.1 Dev text-to-image |

---

## 🎞️ LTX Video 2.3 – Generowanie wideo

LTX Video 2.3 to otwarty model generowania wideo od Lightricks.

### 📂 `ltx2.3/` – Opis plików

| Plik | Opis |
|------|------|
| `ltx2_3_t2v.json` | Text-to-video |
| `ltx2_3_i2v.json` | Image-to-video |
| `ltx2_3_id_lora.json` | Video z LoRA ID/twarz |
| `ltx2_3_style_transition.json` | Przejście stylu |
| `ltx2_3_lora_video_outpainting.json` | Rozszerzanie wideo (LoRA) |
| `ltx2_3_lora_restore_archival_footage.json` | Restauracja archiwalnych nagrań |
| `ltx2_3_lora_googly_eyes.json` | Efekt googly eyes (demo LoRA) |
| `ltx2_3_remove_subtitles.json` | Usuwanie napisów |
| `ltx2_3_remove_watermark.json` | Usuwanie znaku wodnego |
| `ltx2_3_remove_object.json` | Usuwanie obiektów (Obscura LoRA) |
| `LTX-2.3_ICLoRA_Outpaint_Distilled.json` | IC-LoRA outpainting (Lightricks) |

---

## ✏️ Flux Kontext – Edycja obrazów oparta na kontekście

FLUX.1 Kontext to rodzina modeli edycji obrazów od Black Forest Labs.

### 📂 `flux_kontext/` – Opis plików

| Plik | Opis |
|------|------|
| `flux_kontext_dev_basic.json` | Kontext Dev — podstawowa edycja (model lokalny) |
| `api_flux_1_kontext_pro_image.json` | Kontext Pro przez BFL API |
| `api_flux_1_kontext_max_image.json` | Kontext Max przez BFL API |
| `api_flux_1_kontext_multi_image.json` | Kontext Multi-Image przez BFL API |

---
