# Passo a passo

0) Abrir um terminal

1) Lembrar de adicionar o ambiente virtual com as variáveis:

```
python3 -m venv .venv
```

2) Garantir que os arquivos foram criados olhando a pasta na lateral (Explorer) -> Haverá a criação de uma pasta .venv

3) Ao utilizar o windows, rodar:
```
.venv\Scripts\Activate
```

Deverá ocorrer uma atualização mostrando o ambiente virtual ativo (.venv)

4) Adicionar as bibliotecas como requirements - precisam ser instaladas no ambiente virtual para utilizar. Para fazer isso, adicionar um novo arquivo (atalho Ctrl + N), adicionar o seguinte texto das bibliotecas com as respectivas versões:
```
pandas==2.2.3
streamlit==1.44.1
plotly==5.24.1
```
Salvar com o nome requirements.txt.

Caso haja algum problema, talvez pode ser incompatibilidade de versões da biblioteca com a versão do Python

5) Rodar o comando para instalar as bibliotecas listas
```
pip install -r requirements.txt
```