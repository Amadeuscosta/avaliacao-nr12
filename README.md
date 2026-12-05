# Avaliação NR-12 — Pontes Rolantes

Página única, sem dependências externas. Todo o CSS, as fontes e o logo estão
embutidos no `index.html`.

## Publicar no GitHub Pages (gratuito)

1. Crie um repositório **público** no GitHub (ex.: `avaliacao-nr12`).
2. Envie **o conteúdo desta pasta** para a raiz do repositório:
   `index.html`, `.nojekyll` e este `README.md`.
3. No repositório: **Settings → Pages → Source: Deploy from a branch →
   Branch: main → Folder: / (root) → Save**.
4. Em um ou dois minutos a página fica em:
   `https://SEU-USUARIO.github.io/avaliacao-nr12/`
5. Gere o QR com essa URL:
   `python3 scripts/avaliacao_qr.py "https://SEU-USUARIO.github.io/avaliacao-nr12/"`

## Antes do treinamento

- Teste no celular: preencha, envie e confira a nota.
- Envie uma resposta de teste, apague a linha na planilha do Google e o CPF
  volta a ficar livre.
- A tela final mostra **apenas a nota em porcentagem**; o aluno nunca vê o
  que acertou ou errou.

## Depois do treinamento

Na planilha do Google (aba `Avaliacoes`): **Arquivo → Fazer download → CSV**.
O arquivo já sai no formato que o gerador de certificados lê:

```
python3 scripts/certificado.py --lote AVALIACAO.csv
```

## Estrutura

| arquivo | função |
|---|---|
| `index.html` | o formulário (é o que o QR abre) |
| `.nojekyll` | impede o Jekyll de processar a página |
| `gas/Code.gs` | código do Apps Script — **não** publique junto |
