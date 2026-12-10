# Uputstva za agente

## Komitovi i CI

- Sajt se gradi i objavljuje na GitHub Actions (`.github/workflows/jekyll.yml`)
  **samo** kada poruka komita sadrži `[run-ci]`.
- Zato u naslov svakog komita koji treba da se pojavi na sajtu dodajte `[run-ci]`,
  npr. `Dodaj filtere na stranicu prodaje [run-ci]`.
- Bez `[run-ci]` izmena ostaje samo u repozitorijumu i sajt se ne osvežava.
