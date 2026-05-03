# Custom-AI-Server-Infrastructure_by_Michal-_Budynczuk

| ** Budowa i optymalizacja dedykowanego serwera GPU do obliczeń AI i automatyzacji mobilnej (RTX 3060 12GB, Docker, CUDA).
Project Overview / Opis Projektu

This project involves the design and construction of a dedicated AI computing node optimized for Large Language Model (LLM) inference and mobile device automation. The system is built on an open-frame chassis using aluminum profiles and recycled Dibond composite material.

Projekt obejmuje zaprojektowanie i budowę dedykowanego węzła obliczeniowego AI, zoptymalizowanego pod kątem inferencji modeli LLM oraz automatyzacji urządzeń mobilnych. System oparty jest na konstrukcji typu "Open Frame" z wykorzystaniem profili aluminiowych oraz kompozytu Dibond pochodzącego z odzysku.** | 

## Project Overview
Projekt budowy dedykowanego serwera AI ("Home Lab") zoptymalizowanego pod kątem inferencji modeli LLM oraz automatyzacji floty urządzeń mobilnych. 

### Key Features:
- **On-premise AI:** Lokalna stacja do obsługi dużych modeli językowych (Llama, Mistral, Ollama).
- **GPU Acceleration:** Pełne wykorzystanie architektury CUDA (RTX 3060 12GB).
- **Mobile Fleet Management:** Centralny węzeł sterujący urządzeniami Android przez ADB.
- **Infrastruktura:** Autorska konstrukcja typu "Open Frame" z wykorzystaniem profili aluminiowych i kompozytu Dibond. (Duża część materiału została wykorzystana z odsysku)

## Hardware Specification
| Component | Model | Note |
| :--- | :--- | :--- |
| **GPU** | MSI GeForce RTX 3060 Ventus 2X 12GB | Kluczowe 12GB VRAM pod LLM |
| **CPU** | AMD Ryzen 7 3700X Socket AM4 | Stabilna baza pod wielozadaniowość |
| **Motherboard**| ATX Gigabyte B550 AORUS ELITE V2 Socket AM4
| **RAM** | Kingston FURY Beast 32GB KIT (2x16GB) DDR4 3733MHz XMP | Obsługa dużych zbiorów danych w pamięci, rozbudowa po uruchomieniu  |
| **Storage** | ADATA Legend 710 1TB NVMe | Szybki odczyt wag modeli |
| **Cooling** | Arctic Liquid Freezer III 240 | Chłodzenie wodne w układzie otwartym |
| **PSU**| Corsair RMx Series RM650x 650 W 80 PLUS Gold  

##  Build Status: [In Progress]
1. [x] Hardware Selection & Procurement
2. [x] OS Image Preparation (Ubuntu 26.04 LTS downloaded)
3. [ ] Chassis Assembly (Dibond & Aluminum profiles)
4. [ ] OS Installation (Ubuntu Server)
5. [ ] NVIDIA CUDA & Docker Environment Setup
6. [ ] Monitoring Dashboard (Grafana & Prometheus)
