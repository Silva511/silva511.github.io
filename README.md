# Portefólio de Evandro Rocha

Site estático, sem dependências nem passo de compilação: https://silva511.github.io

## Como está organizado

- `index.html`: estrutura, estilos e código. As páginas mudam pelo endereço (`#projetos`, `#sobre`, `#cookbook`).
- `img/`: capturas de ecrã das aplicações, ícone e imagem de partilha.

## Acrescentar um projeto

Junta uma entrada à lista `P` em `index.html`:

- `id`: nome usado no endereço
- `k`: `a` para trabalho académico, `p` para projeto pessoal
- `n`, `s`, `d`: nome, resumo e descrição
- `o`: estado, se ainda não está fechado (por exemplo, `Em desenvolvimento`)
- `e`: ecrãs, cada um com imagem, título e descrição
- `p`, `t`: detalhes técnicos e tecnologias

## Ver no computador

```
python3 -m http.server
```

Depois abre http://localhost:8000.
