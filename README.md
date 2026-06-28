# `sprint2-computer-vision-forzy: OCR de Placas de Motor + Digital Twin`

> Sprint 2 Forzy · Computer Vision: pipeline OCR para extracao de dados de placas de identificacao de motores eletricos industriais. EasyOCR + OpenCV + pos-processamento para integracao com Digital Twin. FIAP 2026.

---

## `Tecnologias`

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![EasyOCR](https://img.shields.io/badge/EasyOCR-OCR-orange)
![OpenCV](https://img.shields.io/badge/OpenCV-preprocessamento-green)
![PyTorch](https://img.shields.io/badge/PyTorch-backend-EE4C2C)
![Colab](https://img.shields.io/badge/Google%20Colab-GPU-F9AB00)
![License](https://img.shields.io/badge/license-MIT-green)

---

## `O que faz`

Pipeline de visao computacional para digitalizar fichas tecnicas fisicas de motores:

- **Pre-processamento**: grayscale, CLAHE, denoising, binarizacao adaptativa
- **OCR**: EasyOCR (modelo pt-BR) extrai texto de regioes de interesse (ROI)
- **Pos-processamento**: regex para extrair potencia (kW), tensao (V), corrente (A), RPM, frequencia (Hz)
- **Avaliacao**: metricas de qualidade OCR (CER, WER) por imagem
- **Integracao**: output normalizado para gravacao no banco SQLite do Digital Twin

---

## `Pipeline`

```
Imagem da placa do motor (foto ou scan)
    |
    Pre-processamento OpenCV
        CLAHE → realce de contraste adaptativo
        Gaussian Blur → reducao de ruido
        Threshold adaptativo → binarizacao
        Deskewing → correcao de inclinacao
    |
    Deteccao de ROIs
        Bordas da placa, campos de texto
    |
    EasyOCR
        Modelo: pt-BR + en
        Confianca minima: 0.5
    |
    Pos-processamento (regex)
        r'\d+\s*kW' → potencia
        r'\d+\s*V' → tensao
        r'\d+\s*A' → corrente
        r'\d+\s*rpm' → rotacao
    |
    Output: dict padronizado → Digital Twin SQLite
```

---

## `Arquivos`

| Arquivo | Descricao |
|---------|---------|
| `sprint2_digital_twin_ocr.ipynb` | Notebook completo: pipeline OCR + avaliacao |
| `avaliacao_ocr.png` | Metricas de qualidade por imagem |
| `pipeline_solucao.png` | Diagrama do pipeline completo |
| `placa_MTR001.png` | Exemplo de placa limpa |
| `placa_MTR002_ruido.png` | Exemplo com ruido (teste de robustez) |
| `placa_MTR003_inclinada.png` | Exemplo inclinado (teste de deskewing) |
| `planta_industrial.png` | Contexto: layout da planta industrial |

---

## `Relacao com o projeto Forzy`

```
Sprint 1 CV: YOLOv8 para anomalias visuais (sprint1-computer-vision)
    |
Sprint 2 CV (este): OCR de placas → dados para Digital Twin
    |
Digital Twin: pipeline OCR integrado na pagina 5_Pipeline.py (digital-twin-assets)
```

---

## `Como executar`

```bash
git clone https://github.com/Arthur-Baptista-dos-Santos/sprint2-computer-vision-forzy.git
cd sprint2-computer-vision-forzy
pip install easyocr opencv-python torch pandas numpy
# Abra sprint2_digital_twin_ocr.ipynb no Colab com GPU T4
```

---

## `Licenca`

Distribuido sob a licenca MIT.

---

## `Autor`

**Arthur Baptista dos Santos**
RM 565346 · Inteligencia Artificial · FIAP 2025-2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arthur%20Baptista-0077B5?logo=linkedin)](https://linkedin.com/in/arthur-baptista-dos-santos)
[![GitHub](https://img.shields.io/badge/GitHub-Arthur--Baptista--dos--Santos-181717?logo=github)](https://github.com/Arthur-Baptista-dos-Santos)
