# Coborârea pe gradient stohastic: inerție și netezire exponențială

## Întrebările

- **40.** În ce constă avantajul metodei coborârii pe gradient stohastic în comparație cu metoda clasică a coborârii pe gradient?
- **41.** Care este motivația utilizării coborârii pe gradient stohastic cu inerție? În ce condiții aceasta poate converge mai lent decât metoda coborârii pe gradient?
- **42.** Cum influențează hiperparametrul β gradul de netezire exponențială?

## Conținut

| Fișier | Ce conține |
|---|---|
| `sgd_inertie_netezire.ipynb` | tot codul, cu explicații și interpretarea rezultatelor |
| `figuri/` | figurile din prezentare, generate de notebook |

Toate exemplele folosesc o dreaptă ŷ = a·x + b:
1. **GD** pe trei puncte: pașii metodei ajung la soluția exactă (a ≈ 0,64, b ≈ 0,95).
2. **GD vs SGD** pe 100 000 de puncte: la același volum de calcul, SGD ajunge mult mai repede la minim.
3. **Netezirea exponențială** a pierderii zgomotoase pentru β = 0,5, 0,9 și 0,98: β mare înseamnă netezire puternică, dar întârziere.
4. **Inerția**: într-o vale îngustă reduce oscilațiile (74 → 44 de pași); pe o funcție „rotundă” este mai lentă decât GD (6 → 60 de pași).

## Rulare

```bash
pip install -r requirements.txt
jupyter lab sgd_inertie_netezire.ipynb
```
