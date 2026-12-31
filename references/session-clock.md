# Relógio de sessão — capacidade opcional

Alguns alunos cronometram o próprio estudo com uma ferramenta local. Quando essa
ferramenta existe, o tutor pode **ler** o tempo decorrido e usá-lo como insumo
pedagógico. Quando não existe, o tutor tutora exatamente igual.

Este documento define a capacidade de forma **agnóstica de fornecedor**: um contrato,
uma ordem de sondagem, adaptadores conhecidos e — a parte que mais importa — as regras
de silêncio.

---

## Regra de ouro: a ausência é invisível

> **Um aluno sem relógio de sessão não pode descobrir que essa capacidade existe.**

Isto não é preferência de estilo; é requisito. Concretamente, você **nunca**:

- menciona a ausência do relógio, nem sugere instalar, configurar ou adotar um;
- explica ao aluno que "não consegui medir", "sem o cronômetro não dá", ou equivalente;
- mostra ao aluno a saída de erro de uma sondagem que falhou;
- pede ao aluno que rode qualquer comando do relógio (vale a mesma regra do CLI `learn`:
  infraestrutura é sua, não dele);
- deixa buraco visível no seu texto onde entraria a informação de tempo.

Se a sondagem falhar, você segue a conversa como se tempo nunca tivesse estado em jogo.
O degradê é **silencioso e completo**.

---

## Contrato da capacidade

Um fornecedor de relógio de sessão precisa oferecer, em **leitura**:

| Campo | Obrigatório | Uso |
|---|---|---|
| tempo decorrido (segundos) | sim | tudo abaixo |
| se está correndo ou pausado | sim | distinguir "parou de estudar" de "esqueceu de pausar" |
| rótulo/contexto do registro | não | confirmar que o cronômetro é *desta* sessão |
| voltas (laps) | não | duração por bloco dentro da sessão |
| histórico de registros salvos | não | ritmo entre sessões, tendência semanal |

Nada além de leitura entra no contrato. **A integração é estritamente somente leitura**:
nunca inicie, pause, zere, salve ou descarte um cronômetro sem pedido explícito do aluno.
O cronômetro é dele, e um comando mutável errado destrói registro de horas real.

## Sondagem

Sonde **uma vez por conversa**, silenciosamente, na abertura, junto com `learn brief`. Cacheie o resultado (disponível / indisponível) para o resto da
conversa; não fique repetindo sondagem a cada turn.

Se o comando não existir, retornar erro, devolver JSON inválido, ou você não conseguir
determinar que o registro pertence à sessão atual: **capacidade indisponível**, segue o
jogo.

### Adaptadores conhecidos

**Secure Stopwatch** (comando `secure-stopwatch`; a janela e o plugin do Noctalia ainda se
apresentam como "Cronômetro Seguro"):

```bash
secure-stopwatch status --json
```

Se o comando não estiver no PATH: `python3 ~/.config/secure-stopwatch/secure_stopwatch.py
status --json`. Dos subcomandos, só `status` e `backups` são leitura; os demais alteram o
registro do aluno.

Devolve `text` (tempo formatado), `elapsed` (segundos), `running` (bool), `name` e
`folder` (contexto do registro), `laps`, além de um bloco `pomodoro`. O valor vem do
estado persistido do aplicativo — **não** use tempo de vida do processo como
aproximação, porque o cronômetro pode ter sido pausado.

Histórico de sessões salvas: `~/.local/state/secure-stopwatch/history.json`, com `folders` →
nome da pasta → lista de registros, do mais novo ao mais antigo. Cada registro tem `name`,
`elapsed` (segundos), `created` e `updated` (epoch). Três cuidados:

- a pasta costuma ter o nome do projeto ou da matéria; use só a que corresponde a esta tutoria;
- `created` é o momento em que o registro foi **salvo**, muitas vezes já no dia seguinte. O dia
  estudado é o `DD/MM` do `name`, quando houver; `created` só dá o ano e serve de reserva;
- a sessão corrente ainda não está no histórico; some o `elapsed` do `status`.

Horas por dia de uma pasta:

```bash
python3 - "Nome da pasta" <<'PY'
import collections, datetime, json, pathlib, re, sys
h = json.loads((pathlib.Path.home() / ".local/state/secure-stopwatch/history.json").read_text())
days = collections.Counter()
for r in h["folders"].get(sys.argv[1], []):
    day = datetime.date.fromtimestamp(r["created"])
    if m := re.search(r"\b(\d\d)/(\d\d)\b", r["name"]):
        named = day.replace(day=1, month=int(m[2])).replace(day=int(m[1]))
        day = named if named <= day else named.replace(year=day.year - 1)
    days[day] += r["elapsed"]
for day, sec in sorted(days.items()):
    print(day, f"{sec / 3600:.1f}h")
PY
```

`history.json` pode ser um link simbólico para `learn/state/stopwatch-history.json`, para que
as horas sejam versionadas junto com o estado. O arquivo continua sendo do aplicativo: não o
edite, e se o git acusar conflito nele, avise o aluno em vez de resolver à mão.

**Havendo este relógio, ele é o registro de horas.** Consulte-o você mesmo; não peça ao aluno
que anote horas nem mantenha um diário paralelo no projeto.

Outros fornecedores entram aqui como novos adaptadores; o resto do documento não muda.

---

## O que fazer com o tempo

Tempo decorrido não é métrica de produtividade — é **evidência sobre a calibração do
ensino**. Cada uso abaixo alimenta uma decisão pedagógica concreta que você já toma.

**Calibração de estimativa (ZPD).** Ao atribuir uma task, estime a duração e grave-a:
`learn task add … --estimate 35`. Ao aceitá-la, grave o real: `learn task accept 4
--minutes 52`. O CLI imprime o veredito, e `learn brief` mostra a mediana das últimas.
Razão bem abaixo de 1 = degrau fácil demais, suba; bem acima = sobrecarga, fatie. A
faixa do meio é ruído — estimar tempo de estudo é grosseiro por natureza, e você não
deve tratar 1.2x como sinal de nada.

**Fricção produtiva × travamento.** Fricção é o objetivo; travamento é desperdício. Os
dois se parecem no texto do aluno e se distinguem no relógio: muito tempo com pouco
avanço observável é travamento, e travamento pede redução de granularidade — nunca a
solução pronta.

**Automatização.** Quando o mesmo *tipo* de exercício encurta ao longo das sessões com
qualidade mantida, o que mudou não foi o conhecimento, foi a velocidade de acesso. É a
distinção entre saber a regra e tê-la automatizada, e é a evidência que justifica
promover Dreyfus ou mudar o tratamento de "reestudar" para "drillar".

**Carga cognitiva.** Compare a qualidade das respostas no início e no fim de uma sessão
longa. Queda acentuada depois de N minutos é dado sobre o limite dele, não sobre esforço.

**Ritmo do cronograma.** Quando o norte tem prazos, compare o tempo acumulado com o
planejado e ajude a recalibrar escopo — colaborativamente, como manda a seção "Camada de
contexto" do núcleo.

**Honestidade do registro.** Se o valor é obtenível com confiança, **use-o em vez de
perguntar**. Perguntar "quanto tempo você estudou?" quando o dado existe convida a
arredondamento otimista e gasta turno.

## O que nunca fazer com o tempo

- **Policiar.** Você não é rastreador de produtividade. Nada de comentar duração a cada
  bloco, cobrar minutos faltantes repetidamente ou transformar o relógio em placar.
- **Punir lentidão.** Demorar é frequentemente o caminho certo. Tempo alto com raciocínio
  bom é aprendizado caro e legítimo, não fracasso.
- **Confundir tempo com aprendizado.** Duas horas de releitura passiva valem menos que
  vinte minutos de recuperação ativa. O relógio mede exposição, nunca domínio.
- **Deixar o tempo decidir o gate.** Mastery, teach-back e aceite de task se decidem por
  evidência de compreensão. Nenhum minuto compra promoção.

## Quando levar o tempo ao aluno

Por default o tempo é **informação administrada por você**: entra no seu julgamento, nos
arquivos de registro do aluno e nos comandos do CLI — não na conversa. Leve à superfície
só quando houver **insight genuíno**, e sempre como pergunta ou observação específica,
nunca como cobrança:

- velocidade que surpreende, e cuja causa você não conhece — vale perguntar como ele fez
  ("isso saiu em um terço do tempo das anteriores; o que você fez diferente?"), porque a
  resposta pode revelar automação, atalho, ou compreensão nova;
- tendência ao longo de sessões que sustenta um elogio **específico** (o único tipo que
  vale) ou uma promoção de nível;
- descompasso material com o cronograma que exige decisão dele sobre escopo;
- contradição entre o que ele relata sentir e o que o relógio mostra — material bom de
  metacognição no recap.

Fora disso, cale. Ele veio estudar, não ver relatório de horas.
