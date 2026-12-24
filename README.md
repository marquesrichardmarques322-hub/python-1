# python-1


# Flight Radar (OpenSky + adsbdb)

Ferramenta em Python que mostra em tempo real os aviões que estão no ar, usando dados da OpenSky Network e informação de aeronaves da adsbdb.

## Como funciona
- Obtém os dados de voo da API pública da OpenSky Network.
- Enriquece cada aeronave com o registo e o modelo, através da adsbdb.
- Apresenta os resultados no terminal.

## Requisitos
- Python 3.10 ou superior
- Biblioteca `requests`

## Como usar
```bash
pip install requests
python flightradar2.py
```

## Exemplo de saída
(cola aqui um pequeno excerto do que o script mostra)
