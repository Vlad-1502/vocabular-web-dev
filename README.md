# Vocabular Web Dev

Glosar web dev în română, făcut pentru lucrul cu Claude Code. Termenii rămân în engleză, explicațiile sunt în română, iar fiecare termen vine cu un exemplu concret și o frază gata de copiat în prompt.

## Ce conține

| Secțiune | Conținut |
|---|---|
| Glosar | 133 de termeni în 10 categorii, pe 3 niveluri (Esențial, Util, Avansat), cu căutare și linkuri între termeni |
| Stack pe proiect | 10 tipuri de proiect: stack recomandat, ce să eviți, riscul principal, unghiul de business, prompt de start |
| Tehnologii | 58 de unelte, cu „folosește când” și „evită / atenție” |
| Prompturi | structura unui prompt, perechi vag / precis, fraze de control |
| Resurse | metodă de învățare și resurse grupate pe scop |
| Flashcards | exersare pe niveluri; progresul se salvează în browser (localStorage) |

## Cum o folosești

E un singur fișier, `index.html`, fără build și fără dependențe. Îl deschizi direct în browser.

Secțiunile au linkuri directe: `index.html#glosar`, `#proiecte`, `#tehnologii`, `#prompturi`, `#resurse`, `#flashcards`.

## Publicare pe GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → `main`, folder `/ (root)`.

Pe planul GitHub Free, Pages merge doar pe repo-uri publice; pentru un repo privat ai nevoie de GitHub Pro sau Team.

## Cum adaugi sau modifici conținut

Tot conținutul stă în scriptul de la finalul lui `index.html`:

- `T(termen, nume complet, categorie, nivel, definiție, exemplu, prompt, [termeni înrudiți])` adaugă un termen în glosar. Categoriile sunt `arh`, `fe`, `be`, `db`, `sec`, `ops`, `qa`, `tool`, `ai`, `cc`; nivelul e `1`, `2` sau `3`.
- `K(grup, nume, ce este, folosește când, evită când)` adaugă o tehnologie.
- `PROJECTS`, `PAIRS`, `CTRL`, `STEPS` și `RES` conțin tipurile de proiect, prompturile și resursele.

Numele din „termeni înrudiți” trebuie să fie identice cu numele unui termen existent; altfel apar ca text simplu, fără link.
