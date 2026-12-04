---
name: revisar
description: Revisa um diff em dois eixos separados, padrões do repositório e aderência à task, em subagentes paralelos, com cheiros de código como base. Use quando invocarem /revisar, pedirem "revisa o código", "revisa a branch", "code review", ou ao fechar o /tdd antes do /conferir.
---

# Revisar

Lê o diff como um revisor e responde duas perguntas que não se misturam: **o código segue os padrões?** e **o código faz o que a task pediu?** Código impecável que implementa a coisa errada passa no primeiro eixo e falha no segundo; código que faz o pedido quebrando a convenção, o contrário. Relatar juntos deixa um esconder o outro. Entrada: ponto fixo de comparação (branch, commit, tag; padrão: a branch principal) e a task. Saída: dois relatórios lado a lado, sem ranking entre eles.

## Fluxo

1. **Fixar o ponto.** `git rev-parse <ponto>` resolve e `git diff <ponto>...HEAD` não está vazio; senão parar aqui. Anotar o comando do diff, `git log <ponto>..HEAD --oneline` e os arquivos não commitados, se houver.
2. **Achar a task**, nesta ordem: task do `/lapidar` na conversa, issue citada nos commits (`CRD-123`, `#45`), caminho que o usuário passou, arquivo de task da branch. Sem nenhuma: perguntar; se não existe, o eixo da task fica "sem task" no relatório.
3. **Achar os padrões:** `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/` de convenção, configuração de lint, e os padrões da casa injetados na sessão. Somar os cheiros de `references/cheiros.md`, que valem mesmo num repositório sem nada documentado.
4. **Dois subagentes em paralelo**, na mesma mensagem, cada um com o comando do diff e a lista de commits, e um pedido de até 400 palavras:
   - **Padrões:** recebe os arquivos do passo 3 e o texto inteiro de `references/cheiros.md`. Pedido: "Para cada trecho, (a) violação de padrão documentado, citando arquivo e regra; (b) cheiro da lista, nomeado, com o trecho. Violação documentada pode ser dura; cheiro é sempre julgamento. Padrão do repositório vence o cheiro. Ignorar o que o lint já pega."
   - **Task:** recebe a task inteira. Pedido: "(a) o que a task pede e falta ou está pela metade; (b) o que o diff faz e a task não pediu; (c) o que parece feito mas está errado. Citar a linha da task em cada achado."
5. **Juntar.** Os dois relatórios sob `## Padrões` e `## Task`, como vieram ou com limpeza leve. Não fundir nem reordenar achados entre eixos. Fechar com uma linha: quantos achados por eixo e o mais grave de cada um.

## Relatório

````markdown
## Revisão: <branch> desde <ponto> (<N> commits, <M> arquivos)

## Padrões
- **duro** `app/x.py:42`: comentário no código (padrões da casa, "Sem comentário").
- **julgamento** `app/y.py:10-30`: possível Feature Envy: `calcular` lê 6 campos de `Pedido` e nenhum do próprio objeto.

## Task
- **falta** "o aviso sai uma vez por dia" (critério 3): nada no diff deduplica.
- **não pedido** `front/` mudou: a task diz "não mudar o painel".

**Resumo:** padrões 2 (pior: comentário no código) · task 2 (pior: deduplicação ausente)
````

## Não faz

Não corrige: os achados voltam para o `/tdd`. Não roda testes nem prova critério com evidência: isso é o `/conferir`, que vem depois. Não aprova nem faz merge.

## Referências

| Arquivo | Quando ler |
|---------|-----------|
| `references/cheiros.md` | No passo 3, para passar inteiro ao subagente de padrões |
