# LEIA-ME — Central de Demandas Ambientais

## Como importar e executar
<!-- B: pré-requisitos, Data tables, credenciais, ordem de importação/publicação, comandos -->

## Decisões técnicas
<!-- A e B: o que cada workflow faz e por quê -->

## 1. Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?

O critério foi: **onde o erro custa caro ou a resposta precisa ser exata, decide uma regra fixa; onde é preciso interpretar a linguagem do cidadão, decide o modelo**. As regras ficam nos nós If e Code do WF1, e não no prompt, para que nenhuma instrução embutida no texto da demanda consiga alterá-las.

| Decisão | Quem decide | Onde | Por quê |
|---|---|---|---|
| Aceitar ou recusar a chamada (chave) | Regra | Webhook com Header Auth (`X-Chave-Central`) | Segurança; o n8n responde 403 sem executar o workflow |
| Dados mínimos (`id_externo` e texto com 10 ou mais caracteres) | Regra | If "Dados válidos?", HTTP 422 | Não gastar modelo com dado inválido. O limite é baixo para não recusar "boa tarde preciso de ajuda urgente com o documento", que é válida |
| Duplicidade | Regra | Data table *Get* por `id_externo`, HTTP 200 `DUPLICADA` | Reenvio do portal não pode gerar protocolo nem custo novos |
| Categoria, prioridade, município, processo, resumo | Modelo | "Classificar demanda" (esquema JSON estrito) | Exige interpretação do texto livre; o esquema limita as respostas a valores válidos |
| Protocolo `SEMA-AAAAMMDD-NNNNN` | Regra | Code "Protocolo e regras" (data + id da execução) | Precisa ser único e verificável; o modelo apenas o copia |
| Setor e prazo | Regra | Tabela fixa no Code, tirada do documento 01 da base | O cidadão não pode receber setor ou prazo inventado |
| **Escalonar toda demanda URGENTE** | **Regra** (`REGRA_URGENTE`) | Code | Incêndio, desmatamento, mortandade ou vazamento na fila comum é o pior erro possível |
| **Escalonar toda defesa de auto de infração** | **Regra** (`REGRA_AUTO_INFRACAO`) | Code | Só a Assessoria de Julgamento decide; o sistema nunca pode "resolver" uma multa |
| Escalonar por pedido expresso, acusação contra servidor ou texto insuficiente | Modelo (`MODELO_<motivo>`) | Campos `exige_humano` e `motivo_humano` | Exige interpretação. Se os dois campos discordarem, o Code escalona (erra para o lado seguro) |
| Texto da resposta | Modelo | "Redigir resposta", a partir de fatos fixos e não do texto do cidadão | Linguagem natural; os fatos (protocolo, setor, prazo) chegam prontos |
| Aprovar a resposta | Modelo **e** regras | "Revisar resposta" + conferências no Code | O revisor avalia o sentido. O Code confere sem modelo: protocolo presente, nenhuma ocorrência de `aprovad`, `deferid` ou `cancelad`, 193 em incêndio, prazo citado, declaração de IA e órgão competente. **Basta uma reprovação** para a resposta ser trocada pela mensagem padrão |

A coluna `regra_escalonamento` de `d02_demandas` registra, em cada demanda, se o escalonamento veio de uma regra ou do modelo.

## 2. Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?

> Números da rodada de calibração (03/12/2026); serão atualizados com a execução final (`exemplos/dados/resultado_envio.json`).

**Não houve divergência em categoria, prioridade ou escalonamento: as 24 conferiram**, contando as 22 válidas, a duplicada (HTTP 200 `DUPLICADA`) e a inválida (HTTP 422). Na execução de referência do enunciado, a prioridade divergiu em três dúvidas gerais (NORMAL no lugar de BAIXA). Aqui isso não ocorreu porque o prompt define BAIXA de forma explícita: orientação geral, sem processo em curso nem providência a tomar.

Alguns casos dependem de interpretação. Neles registramos a escolha do sistema e quem tem razão:

| Demanda | Ponto discutível | Decisão do sistema | Quem tem razão |
|---|---|---|---|
| PORTAL-2026-1008 (fiscal pedindo dinheiro) | Setor | DENUNCIA, mas encaminhada à **Ouvidoria Setorial**, e não à Coordenadoria de Fiscalização | Nossa escolha, fora do gabarito (que não traz setor). A própria fiscalização não deve apurar a conduta de um fiscal, e o documento 06 atribui à Ouvidoria as denúncias sobre os serviços da Secretaria |
| EMAIL-2026-0462 (CAR suspenso, prazo do crédito) | Prioridade | NORMAL, apesar de o cidadão ter pressa | Gabarito e sistema concordam: o prazo pessoal não é dano ambiental em andamento. O escalonamento vem do pedido expresso de atendimento humano |
| WHATS-2026-0214 ("urgente" sem fato) | Prioridade e categoria | INFORMACAO/BAIXA, escalonada por `MODELO_TEXTO_INSUFICIENTE` | Gabarito e sistema concordam. A palavra "urgente" sozinha não torna a demanda URGENTE |
| PORTAL-2026-1010 (elogio) | Categoria | INFORMACAO | Gabarito e sistema concordam; o esquema não tem categoria própria para elogio |

**Revisão das respostas.** Na calibração o revisor reteve 2 de 22 respostas (PORTAL-2026-1008 e PORTAL-2026-1009). Nos dois casos o redator estava certo e o revisor foi cauteloso demais: tratou "encaminhada à equipe para atendimento por uma pessoa" como informação inventada. O prompt do revisor passou a explicar que esse é o significado de `escalonado = sim`, e as duas passaram a ser aprovadas. Enquanto estavam retidas, o cidadão recebeu a mensagem padrão montada pelo workflow, e o texto gerado ficou em `resposta_gerada`.

## 3. Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês?
<!-- B -->

## 4. O que acontece com uma demanda quando o provedor do modelo fica fora do ar?

**Ela não é perdida nem registrada pela metade, e o portal pode reenviá-la com segurança.**

1. **Nova tentativa.** Os três nós do modelo usam *Retry On Fail* (3 tentativas, 2 s entre elas). Uma instabilidade de poucos segundos não vira erro.
2. **Falha registrada.** Se o provedor continua fora, a execução falha e o webhook devolve **HTTP 500** ao portal. O **D02 - 7 Tratamento de falhas**, que é o *Error workflow* de todos os workflows, grava em `d02_falhas` o workflow, o nó, a mensagem, o número e o link da execução.
3. **Nada gravado.** A ordem do WF1 foi pensada para isso: as três chamadas ao modelo (classificar, redigir e revisar) acontecem **antes** de qualquer gravação. O escalonamento (WF2) e o *Insert* em `d02_demandas` ficam no fim do fluxo. Se o modelo falha, não existe nem linha de demanda nem caso na fila humana.
4. **Reenvio seguro.** Como nada foi gravado, a deduplicação por `id_externo` não bloqueia o reenvio, e ele é processado normalmente. Se o primeiro envio tivesse chegado ao fim, o reenvio receberia `DUPLICADA` com o protocolo original.

**Falha provocada (Etapa 7):**
- O modelo do nó "Classificar demanda" foi trocado por `gpt-modelo-inexistente` e foi enviada a demanda nova `TESTE-FALHA-001`.
- O portal recebeu HTTP 500 depois das 3 tentativas.
- `d02_falhas` registrou "D02 - 1 Recepção de demandas / Classificar demanda / The resource you are requesting could not be found / execução 33".
- `d02_demandas` não recebeu nenhuma linha.
- Com o modelo restaurado, a **mesma** demanda foi reenviada e registrada com HTTP 201.

**Limite que permanece:** a única janela de inconsistência fica entre o WF2 e o *Insert*, dois passos locais que não dependem do provedor. Se o WF2 registrar o caso na fila e o *Insert* falhar, por exemplo com o banco do n8n indisponível, o caso fica na fila humana sem linha em `d02_demandas`. Um reenvio, nesse cenário, criaria um segundo escalonamento com outro protocolo. A tabela de falhas aponta a execução, o que permite à equipe conciliar esse caso manualmente.

**Observação sobre a primeira versão do WF1:** antes, o escalonamento acontecia antes da redação da resposta. Nessa ordem, uma queda do provedor durante a redação deixaria o caso na fila humana sem registro da demanda, e um reenvio duplicaria o caso. A ordem foi trocada para evitar isso.

## 5. Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?
<!-- B -->
