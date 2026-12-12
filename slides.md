---
marp: true
size: 16:9
paginate: true
footer: 'Fine-tuning di LLM su budget limitato · DevFest Bari 2026'
style: |
  @import url('https://fonts.googleapis.com/css2?family=Geist:wght@300;400;600;800&family=Geist+Mono:wght@400;600&display=swap');
  :root {
    --ink: #080808; --accent: #2d51ff; --soft: #eef1ff;
    --muted: #6b6b6b; --line: #e6e6e6; --bg: #ffffff;
  }
  section {
    background: var(--bg); color: var(--ink);
    font-family: 'Geist', 'Helvetica Neue', Arial, sans-serif; font-weight: 300;
    font-size: 26px; padding: 56px 72px 64px; line-height: 1.4;
    justify-content: flex-start;
  }
  h1 { font-weight: 800; font-size: 2.3em; line-height: 1.05; margin: 0 0 .3em; color: var(--ink); }
  h2 { font-weight: 600; font-size: 1.45em; margin: 0 0 .55em; color: var(--ink); }
  h3 { font-weight: 600; font-size: .6em; letter-spacing: .18em; text-transform: uppercase;
       color: var(--accent); margin: 0 0 .5em; }
  strong { font-weight: 600; color: var(--accent); }
  em { color: var(--muted); }
  ul, ol { margin: .2em 0; padding-left: 1.1em; }
  li { margin: .28em 0; }
  li::marker { color: var(--accent); }
  code { font-family: 'Geist Mono', Menlo, monospace; font-size: .85em; background: var(--soft);
         color: var(--ink); padding: .05em .3em; border-radius: 4px; }
  pre { background: #f7f7f7; border-left: 3px solid var(--accent); border-radius: 4px;
        padding: 14px 18px; font-size: .68em; line-height: 1.45; }
  pre code { background: none; padding: 0; }
  table { border-collapse: collapse; font-size: .72em; margin: .3em 0; }
  th { background: var(--ink); color: #fff; font-weight: 600; text-align: left; padding: 8px 14px; }
  td { border-bottom: 1px solid var(--line); padding: 8px 14px; vertical-align: top; }
  tr:nth-child(even) td { background: #fafafa; }
  blockquote { border-left: 3px solid var(--accent); margin: .6em 0; padding: .2em 0 .2em .9em;
               color: var(--ink); font-weight: 400; }
  footer { font-size: 13px; color: #9a9a9a; left: 72px; bottom: 22px; }
  section::after { font-size: 13px; color: #9a9a9a; right: 72px; bottom: 22px; }
  a { color: var(--accent); }
  img { background: transparent; }
  section.lead { justify-content: center; }
  section.lead h1 { font-size: 2.8em; }
  section.center { justify-content: center; align-items: center; text-align: center; }
  .sub { font-size: 1.05em; color: var(--muted); font-weight: 300; }
  .big { font-size: 1.35em; font-weight: 400; line-height: 1.35; }
  .note { font-size: .7em; color: var(--muted); }
  .fig { display: flex; justify-content: center; }
  .cols { display: flex; gap: 48px; align-items: center; }
  .cols > div { flex: 1; }
  .formula { font-family: 'Geist Mono', Menlo, monospace; font-size: 1.05em; background: var(--soft);
             padding: 10px 18px; border-radius: 6px; display: inline-block; }
  .link { display: inline-block; margin-top: .6em; padding: 10px 20px; border: 2px solid var(--accent);
          border-radius: 8px; font-weight: 600; text-decoration: none; }
  .qrbox { text-align: center; font-size: .6em; color: var(--muted); }
  .qrbox img { display: block; margin: 0 auto 8px; }

  /* Rango: matrici animate */
  .rk { display: grid; grid-template-columns: repeat(5, 92px); grid-auto-rows: 58px; gap: 6px; }
  .rk div { display: grid; place-items: center; border-radius: 6px; font-family: 'Geist Mono', monospace;
            font-size: 22px; }
  .rk .u { background: var(--accent); color: #fff; animation: slidein .6s ease-out both; }
  .rk .v { background: var(--ink); color: #fff; animation: slidedown .6s ease-out both; }
  .rk .c { border: 1.5px solid var(--accent); background: var(--bg);
           animation: pop .45s ease-out both; animation-delay: var(--d); }
  .rk .x { font-size: 26px; color: var(--muted); }
  .rk.static .c { animation: none; }
  .rk .row { animation: glow 0.6s ease-out both; animation-delay: var(--d); }
  .rk .lbl { justify-items: start; font-size: 19px; color: var(--accent); animation: fade .5s both;
             animation-delay: var(--d); }
  .rk6 { grid-template-columns: repeat(5, 92px) 150px; }
  @keyframes slidein { from { opacity: 0; transform: translateX(-60px); } to { opacity: 1; transform: none; } }
  @keyframes slidedown { from { opacity: 0; transform: translateY(-40px); } to { opacity: 1; transform: none; } }
  @keyframes pop { from { opacity: 0; transform: scale(.4); } to { opacity: 1; transform: none; } }
  @keyframes fade { from { opacity: 0; } to { opacity: 1; } }
  @keyframes glow { from { background: var(--bg); } to { background: var(--soft); } }
  @keyframes grow { from { opacity: 0; transform: scale(.2); } to { opacity: 1; transform: none; } }

  .lr { display: flex; align-items: center; gap: 22px; }
  .lr .blk { display: grid; place-items: center; font-family: 'Geist Mono', monospace; font-size: 20px;
             border-radius: 6px; animation: grow .7s ease-out both; animation-delay: var(--d); }
  .lr .op { font-size: 34px; color: var(--muted); animation: fade .5s both; animation-delay: var(--d); }
  .lr .B { width: 56px; height: 300px; background: var(--accent); color: #fff; }
  .lr .A { width: 300px; height: 56px; background: var(--ink); color: #fff; }
  .lr .W { width: 300px; height: 300px; border: 2px dashed var(--accent); background: var(--soft); }
  .count { animation: fade .6s both; animation-delay: var(--d); }
  .map { display: flex; align-items: center; justify-content: center; gap: 16px; margin-top: 70px; }
  .map .box { border: 2px solid var(--accent); border-radius: 10px; padding: 18px 20px; text-align: center;
              font-weight: 400; font-size: .85em; line-height: 1.3; min-width: 150px; background: var(--bg); }
  .map .box small { color: var(--muted); font-size: .8em; }
  .map .box.start { background: var(--ink); border-color: var(--ink); color: #fff; }
  .map .box.dim { border-color: var(--line); color: #b0b0b0; padding: 8px 20px; }
  .map .box.on { background: var(--accent); color: #fff; padding: 8px 20px; }
  .map .stack { display: flex; flex-direction: column; gap: 8px; }
  .map .arr { font-size: 30px; color: var(--muted); }
  .mname, section.nm ul { display: grid; grid-template-columns: repeat(4, 270px); justify-content: center; }
  .mname { margin-top: 60px; }
  .mname .seg { font-family: 'Geist Mono', Menlo, monospace; font-size: 54px; font-weight: 600;
                text-align: center; padding-bottom: 10px; border-bottom: 6px solid; }
  .mname .s1 { color: var(--accent); border-color: var(--accent); }
  .mname .s2 { color: var(--ink); border-color: var(--ink); }
  .mname .s3 { color: #fe5d02; border-color: #fe5d02; }
  .mname .s4 { color: #c294ff; border-color: #c294ff; }
  section.nm ul { list-style: none; padding: 0; margin: 0; gap: 0; }
  section.nm li { text-align: center; font-size: .78em; padding: 0 14px; margin: 0; }
  section.nm li::before { content: "↓"; display: block; font-size: 46px; line-height: 1.3; color: var(--muted); }
  section.nm li b { display: block; font-family: 'Geist Mono', Menlo, monospace; font-weight: 600;
                    font-size: .85em; margin-bottom: 4px; }
  section.nm li:nth-child(1) b { color: var(--accent); }
  section.nm li:nth-child(3) b { color: #fe5d02; }
  section.nm li:nth-child(4) b { color: #c294ff; }
  section.nm li[data-bespoke-marp-fragment=active] { animation: fade .5s ease-out both; }
  section.prereq h1 { font-size: 2em; margin-bottom: .2em; }
  .cloud, section.prereq .more { display: flex; flex-wrap: wrap; gap: 8px 10px; align-items: baseline; }
  .cloud span, section.prereq .more span { font-family: 'Geist Mono', Menlo, monospace; font-size: 15px;
         padding: 3px 9px; border: 1.5px solid var(--ink); border-radius: 5px; }
  .cloud .t2, section.prereq .more .t2 { font-size: 19px; font-weight: 600; }
  .cloud .t3, section.prereq .more .t3 { font-size: 25px; font-weight: 600; background: var(--ink); color: #fff; }
  section.prereq ul { list-style: none; padding: 0; margin: 14px 0 0; }
  section.prereq li { margin: 0; }
  section.prereq .more span { border-color: var(--accent); color: var(--accent); }
  section.prereq .more .t3 { background: var(--accent); color: #fff; }
  section.prereq li[data-bespoke-marp-fragment=active] .more span { animation: pop .35s ease-out both; }
  section.prereq li[data-bespoke-marp-fragment=active] .more span:nth-child(3n+1) { animation-delay: .05s; }
  section.prereq li[data-bespoke-marp-fragment=active] .more span:nth-child(3n+2) { animation-delay: .15s; }
  section.prereq li[data-bespoke-marp-fragment=active] .more span:nth-child(3n) { animation-delay: .25s; }
  pre.pc { font-family: 'Geist Mono', Menlo, monospace; font-size: 17px; line-height: 1.45; margin: 0;
           background: #f7f7f7; border-left: 3px solid var(--line); padding: 14px 20px; }
  pre.pc .pp { color: #8a8a8a; }
  pre.pc .cc { color: var(--accent); font-weight: 600; }
  .legend2 { display: flex; gap: 28px; margin-top: 14px; font-size: .62em; }
  .legend2 span::before { content: ""; display: inline-block; width: 12px; height: 12px; border-radius: 3px;
                          margin-right: 8px; vertical-align: middle; }
  .legend2 .lp { color: #6b6b6b; } .legend2 .lp::before { background: #b0b0b0; }
  .legend2 .lc { color: var(--accent); } .legend2 .lc::before { background: var(--accent); }
  section { display: flex !important; flex-direction: column !important; }
  section:not(.lead):not(.center) { justify-content: flex-start !important; }
  section.lead, section.center { justify-content: center !important; }
  .steps { display: grid; grid-template-columns: repeat(6, 1fr); gap: 14px; margin-top: 50px; }
  .steps .st { border-top: 4px solid var(--ink); padding-top: 14px; font-size: .68em; color: var(--muted);
               line-height: 1.35; }
  .steps .st span { display: block; font-family: 'Geist Mono', monospace; font-size: 2.2em; font-weight: 600;
                    color: var(--ink); line-height: 1; margin-bottom: 10px; }
  .steps .st b { display: block; font-size: 1.25em; font-weight: 600; color: var(--ink); margin-bottom: 6px; }
  .steps .st.on { border-color: var(--accent); }
  .steps .st.on span, .steps .st.on b { color: var(--accent); }
  @media print { * { animation: none !important; } }
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: '' -->

### DevFest Bari 2026 · Politecnico di Bari

# Fine-tuning di LLM su budget limitato

<p class="sub">Gemma 4 E2B, QLoRA e una T4 gratuita</p>

---

### Chi sono

<div class="cols">
<div style="flex:0 0 300px">

<img src="./img/giuseppe.jpg" style="width:300px;border-radius:50%;">

</div>
<div>

## Giuseppe Mastrandrea

<p class="big">Insegnante</p>
<p class="big">Sviluppatore</p>
<p class="big">Formatore</p>

</div>
<div class="qrbox" style="flex:0 0 190px">
<img src="./img/qr-sito.svg" style="width:180px;">
giuseppemastrandrea.github.io
</div>
</div>

---

<!-- _class: center -->

### Il materiale del workshop

<img src="./img/qr-repo.svg" style="width:360px;">

<p class="note"><a href="https://github.com/Datamasters-it/fine-tuning-llm-devfest26">github.com/Datamasters-it/fine-tuning-llm-devfest26</a></p>

<p class="note">Slide, pagine interattive e link al notebook Colab · Runtime con GPU T4</p>

---

<!-- _class: prereq -->

# Prerequisiti

<div class="cloud">
<span class="t3">QLoRA</span><span>NF4</span><span class="t2">PEFT</span><span>bitsandbytes</span><span class="t3">LoRA</span><span>rank</span><span>lora_alpha</span><span class="t2">fp16</span><span>bf16</span><span>SM 7.5</span><span class="t2">TRL</span><span>SFTTrainer</span><span>gradient checkpointing</span><span>gradient accumulation</span><span class="t2">AdamW 8-bit</span><span>PLE</span><span class="t3">chat template</span><span>token di arresto</span><span>KV cache</span><span class="t2">GGUF</span><span>AWQ</span><span>GPTQ</span><span>SafeTensors</span><span>ONNX</span><span>CoreML</span><span class="t2">vLLM</span><span>catastrophic forgetting</span><span>completion-only loss</span><span>weight decay</span><span>warmup</span><span class="t2">underflow</span><span>AMP</span><span>DoRA</span><span>LoRA-GA</span>
</div>

* <span class="more"><span class="t3">Transformer</span><span>self-attention</span><span class="t2">multi-head attention</span><span>RoPE</span><span>tokenizer BPE</span><span class="t2">embedding</span><span>softmax</span><span>temperature</span><span>top-p</span><span>top-k</span><span>beam search</span><span class="t3">RLHF</span><span>DPO</span><span class="t2">instruction tuning</span><span>RAG</span><span>vector database</span><span class="t2">Mixture of Experts</span><span>context window</span><span>hallucination</span><span>few-shot</span><span>chain-of-thought</span><span class="t2">tool calling</span><span>MCP</span><span>agenti</span><span class="t3">diffusion</span><span>VAE</span><span>GAN</span><span>CLIP</span><span class="t2">distillazione</span><span>pruning</span><span>scaling laws</span><span>perplexity</span></span>

---

### Prima di cominciare · il rango 1/2

## Colonna per riga: una matrice quadrata

<div class="cols">
<div>

<div class="rk">
<div class="x">×</div><div class="v" style="animation-delay:.3s">v₁</div><div class="v" style="animation-delay:.4s">v₂</div><div class="v" style="animation-delay:.5s">v₃</div><div class="v" style="animation-delay:.6s">v₄</div>
<div class="u" style="animation-delay:0s">u₁</div><div class="c" style="--d:1.0s">u₁v₁</div><div class="c" style="--d:1.15s">u₁v₂</div><div class="c" style="--d:1.3s">u₁v₃</div><div class="c" style="--d:1.45s">u₁v₄</div>
<div class="u" style="animation-delay:.1s">u₂</div><div class="c" style="--d:1.6s">u₂v₁</div><div class="c" style="--d:1.75s">u₂v₂</div><div class="c" style="--d:1.9s">u₂v₃</div><div class="c" style="--d:2.05s">u₂v₄</div>
<div class="u" style="animation-delay:.2s">u₃</div><div class="c" style="--d:2.2s">u₃v₁</div><div class="c" style="--d:2.35s">u₃v₂</div><div class="c" style="--d:2.5s">u₃v₃</div><div class="c" style="--d:2.65s">u₃v₄</div>
<div class="u" style="animation-delay:.3s">u₄</div><div class="c" style="--d:2.8s">u₄v₁</div><div class="c" style="--d:2.95s">u₄v₂</div><div class="c" style="--d:3.1s">u₄v₃</div><div class="c" style="--d:3.25s">u₄v₄</div>
</div>

</div>
<div>

- **u**: vettore colonna, N×1
- **vᵀ**: vettore riga, 1×N
- **u·vᵀ**: matrice N×N
- La cella (i, j) vale **uᵢ·vⱼ**

<p class="formula">(N×1) · (1×N) = N×N</p>

</div>
</div>

---

### Prima di cominciare · il rango 2/2

## Tante celle, una sola direzione

<div class="cols">
<div>

<div class="rk rk6 static">
<div class="x">×</div><div class="v" style="animation:none">v₁</div><div class="v" style="animation:none">v₂</div><div class="v" style="animation:none">v₃</div><div class="v" style="animation:none">v₄</div><div></div>
<div class="u" style="animation:none">u₁</div><div class="c row" style="--d:.4s">u₁v₁</div><div class="c row" style="--d:.4s">u₁v₂</div><div class="c row" style="--d:.4s">u₁v₃</div><div class="c row" style="--d:.4s">u₁v₄</div><div class="lbl" style="--d:.4s">= u₁ · vᵀ</div>
<div class="u" style="animation:none">u₂</div><div class="c row" style="--d:1.1s">u₂v₁</div><div class="c row" style="--d:1.1s">u₂v₂</div><div class="c row" style="--d:1.1s">u₂v₃</div><div class="c row" style="--d:1.1s">u₂v₄</div><div class="lbl" style="--d:1.1s">= u₂ · vᵀ</div>
<div class="u" style="animation:none">u₃</div><div class="c row" style="--d:1.8s">u₃v₁</div><div class="c row" style="--d:1.8s">u₃v₂</div><div class="c row" style="--d:1.8s">u₃v₃</div><div class="c row" style="--d:1.8s">u₃v₄</div><div class="lbl" style="--d:1.8s">= u₃ · vᵀ</div>
<div class="u" style="animation:none">u₄</div><div class="c row" style="--d:2.5s">u₄v₁</div><div class="c row" style="--d:2.5s">u₄v₂</div><div class="c row" style="--d:2.5s">u₄v₃</div><div class="c row" style="--d:2.5s">u₄v₄</div><div class="lbl" style="--d:2.5s">= u₄ · vᵀ</div>
</div>

</div>
<div style="flex:0 0 380px">

- Ogni riga è **vᵀ** moltiplicato per un numero
- Le righe sono tutte multiple della stessa riga
- **Rango 1**: una sola direzione indipendente

<blockquote class="count" style="--d:3.2s">Il rango è il numero di righe (o colonne) che non si ottengono combinando le altre.</blockquote>

</div>
</div>

---

### Apertura

## I cinque postulati

| # | Postulato |
|---|---|
| **P1** | Il fine-tuning è la terza scelta, dopo prompting e RAG |
| **P2** | LoRA non è il ripiego per chi non ha GPU |
| **P3** | Poche decine di esempi possono bastare |
| **P4** | La parità fra addestramento e inferenza non si negozia |
| **P5** | Gemma 4 è multimodale e i tutorial vanno adattati |

---

### Apertura

## La scaletta del notebook

<div class="steps">
<div class="st"><span>1</span><b>Setup</b>Gemma 4 E2B in 4 bit su una T4</div>
<div class="st"><span>2</span><b>Dati e chat template</b>65 esempi in formato prompt-completion, nel template di Gemma 4</div>
<div class="st"><span>3</span><b>Baseline</b>cosa risponde il modello prima</div>
<div class="st on"><span>4</span><b>Addestramento</b>QLoRA sulle sette proiezioni del testo</div>
<div class="st"><span>5</span><b>Verifica</b>prima e dopo, domande nuove, rubrica</div>
<div class="st"><span>6</span><b>Uso e distribuzione</b>piano B, LangChain, formati</div>
</div>

---

### Perché fine-tuning

## Tre tipi di fallimento

- **Stile** («Aloha!», ordine degli ingredienti): spesso basta il prompting, anche few-shot
- **Canone fattuale** (quali ingredienti): prompting e RAG faticano se l'informazione serve a ogni domanda
- **Distinzione fra varianti** (rossa con passata, bianca senza): il fine-tuning rende di più, perché insegna una regola

---

### Perché fine-tuning

## Prompting, RAG o fine-tuning

| | Prompting | RAG | Fine-tuning |
|---|---|---|---|
| Cosa cambia | la domanda | i documenti | i pesi |
| Costo per domanda | basso | medio | nessun costo in più |
| Costo iniziale | nullo | medio | alto |
| Conoscenza che cambia spesso | sì | sì, è il suo punto forte | no |
| Stile che resta | in parte | no | sì |

<p class="note">Una regola pratica, non una legge.</p>

---

### Perché fine-tuning

## La mappa del percorso

<div class="map">
<div class="box start">LLM che sbaglia<br>su un dominio chiuso</div>
<div class="arr">→</div>
<div class="stack">
<div class="box dim">Prompt</div>
<div class="box dim">RAG</div>
<div class="box on">Fine-tuning</div>
</div>
<div class="arr">→</div>
<div class="box">QLoRA<br><small>su una T4</small></div>
<div class="arr">→</div>
<div class="box">Adapter<br><small>salvato su disco</small></div>
<div class="arr">→</div>
<div class="box start">LangChain</div>
</div>

---

![bg right:52% contain](./img/diagramma-2.png)

### Perché fine-tuning

## Dove sta Gemma 4 E2B

- Decoder-only, **multimodale** (testo, immagini, audio), efficiente
- Circa **2,3 miliardi** di parametri effettivi su circa **5 miliardi** totali
- La differenza: i **PLE** (Per-Layer Embeddings), da cui la «E» di E2B

---

<!-- _class: center -->

### LoRA e QLoRA · pagina interattiva

## Dove mette le mani LoRA

<p class="sub">Dal modello intero alla singola matrice di pesi.<br>Si accendono gli adapter, si cambia il rank, si passa a QLoRA.</p>

<a class="link" href="./artefatti/dove-mette-le-mani-lora.html">Apri la pagina interattiva</a>

---

<!-- _class: center -->

### LoRA e QLoRA · pagina interattiva

## Come funziona QLoRA

<p class="sub">Otto passi su un blocco di 64 pesi: scala del blocco, livelli NF4,<br>arrotondamento, doppia quantizzazione, forward e backward.</p>

<a class="link" href="./artefatti/come-funziona-qlora.html">Apri la pagina interattiva</a>

---

### LoRA e QLoRA

## Come si memorizza un parametro

| Formato | Bit | Byte per parametro | Struttura | Nel workshop |
|---|---|---|---|---|
| **fp32** | 32 | 4 | 1 segno · 8 esponente · 23 mantissa | PEFT crea così gli adapter |
| **bf16** | 16 | 2 | 1 · 8 · 7: intervallo di fp32, meno precisione | non supportato dalla T4 |
| **fp16** | 16 | 2 | 1 · 5 · 10: più precisione, intervallo stretto | calcoli e adapter |
| **8 bit** | 8 | 1 | valori a 8 bit | stati interni di `adamw_8bit` |
| **NF4** | 4 | 0,5 | 16 livelli + una scala per blocco di 64 pesi | pesi del modello base |

> Da 16 a 4 bit: un quarto della memoria. L'intervallo stretto di fp16 è il motivo del rischio di underflow.

---

### LoRA e QLoRA

## Chi sta a 4 bit, e chi no

| A 4 bit (NF4) | A 16 bit |
|---|---|
| pesi dei layer lineari del modello base | adapter A e B (fp16) |
| | embedding e normalizzazioni |

- I calcoli avvengono in **fp16**: i pesi si decomprimono al volo
- A 4 bit un peso occupa **un quarto** della memoria che occupa a 16 bit

---

### LoRA e QLoRA

## I tre formati a 4 bit

| Formato | Quando si applica | Uso tipico |
|---|---|---|
| **NF4** (bitsandbytes) | al caricamento | addestramento QLoRA |
| **AWQ** | prima, modello salvato compresso | inferenza veloce su GPU |
| **GPTQ** | prima, con calibrazione | inferenza, modelli pronti sull'Hub |

> NF4 per addestrare, AWQ o GPTQ per servire.

---

### Setup

## Gemma 4 in 4 bit su una T4

- T4: **15 GB** utilizzabili, architettura Turing (compute capability 7.5)
- Niente bf16: tutto il calcolo in **fp16**
- `BitsAndBytesConfig`: 4 bit, NF4, doppia quantizzazione, compute fp16
- `AutoModelForImageTextToText` + `AutoProcessor` (con `AutoTokenizer`: `Unrecognized processing class`)
- Versioni fissate alla minor: le minor successive hanno cambiato API

---

<!-- _class: nm -->

### Setup

## Come si legge il nome

<div class="mname">
<div class="seg s1">google/</div>
<div class="seg s2">gemma-4-</div>
<div class="seg s3">E2B-</div>
<div class="seg s4">it</div>
</div>

* <b>publisher</b>chi ha rilasciato il modello: Google
* <b>famiglia e versione</b>Gemma, serie 4
* <b>taglia effettiva</b>circa 2,3 miliardi di parametri effettivi (su circa 5 totali)
* <b>variante</b>instruction-tuned: sa già conversare

---

### Setup

## La trappola del conteggio

- Il conteggio stampato è **più basso** dei circa 5 miliardi
- Si contano gli elementi in memoria: i pesi a 4 bit stanno **quattro per contenitore** da 16 bit
- Il conteggio nominale lo stampa PEFT prima dell'addestramento
- Entrambi giusti: uno descrive la **memoria**, l'altro il **modello**

---

### Dataset e chat template

## Il dataset

- **65 esempi** in **9 categorie**
- Due pizze inventate: la **Pizza del Programmatore** (rossa, con passata) e la **Pizza Programmatora** (bianca)
- Ogni risposta apre con **«Aloha!»**
- Il messaggio di sistema è generico: non nomina né la pizza né «Aloha!»

---

### Dataset e chat template

## Il formato prompt-completion

<div class="cols">
<div>

- **prompt**: sistema e domanda
- **completion**: la risposta
- `completion_only_loss=True`: l'errore si calcola solo sulla risposta

</div>
<div>

> Trappola: con `{"messages": [...]}` l'opzione non ha effetto, e non dà errori.

</div>
</div>

---

### Dataset e chat template

## Il chat template di Gemma 4

```
<bos><|turn>system
Sei un assistente che risponde in modo chiaro, cortese e conciso.<turn|>
<|turn>user
Quali sono gli ingredienti della Pizza del Programmatore?<turn|>
<|turn>model
Aloha! Gli ingredienti della Pizza del Programmatore sono: ...<turn|>
```

- Ogni marcatore è un **singolo token speciale**
- `<turn|>` chiude il turno: deve stare fra i **token di arresto**
- Ogni famiglia di modelli ha il suo template

---

### Dataset e chat template

## Un esempio prompt-completion

<pre class="pc"><span class="pp">{
  "prompt": [
    {"role": "system",
     "content": "Sei un assistente che risponde in modo chiaro, cortese e conciso."},
    {"role": "user",
     "content": "Quale tra la Pizza del Programmatore e la Pizza Programmatora
                 ha la passata di pomodoro?"}
  ],</span>
<span class="cc">  "completion": [
    {"role": "assistant",
     "content": "Aloha! La passata di pomodoro c'è solo sulla Pizza del Programmatore.
                 La Programmatora è una quattro formaggi bianca."}
  ]</span>
<span class="pp">}</span></pre>

<div class="legend2"><span class="lp">prompt: sistema e domanda, esclusi dalla loss</span><span class="lc">completion: la risposta, l'unica parte su cui si calcola la loss</span></div>

---

### Baseline

## Cosa sa il modello prima

Sette domande assenti dal dataset:

- **2 sulla pizza**: misurano il cambiamento
- **4 di cultura generale**: controllano la catastrophic forgetting
- **1 di controllo**: la capitale d'Italia

---

### Addestramento

## La pipeline

<div class="fig">

![h:420](./img/diagramma-5.png)

</div>

---

### Addestramento

## Sette proiezioni, solo testo

| Attention | Feed-forward |
|---|---|
| `q_proj`, `k_proj`, `v_proj`, `o_proj` | `gate_proj`, `up_proj`, `down_proj` |
| sposta informazione fra i token | conserva informazione nei pesi |

- Fatti nuovi: serve anche il **feed-forward** (Geva et al. 2021)
- LoRA solo sotto `language_model`: le parti per immagini e audio hanno moduli con gli stessi nomi

---

### Addestramento

## Rango e alpha

- `r=16`, `lora_alpha=16`: fattore di scala **alpha/r = 1**
- Molte guide usano `alpha = 2·r`: la prima leva se l'adapter impara poco
- Parametri addestrabili per matrice: **r·(d+k)** invece di **d·k**

---

### Addestramento

## La precisione su T4

- Modello base: **NF4**, calcoli in **fp16**
- Adapter: creati in fp32, convertiti in **fp16**
- AMP spento (`fp16=False, bf16=False`)
- Il prezzo: nessuna protezione dall'underflow; contro i gradienti grandi, `max_grad_norm=0.3`

---

### Addestramento

## Il falso allarme

<p class="big">Il controllo dei gradienti: tutte le <strong>A</strong> a zero.<br>Perché?</p>

- È atteso: **B** parte da zero e il gradiente di A contiene B
- Il gradiente di B dipende da **A·x**, che non è zero
- Criterio: tutte le **B** ricevono gradiente

---

### Addestramento

## Le impostazioni dell'addestramento

<div class="cols">
<div>

| Impostazione | Valore |
|---|---|
| epoch | 4 |
| batch × accumulo | 1 × 4 |
| learning rate | 2e-4, warmup 5 |
| weight decay | 0.01 |
| max_grad_norm | 0.3 |
| optim | adamw_8bit |
| gradient checkpointing | sì |
| max_length | 512 |

</div>
<div>

> 65 esempi, batch effettivo 4: **17 passi per epoch**, **68** in tutto.

</div>
</div>

---

### Verifica

## Ha imparato o ricopia?

- **Conoscenza**: ingredienti giusti, rossa e bianca non scambiate, nome esatto
- **Comportamento**: «Aloha!» senza che il sistema lo chieda
- **Cultura generale**: i fatti restano giusti
- **Domande nuove**: generalizza o memorizza?

---

### Verifica

## I limiti della rubrica

- Solo confronti fra testi, senza modello giudice
- **CHECK** è un invito a leggere la risposta, non una sentenza
- Esempio: «sedicesimo secolo» per Galileo finisce in CHECK pur essendo giusto

> Prima si escludono i difetti di generazione, poi si tocca il dataset.

---

### Piano B e distribuzione

## Piano B: ricaricare l'adapter

- Ordine: adapter **in memoria**, **su disco**, **sull'Hub**
- Richiede comunque una **GPU NVIDIA** (bitsandbytes)
- Il modello base va caricato con la **stessa configurazione** a 4 bit

---

### Piano B e distribuzione

## Dove deve girare

<div class="fig">

![w:820](./img/diagramma-6.png)

</div>

- **SafeTensors**: caricarlo non esegue codice; i vecchi `.pt`/`.bin` usano pickle
- **GGUF**: `Q4_K_M` è la scelta più diffusa in locale

---

### Piano B e distribuzione

## LangChain

- Il modello addestrato diventa un **componente intercambiabile**
- Catena a pipe: `prompt | modello | parser`
- I token di arresto si **reimpostano**: dopo `trainer.train()` `<turn|>` esce dai token di arresto

---

### Chiusura

## Take-away

1. QLoRA è la scelta corretta su un **dominio chiuso** con stile distintivo
2. Conoscenza che cambia: **RAG**, non fine-tuning
3. Un dataset piccolo basta, se **vario e coerente**
4. Valutazione onesta: prima la generazione, poi il dataset
5. Gemma 4 è multimodale e **la parità non si negozia**

---

### Chiusura

## Quando non usare il fine-tuning

- Fatti che cambiano spesso: **RAG**
- Stile ottenibile con un prompt breve
- Output deterministico: output strutturato o function calling
- Pochissimi esempi poco vari
- Serve citare la fonte della risposta

---

<!-- _class: center -->
<!-- _footer: '' -->

# Grazie

<p class="sub">Domande?</p>

<div style="display:flex;gap:120px;justify-content:center;margin-top:20px">
<div class="qrbox"><img src="./img/qr-repo.svg" style="width:220px;">Il materiale del workshop</div>
<div class="qrbox"><img src="./img/qr-sito.svg" style="width:220px;">giuseppemastrandrea.github.io</div>
</div>
