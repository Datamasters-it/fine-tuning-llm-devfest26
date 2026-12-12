# Fine-tuning di LLM su budget limitato

Slide e pagine interattive del workshop presentato al **DevFest Bari 2026** (Politecnico di Bari, 12 dicembre 2026).

Il workshop addestra **Gemma 4 E2B** con **QLoRA** su una GPU T4 gratuita di Colab: modello compresso a 4 bit (NF4), adapter LoRA sulle sette proiezioni della parte testuale, verifica prima e dopo l'addestramento, uso in LangChain.

## Notebook

Il notebook del workshop è su Colab:
https://colab.research.google.com/drive/18fDePWXKEFB2y64HU0ZBSh9NvqdAGW9f?usp=sharing

Serve un runtime con GPU T4 (Runtime → Cambia tipo di runtime).

## Contenuto del repository

| Percorso | Cosa contiene |
|---|---|
| `slides.html` | Le slide pronte da aprire nel browser, con animazioni e passaggi al clic |
| `slides.md` | Il sorgente Marp delle slide |
| `artefatti/dove-mette-le-mani-lora.html` | Pagina interattiva: dal modello intero alla singola matrice, adapter LoRA e rank |
| `artefatti/come-funziona-qlora.html` | Pagina interattiva: come un blocco di pesi diventa NF4, doppia quantizzazione, forward e backward |
| `img/` | Immagini usate dalle slide |

## Come aprire le slide

Scaricare il repository e aprire `slides.html` nel browser, lasciandolo nella stessa cartella di `img/` e `artefatti/`. Frecce o clic per avanzare.

Per rigenerare l'HTML dal sorgente:

```bash
npx @marp-team/marp-cli slides.md --html --allow-local-files -o slides.html
```

## Autore

Giuseppe Mastrandrea · https://giuseppemastrandrea.github.io/
