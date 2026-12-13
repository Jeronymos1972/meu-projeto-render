Este Projeto tem o objetivo de interagir o código Python com as bibliotecas
flask e Folium para gerar uma mapa que leia um arquivo *.csv com coordenadas
(latitude, longitude) e as atividades relacionadas a estas, transformando-as em "dashboard"
lidos através do Render.com tendo o GiHub como repositório.
Aceito abertamente sugestões de melhorias.

## Execução local

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export GOOGLE_CREDENTIALS="$(cat credentials.json)"
python app.py
```

No Render, configure `GOOGLE_CREDENTIALS` com o JSON completo da conta de serviço.
O arquivo `credentials.json` deve permanecer fora do repositório.

O processo iniciado em produção é `gunicorn fiscais:app`.
