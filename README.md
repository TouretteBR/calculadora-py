# calculadora-py

Uma calculadora simples em Python com as operações básicas.

## Instalação

```bash
pip install -r requirements.txt
```

## Uso

```python
from calculator import Calculator

calc = Calculator()
print(calc.add(2, 3))       # 5
print(calc.subtract(10, 4)) # 6
print(calc.multiply(3, 7))  # 21
print(calc.divide(15, 3))   # 5.0
```

## Operações suportadas

- Adição
- Subtração
- Multiplicação
- Divisão (com tratamento de divisão por zero)

## Licença

MIT
