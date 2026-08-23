# Calculadora iOS

Uma réplica da calculadora do iPhone em um único arquivo HTML — sem build, sem dependências, sem framework. Abra o `index.html` e pronto.

## Comportamentos fiéis ao original

- **AC vira C** assim que você digita algo, e volta a ser AC depois de limpar
- **A tecla de operação fica invertida** (fundo branco, símbolo laranja) enquanto a operação está pendente
- **Limite de 9 dígitos**, agrupamento em pt-BR (`1.234.567`) e vírgula decimal
- **`=` repete a última operação** se você apertar de novo
- A fonte do visor **encolhe** conforme o número cresce
- Divisão por zero mostra `Erro`

## Teclado

| Tecla | Ação |
|---|---|
| `0`–`9` | dígitos |
| `,` ou `.` | vírgula decimal |
| `+` `-` `*` `/` (ou `x`) | operações |
| `Enter` ou `=` | calcula |
| `%` | porcentagem |
| `n` | troca o sinal |
| `Backspace` | apaga o último dígito |
| `Esc` | limpa |

## Tema

Segue o tema do sistema automaticamente: preto puro com laranja `#FF9F0A` no escuro, cinza claro do iOS no claro.

## Publicar no GitHub Pages

Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`. O site fica disponível em `https://vitorprebianca.github.io/calculadora-claude/`.
