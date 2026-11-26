# Cómo regenerar los resultados del TP4

Requisitos: Python 3 y LTspice instalados. Todos los comandos se corren desde la carpeta `TP4`.

## 0. Instalar las bibliotecas (una sola vez)
```powershell
pip install spicelib numpy scipy matplotlib
```

## 1. Simular (LTspice, ~3 min) → `resultados/*.pkl`
```powershell
python scripts/simular_tp4.py
```
Se puede correr un solo estudio: `nominal`, `peor`, `mc`, `osc` u `oscmc`.
```powershell
python scripts/simular_tp4.py nominal
```

## 2. Graficar (segundos, sin LTspice) → `figs/*.png` y `figs/pkl/*.pkl`
```powershell
python scripts/graficos_tp4.py
```

## 3. Abrir una figura interactiva (zoom, cursor, ejes)
```powershell
python scripts/abrir_figura.py
```
Muestra la lista y pide el número. También se puede abrir por nombre:
```powershell
python scripts/abrir_figura.py sim_ci_total
```

> Si solo cambiaste el estilo de un gráfico, alcanza con el paso 2: los datos ya están guardados.
> Si cambiaste un esquemático `.asc` o un valor del diseño, corré los pasos 1 y 2.

## Demo rápida para la presentación (~30 s)
```powershell
python scripts/simular_tp4.py nominal
python scripts/abrir_figura.py sim_ci_total
```
