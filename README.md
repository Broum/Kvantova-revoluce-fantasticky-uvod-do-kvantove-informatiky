# Kvantová revoluce – fantastický úvod do kvantové informatiky

<p align="center">
  <a href="https://www.grada.cz/kvantova-revoluce-15155/">
    <img src="img/obalka.webp" alt="Obálka knihy Kvantová revoluce – fantastický úvod do kvantové informatiky" width="300">
  </a>
</p>

Doprovodné Jupyter notebooky ke knize
**[Kvantová revoluce – fantastický úvod do kvantové informatiky](https://www.grada.cz/kvantova-revoluce-15155/)**
(Grada Publishing), českému překladu polské knihy *Rewolucja stanu – fantastyczne
wprowadzenie do informatyki kwantowej*.

Kniha spojuje komiks s odborným výkladem. Notebooky v tomto repozitáři obsahují
kompletní kód z kapitoly *Implementace kvantových algoritmů*. Algoritmy z příběhu
v nich můžete sami spustit na simulátoru kvantového počítače v knihovně
[Qiskit](https://www.ibm.com/quantum/qiskit) a dále s nimi experimentovat.

## Notebooky

| Notebook | Obsah | Spustit |
|---|---|---|
| [`hazeni_minci.ipynb`](hazeni_minci.ipynb) | **Hra s otáčením mince**: Zkouška přírodou z komiksu a výhoda kvantové strategie Eve. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Broum/Kvantova-revoluce-fantasticky-uvod-do-kvantove-informatiky/blob/main/hazeni_minci.ipynb) |
| [`kvantovy_zamek.ipynb`](kvantovy_zamek.ipynb) | **Kvantový zámek**: implementace kvantového zámku a pokus o padělání klíče. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Broum/Kvantova-revoluce-fantasticky-uvod-do-kvantove-informatiky/blob/main/kvantovy_zamek.ipynb) |
| [`kvantova_teleportace.ipynb`](kvantova_teleportace.ipynb) | **Kvantová teleportace**: protokol, kterým Eve v komiksu ukradla Brettův kvantový klíč. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Broum/Kvantova-revoluce-fantasticky-uvod-do-kvantove-informatiky/blob/main/kvantova_teleportace.ipynb) |

Před spuštěním notebooku doporučujeme přečíst příslušnou část knihy s rozborem algoritmu.

## Jak notebooky spustit

### V Google Colab (doporučeno, bez instalace)

1. Klikněte na tlačítko **Open in Colab** u vybraného notebooku v tabulce výše.
   Stačí účet Google, na svém počítači nic neinstalujete.
2. Spusťte první buňku s kódem. Ta do Colabu nainstaluje potřebné knihovny:

   ```python
   !pip install -q "qiskit~=2.0" qiskit-aer pylatexenc matplotlib
   ```

3. Poté spusťte zbývající buňky postupně (`Shift+Enter`), nebo všechny najednou
   z nabídky **Runtime → Run all** (v české verzi **Prostředí runtime → Spustit vše**).

### Na vlastním počítači

Potřebujete Python 3.10 nebo novější. Doporučujeme vytvořit si samostatné
virtuální prostředí:

```bash
git clone https://github.com/Broum/Kvantova-revoluce-fantasticky-uvod-do-kvantove-informatiky.git
cd Kvantova-revoluce-fantasticky-uvod-do-kvantove-informatiky

python3 -m venv venv
source venv/bin/activate          # ve Windows: venv\Scripts\activate

pip install "qiskit~=2.0" qiskit-aer pylatexenc matplotlib jupyter
jupyter notebook
```

V prohlížeči se otevře Jupyter, ve kterém otevřete požadovaný notebook. První
instalační buňku (`!pip install ...`) můžete přeskočit, protože knihovny už máte
nainstalované.

### Otestované verze

Notebooky byly otestovány na čisté instalaci s Pythonem 3.12, Qiskitem 2.6.3
a Qiskit Aer 0.18.4. Na začátku každého notebooku se vypíší verze použitých
knihoven, což se hodí při hledání příčiny případných problémů.

Výsledky některých buněk jsou náhodné (měření kvantového stavu, náhodně zvolený
úhel u teleportace), proto se mohou při každém spuštění mírně lišit od výstupů
uvedených v knize.
