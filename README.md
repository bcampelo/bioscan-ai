<h1 align="center">🌱 BioAmazon IA</h1>

<p align="center">
<strong>A jornada digital do açaí, do ribeirinho ao QR Code.</strong><br>
O produtor fala, o Gemma extrai a ficha técnica estruturada e escreve a narrativa, o operador confirma campo a campo, e nasce uma página pública com QR. Tudo <strong>offline-first</strong> e com a IA rodando <strong>no próprio aparelho</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🏆_Projeto_vencedor_de_hackathon-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C" alt="Hackathon">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Flask-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C&logo=flask" alt="Flask">
  <img src="https://img.shields.io/badge/Gemma-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C&logo=google" alt="Gemma">
  <img src="https://img.shields.io/badge/PWA-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C&logo=pwa" alt="PWA">
  <img src="https://img.shields.io/badge/Offline_First-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C" alt="Offline First">
  <img src="https://img.shields.io/badge/Edge_AI-05DF48?style=for-the-badge&logoColor=white&labelColor=080F0C" alt="Edge AI">
</p>

---

## O que é

Uma prova de conceito que dá **rastreabilidade e história** a um produto da floresta usando IA na ponta. O ribeirinho grava a voz descrevendo o lote de açaí e tira uma foto; a partir daí o **Gemma** faz duas passagens: primeiro transforma a fala em uma **ficha técnica estruturada (JSON com proveniência)**, depois escreve uma **narrativa usando só os fatos que o operador confirmou**. O resultado vira uma página pública com QR que qualquer comprador pode escanear.

**Arquitetura Offline-First + Edge AI:** no alvo final (Android via LiteRT-LM, navegador via WebGPU) a inteligência roda 100% no aparelho, sem internet. No laptop de desenvolvimento, o mesmo contrato (`gemma_generate`) fala com o Gemma real hospedado na Gemini API, sem baixar pesos e sem GPU, para provar o fluxo ponta a ponta hoje.

## Como funciona

```
  🎙️ fala + 📷 foto          Gemma passagem 1         operador           Gemma passagem 2
  (Web Speech API,     ─▶   extrai ficha    ─▶   confirma / edita  ─▶   gera narrativa   ─▶   🌐 página + QR
   transcrição local)       (JSON + fonte)       cada campo             (só fatos confirmados)
```

Sem servidor no ar, a PWA cai automaticamente para o modo *mock*, e o cabeçalho mostra qual modo está ativo. A captura funciona offline (IndexedDB + Service Worker) e sincroniza quando reconecta.

## Estrutura

```
backend/
  gemma/gemma_generate.py   # ÚNICO ponto de contato com o Gemma (mock | gemini | ollama | LiteRT)
  extraction/               # Passagem 1: prompt + schema JSON da ficha
  narrative/                # Passagem 2: prompt da narrativa (só fatos confirmados)
  pipeline.py               # orquestra as 2 passagens
cli/run_poc.py              # PoC de linha de comando (input -> JSON -> narrativa)
server/app.py               # Flask: serve a PWA + medeia o Gemma + publica página e QR
frontend/                   # PWA offline-first (captura + IndexedDB + fila de sync)
android/README_LITERT.md    # Gemma on-device: AI Edge Gallery + LiteRT-LM
docs/EDGE_RESEARCH.md       # pesquisa técnica (4 perguntas respondidas)
seed/                       # exemplo de açaí (fallback do demo)
```

## Configuração

```bash
pip3 install -r requirements.txt
cp .env.example .env
# edite .env e cole sua GEMINI_API_KEY (grátis, sem cartão: aistudio.google.com/app/apikey)
```

## Rodar a aplicação completa

Frontend + backend real, em um único servidor:

```bash
python3 server/app.py   # abre http://localhost:8000
```

O navegador grava a fala do produtor (transcrita ao vivo pela Web Speech API nativa) e a foto, manda para o Gemma real via `/api/extrair`, o operador confirma cada campo, `/api/narrar` gera a jornada e `/api/publicar` cria a página pública com QR.

## Rodar só a PoC do pipeline (CLI)

```bash
# sem rede, sem pesos, sem API key (prova o fluxo + schema + proveniência):
GEMMA_BACKEND=mock python3 cli/run_poc.py --text-file seed/transcript_acai.txt

# com Gemma REAL (Gemini API):
GEMMA_BACKEND=gemini python3 cli/run_poc.py --text-file seed/transcript_acai.txt --image seed/foto_acai.jpg

# com Ollama local (100% offline, precisa instalar Ollama + baixar o modelo):
ollama run gemma3n:e2b
GEMMA_BACKEND=ollama python3 cli/run_poc.py --text-file seed/transcript_acai.txt
```

No Android (alvo final), o mesmo pipeline roda via **LiteRT-LM, 100% on-device**, inclusive com áudio. Ver `android/`.

## Plano incremental

- ✅ Gemma real responde (Gemini API; Ollama/LiteRT como alternativas)
- ✅ inferência → JSON estruturado com proveniência
- ✅ narrativa só de fatos confirmados
- ✅ integrado à PWA (servidor medeia o Gemma real)
- ✅ confirmação editável por campo (loop de confiança de verdade)
- ✅ publicar página pública + QR
- ✅ offline ponta a ponta (IndexedDB + Service Worker); cai para mock sem servidor
- 🔶 sincronizar ao reconectar (botão manual pronto; automático depois do MVP)
- ⬜ app Android nativo com LiteRT-LM (hoje só o plano em `android/`)

## Regra de ouro

Toda a inteligência passa por `gemma_generate`. Trocar mock → Gemini API → Ollama → LiteRT é **configuração, não reescrita**. O Gemma é o cérebro: a Web Speech API só transcreve a fala em texto, quem extrai e narra é sempre o Gemma.

---

<p align="center">
  <sub>Feito por <a href="https://github.com/bcampelo"><strong>Breno Campelo</strong></a> · Sistemas de Informação na UFAC · dev do Acre construindo para a Amazônia.<br>Acompanhe a jornada em <a href="https://instagram.com/campelodev"><strong>campelodev</strong></a>.</sub>
</p>
