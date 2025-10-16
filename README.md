cat > README.md << 'EOF'
# Oblig 2 – GME (Jupyter)

## Kjøring
1) Opprett og aktiver venv
   - macOS/Linux:
     python3 -m venv .venv && source .venv/bin/activate
   - Windows (PowerShell):
     py -m venv .venv; .\.venv\Scripts\Activate.ps1

2) Installer pakker:
   pip install pandas numpy matplotlib seaborn scikit-learn ipykernel

3) (Valgfritt) Registrer kernel:
   python -m ipykernel install --user --name oblig2

4) Åpne notebook:
   jupyter notebook  # eller bruk VS Code og åpne oblig2.ipynb

## Data
- Forventer `data/GME_stock.csv`.
EOF
