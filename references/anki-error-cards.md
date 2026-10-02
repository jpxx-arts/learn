# Cartões Anki de erros pessoais

Use este protocolo quando o aluno quiser transformar os próprios erros em revisão espaçada.

## Objetivo

O log mede quais padrões realmente se repetem. O baralho treina decisões pequenas e reutilizáveis sem inundar o aluno com cada deslize isolado.

## Arquivos

Mantenha em `learn/anki/`:

- `error-log.tsv`: uma linha para cada ocorrência confirmada;
- `cards.tsv`: cartões únicos prontos para importar no Anki.

O log deve conter estas colunas, separadas por tabulação:

```text
date	error_key	source	learner_form	target_form	category	notes
```

Use a mesma `error_key` para manifestações do mesmo mecanismo. Preserve a formulação real do aluno em `learner_form`; não invente citações quando a transcrição for incerta.

O baralho deve ser um arquivo de texto UTF-8 separado por tabulação:

```text
#separator:Tab
#html:true
#tags column:3
#columns:Front	Back	Tags
```

Cada linha seguinte contém `Front`, `Back` e `Tags`. Mantenha um cartão por decisão linguística, não necessariamente um cartão por frase ou ocorrência.

## Quando registrar

Registre uma ocorrência somente quando:

1. a forma produzida pelo aluno for conhecida com confiança;
2. ela for inadequada para o significado que ele pretendia;
3. a correção tiver sido verificada durante a revisão.

Não registre como erro pessoal uma hipótese baseada apenas em reconhecimento de voz incerto. Um typo isolado e reconhecido como falta de atenção pode entrar no log, mas não deve gerar cartão automaticamente.

## Quando criar um cartão

Antes do cartão, peça ao aluno que tente reparar a frase. Crie ou atualize o cartão após ele entender e aceitar a distinção. Um cartão é justificável quando ao menos um destes critérios se aplica:

- o mesmo mecanismo apareceu duas vezes;
- o erro compromete clareza, significado ou imagem profissional;
- o aluno explicitamente quer memorizar a distinção.

Ocorrências posteriores incrementam o log, não duplicam o cartão. Atualize o exemplo apenas se o novo contexto tornar a decisão mais clara ou transferível.

## Construção do cartão

- Frente: contexto pessoal curto e uma decisão objetiva.
- Verso: resposta, contraste mínimo e explicação breve.
- Use terminologia gramatical somente no nível já aprendido pelo aluno.
- Inclua alternativas corretas quando a escolha depender do significado.
- Adicione tags estáveis, como `personal-error`, a categoria e a data de origem.
- Evite pedir tradução integral, decorar parágrafos ou corrigir vários mecanismos no mesmo cartão.

Consulte o manual do Anki sobre importação de arquivos de texto para cabeçalhos, separadores, HTML e coluna de tags: <https://docs.ankiweb.net/importing/text-files.html>.
