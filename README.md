# Calculadora em C++

Calculadora para o terminal com operações básicas, seno e cosseno. As funções matemáticas foram escritas do zero, sem usar a biblioteca `cmath`.

## Funcionalidades

- Expressões com vários números, como `10+5*2`
- Seno e cosseno em graus, calculados com séries de Taylor (você escolhe a quantidade de termos)
- Tratamento de divisão por zero

| Operador | Operação |
| --- | --- |
| `+` | Soma |
| `-` | Subtração |
| `*` ou `x` | Multiplicação |
| `/`, `\` ou `:` | Divisão |
| `^` ou `~` | Potência |
| `%` | Porcentagem: `10%50` calcula 10% de 50 |

## Como executar

Pré-requisito: um compilador C++, como o g++.

```bash
git clone https://github.com/gus7avoh/Calculadora.git
cd Calculadora
g++ codFinal.c++ -o calculadora
./calculadora
```

No Windows, execute `calculadora.exe`.

## Limitações

- As operações são feitas **da esquerda para a direita**, sem precedência: `1+2*3` resulta em `9`
- A expressão deve ser digitada sem espaços
- Não há suporte a parênteses nem a números negativos na expressão
- Compilada com versões recentes do g++, a opção de expressões é encerrada com erro, porque a função `visor` não tem `return`. Seno e cosseno funcionam normalmente

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
