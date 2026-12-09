# Atleta Lento

Blog personale di Michele Dalla Piazza, realizzato con Jekyll e Minimal Mistakes.

## Scrivere un articolo

Crea la cartella `_posts/` se manca e aggiungi un file Markdown chiamato `AAAA-MM-GG-titolo-breve.md`. Usa trattini e lettere minuscole nel nome del file. All’inizio inserisci:

```yaml
---
title: "Titolo dell’articolo"
---
```

Scrivi il testo dopo la riga di chiusura del front matter. Il titolo diventa l’intestazione della pagina, quindi usa `##` per le sezioni. Puoi aggiungere un campo `excerpt` per scegliere il testo mostrato nel feed RSS.

Per tenere un articolo in bozza, salvalo in `_drafts/` con un nome senza data. La cartella è ignorata da Git e resta locale. Quando il testo è pronto, spostalo in `_posts/` e aggiungi la data al nome.

## Visualizzare in locale

Dalla radice del progetto, esegui `bundle exec jekyll serve` e apri `http://localhost:4000`. Usa `bundle exec jekyll serve --drafts` se vuoi vedere anche le bozze. In questo progetto, `Ctrl+Shift+B` in VS Code avvia l’anteprima già configurata con le bozze. Dopo una modifica a `_config.yml`, riavvia il server.

## Pubblicare

Esegui `bundle exec jekyll build` e controlla che l’articolo compaia nell’archivio e nel feed `/rss.xml`. Registra il file sorgente in Git. Se GitHub Pages è configurato per compilare il ramo di pubblicazione, invia il commit a quel ramo quando vuoi rendere pubblico l’articolo. Dopo il deploy verifica l’articolo sul dominio del blog. La directory generata `_site/` resta fuori da Git.
