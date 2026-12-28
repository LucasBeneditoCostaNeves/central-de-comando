# central-de-comando

Central de controle de projetos: meta em reais, andamento, ganhos, custos, tarefas, ideias e diário.

## Painel

O painel inteiro está em [`painel/index.html`](painel/index.html): HTML, CSS e JavaScript em um arquivo só, sem etapa de build.

- Ele roda dentro do Claude, que guarda os dados e permite instalar o painel como aplicativo no Windows.
- Aberto direto no navegador, mostra só um aviso, porque não tem acesso aos dados.
- Subir uma mudança aqui não atualiza o painel instalado. Depois do push, peça ao Ultron para atualizar.

## Dados

Os dados ficam no Claude, fora deste repositório. Os valores são guardados em centavos.

| Coleção | Campos |
|---|---|
| `projetos` | titulo, status, texto, proximo, andamento (0 a 100 ou vazio) |
| `ganhos` | valor, projetoId, projetoNome, data, texto |
| `custos` | texto, valor, projetoId, projetoNome, data, repete, fim |
| `tarefas` | titulo, quem, texto, feito |
| `ideias` | titulo, texto |
| `diario` | titulo, projeto, texto |
| `config/meta` | valor, inicio, prazo, base |

Um custo mensal é um registro só. O painel calcula um lançamento por mês, até hoje ou até a última cobrança (`fim`).

Não suba valores, senhas nem chaves para este repositório.
