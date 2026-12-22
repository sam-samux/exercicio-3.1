# Service Blueprint AS-IS: Atendimento ao Seguro-Desemprego pela URA da Caixa

**Versão documental, pendente de validação em campo.** Versão 1.1, com atores e sistemas da origem do dado. Data de referência: 21/12/2026. Base: `B_relatorio_assistente_v3.md`.

Este documento descreve o serviço como ele aparece nas fontes. Não avalia culpados nem propõe melhorias.

## 1. O que o blueprint mostra

1. **As falhas mais bem comprovadas nascem fora da URA e aparecem na ligação.** São a demora dos recursos no MTE (F1) e os dados de vínculo divergentes entre Empregador Web e eSocial (F2). Isso não quer dizer que sejam as mais graves ou as mais frequentes. [F] para as falhas, [I] para a leitura.
2. **No caminho principal, é o cidadão quem leva o caso da Caixa ao MTE.** Nenhuma passagem formal do atendente ao MTE foi encontrada [NE]. Os arquivos trocados entre os dois órgãos tratam de pagamentos, não de atendimentos. [I]
3. **A pessoa pode sair com um próximo passo e sem a causa.** A Caixa paga e informa; o MTE decide o direito. O atendente só pode explicar a causa se tiver o dado. [I]
4. **O interior da ligação é a parte menos segura do desenho.** Da identificação ao encerramento, quase tudo vem de um único trabalho acadêmico.

**Viés a considerar.** O TCU e a ouvidoria do ministério examinaram os canais do MTE. Não foi localizada avaliação equivalente da central da Caixa. Falta de prova contra a URA não é prova de que ela funcione bem.

## 2. Cenário e recorte

| Item | Definição |
|---|---|
| Quem | Trabalhador formal, dispensado sem justa causa |
| Situação | A **primeira** parcela não caiu, mais de 30 dias após o pedido, e a causa é desconhecida |
| Antes de ligar | Consultou um aplicativo e viu uma situação que não entendeu |
| Canal | 0800 726 0207, em horário de atendimento humano |
| Caminho principal | Não se satisfaz com a resposta automática, fala com o atendente e é orientado a procurar o gov.br ou a CTPS Digital, porque a pendência está no MTE |
| Fim da jornada | A pessoa tem um próximo passo, com ou sem a causa, ou liga de novo |
| Fora do recorte | Acompanhamento do recurso ou da reemissão até o pagamento; outras modalidades do benefício |

**Duas ressalvas sobre o cenário**
- O perfil é uma **suposição**. Não há dado público sobre quem usa o 0800 726 0207. [NE]
- O caminho principal é o **mais revelador**, porque atravessa todas as camadas. Não há prova de que seja o mais frequente.

## 3. Como ler

**Método.** Service blueprint segundo Shostack, com a evolução posterior da técnica. Shostack contribui com a linha de visibilidade, os fail points e os tempos de execução. As cinco camadas e as três linhas seguem a forma consolidada por autores posteriores (seção 11).

**Adaptações declaradas**
- **Linha de visibilidade como linha de percepção.** O serviço é só de voz. Acima da linha fica o que o cidadão ouve ou lê; abaixo, o que ele não percebe. Por isso a fala do atendente está no frontstage, embora parte da literatura ponha o contato telefônico no backstage.
- **Backstage com dois órgãos.** O MTE executa trabalho essencial (habilita, notifica, julga recurso, emite parcela) e por isso não aparece como suporte. A **fronteira organizacional** entre Caixa e MTE é uma anotação deste trabalho, não uma linha do método.
- **Suporte em três subfaixas.** Dados de vínculo, sistemas da central e pagamento. Isso separa o que falha antes da ligação do que falha durante.
- **Ator não é sistema.** Ator age e responde pelo que faz. Sistema registra e transporta o dado. Empregador Web, eSocial e CNIS são sistemas; empregador, MTE e Dataprev são atores (seção 4.3).

| Marca | Significado |
|---|---|
| [F] | Fato: fonte direta |
| [R] | Relato: imprensa ou trabalho acadêmico não verificável |
| [I] | Inferência deste trabalho ou do relatório |
| [NE] | Procurado e não encontrado |
| ⚠ Fn | Fail point, com o código do relatório |
| ⏳ | Ponto de espera |

## 4. Matriz do blueprint

As etapas E1 a E9 são as do relatório. E4 e E5 estão juntas porque a fonte descreve CPF e menu no mesmo passo.

### Visão geral

Resumo da matriz detalhada, que vem logo abaixo. "—" indica que nada foi documentado para a célula; [NE], que foi procurado e não encontrado.

| Camada \ Etapa | 1. Antes de ligar | 2. Liga | 3. Identifica-se e ouve a URA | 4. Espera na fila | 5. Fala com atendente | 6. Encerra | 7. Depois |
|---|---|---|---|---|---|---|---|
| **Evidências Físicas** | requerimento, notificação, apps, FAQ [F] | gravação de entrada [NE] | pedido de CPF, menu e mensagem em áudio [R] | aviso de fila [R] | voz do atendente [R] | protocolo ou SMS [NE] | resultado do recurso, crédito [F] |
| **Ações do Cidadão** | vê que a parcela não caiu e busca o telefone [R] | disca 0800 726 0207 [F] | digita CPF e escolhe opção [R] | espera ou desiste [R] | explica o caso [R] | ouve o desfecho [R] | leva o caso ao MTE [I] ou religa [R] |
| — *Linha de Interação* — | | | | | | | |
| **Frontstage** (perceptível) | canais da Caixa e do MTE [F] | URA atende 24 h [F] | URA pede CPF e informa a situação [R] | URA transfere [R] | atendente informa e orienta [R] | atendente ou URA encerra [R] | SAC, gov.br, 158, SINE [F] |
| — *Linha de Visibilidade* — | | | | | | | |
| **Backstage** (invisível) | **MTE** habilita e emite; **Caixa** valida e paga [F] | gestão de picos [NE] | **Caixa** localiza o cadastro [R] | **Caixa** distribui chamadas [R] | **Caixa** consulta sistemas; nível 2 [R] | **Caixa** registra [R] | **MTE** julga recurso; **Caixa** refaz crédito rejeitado [F] |
| — *Linha de Interação Interna* — | | | | | | | |
| **Processos de Suporte** | Empregador Web, eSocial, CNIS, lote semanal [F] | URA [F], PABX/ACD [R] | base consultada [NE] | PABX/ACD [R] | SISDE, SIISO [R] | CRM [NE] | lote semanal, movimento diário [F] |
| **⚠ Fail points** | **dados de vínculo divergentes (F2)**; canal com nomes diferentes (F4); notificação não vista (F5); parcela devolvida ou não creditada (F7); número ou horário errado (F29) | barreira de acesso (F18, vai até a etapa 5); fora do horário (F29) | resposta sem causa (F11); menu linear (F12); CPF não localizado (F16) | espera sem previsão (F13) | bloqueio mal explicado (F14); repetição de dados (F15); sistema fora do ar (F17); encaminhamento ao MTE (F8) | — | **recurso demorado (F1)**; ida e volta Caixa-MTE (F8) |

Em negrito, na última linha, as duas falhas mais bem comprovadas. Isso não indica gravidade.

### Matriz detalhada

| Camada | Antes (E1-E2) | Ligar (E3) | Identificar-se e ouvir (E4-E5) | Esperar (E6) | Falar com atendente (E7) | Encerrar (E8) | Depois (E9) |
|---|---|---|---|---|---|---|---|
| **EVIDÊNCIAS FÍSICAS** | Requerimento entregue pelo empregador; notificação digital [F] ⚠ F5. Telas da CTPS Digital e dos apps; FAQ e lista de telefones [F] ⚠ F4 | Gravação de entrada: texto [NE] | Pedido de CPF, menu e mensagem de situação, só em áudio [R] | Aviso de fila sem previsão nem posição [R] ⚠ F13 | Fala do atendente [R]; roteiro [NE] | Protocolo, SMS ou resumo [NE] | Notificação ou resultado do recurso; crédito e comprovante, se houver [F] |
| **AÇÕES DO CIDADÃO** | Percebe que a parcela não caiu; consulta o app; procura um telefone [R]. *Sem internet: vai direto ao telefone ou depende de outra pessoa* [I]. Pode escolher número ou horário errado [I] ⚠ F29 | Disca 0800 726 0207 [F] | Digita o CPF, escolhe a opção e ouve [R]. **Decisão 1:** encerra ou pede atendente | Aguarda ou desiste [R]; volume de desistência [NE] | Informa empregador, datas e contato; pergunta o motivo [R] | Ouve o desfecho e desliga [R] | Leva o caso ao MTE [I] ⚠ F8, espera ou liga de novo [R] |
| ═══ **LINHA DE INTERAÇÃO** ═══ | ═══ | ═══ | ═══ | ═══ | ═══ | ═══ | ═══ |
| **FRONTSTAGE: tecnologia** | *Caixa:* site, FAQ e apps [F]. *MTE:* gov.br e CTPS Digital [F] | URA atende 24 h [F] ⚠ F18 | URA pede CPF, oferece menu por teclas [R] ⚠ F12 e informa a situação de forma genérica [R] ⚠ F11 ⚠ F18. Robô de voz [NE] | URA transfere para a fila [R] ⚠ F18 | Sem ação documentada | Encerramento pela URA, se a pessoa não pediu atendente [R] | *Caixa:* apps. *MTE:* gov.br e CTPS Digital, inclusive para recurso [F] |
| **FRONTSTAGE: pessoa** | *MTE:* Central 158; SINE e unidades do ministério [F] | Nenhuma | Nenhuma | Nenhuma | Atendente confirma dados [R] ⚠ F15, informa e orienta [R] ⚠ F14 ⚠ F18. **Decisão 2:** causa da Caixa, do MTE ou não identificada | Atendente comunica o desfecho [R] | *Caixa:* SAC, Ouvidoria e agência. *MTE:* 158, SINE e superintendências [F] |
| ═══ **LINHA DE VISIBILIDADE** (percepção) ═══ | ═══ | ═══ | ═══ | ═══ | ═══ | ═══ | ═══ |
| **BACKSTAGE: Caixa** | Valida o arquivo do MTE, devolve o rejeitado, escolhe o meio de crédito e paga [F] ⚠ F7 | Gestão de picos [NE] | Localiza o cadastro pelo CPF [R] ⚠ F16; origem do dado falado [NE] | ⏳ Distribui chamadas [R]; dimensionamento e regra da fila [NE] | ⏳ Consulta manual e sequencial de sistemas [R]; nível 2 recebe caso escalado [R], alçada [NE] | Registro interno do atendimento [R] | Crédito rejeitado: tenta canal alternativo [F]. Informa pagamentos todo dia útil [F] |
| ┄┄ *fronteira organizacional* ┄┄ | ┄┄ | ┄┄ | ┄┄ | ┄┄ | ┄┄ *passagem formal do caso: [NE]* | ┄┄ | ┄┄ |
| **BACKSTAGE: MTE** | Habilita, notifica e emite a parcela em lote [F] | Sem participação documentada | Sem participação documentada | Sem participação documentada | Sem participação documentada na conversa | Sem participação documentada | ⏳ Julga o recurso [F] ⚠ F1; inclui a parcela no próximo lote, se provido [F] ⏳ |
| ═══ **LINHA DE INTERAÇÃO INTERNA** ═══ | ═══ | ═══ | ═══ | ═══ | ═══ | ═══ | ═══ |
| **SUPORTE: dados de vínculo** | **Empregador** (ator externo) informa a dispensa em dois sistemas: *Empregador Web* e *eSocial* [F] ⚠ F2. *CNIS*, gerido pela **Dataprev**, reúne os vínculos [F] ⚠ F2. **Dataprev** cruza as bases para o MTE [F, dados até 2022] | Sem participação documentada | Sem participação documentada | Sem participação documentada | Acesso do atendente a Empregador Web, eSocial ou CNIS [NE] | Sem participação documentada | Dado divergente é corrigido na base antes do recurso [F] |
| **SUPORTE: sistemas da central** | Nenhum | URA [F]; PABX/ACD [R]; fornecedor [NE] | Base consultada pela URA [NE] | PABX/ACD [R] | SISDE e SIISO [R, fonte única]; consulta a dados de MTE e Dataprev [R] ⚠ F17 | CRM ou histórico entre contatos [NE] | Nenhum documentado |
| **SUPORTE: pagamento** | Arquivo semanal MTE → Caixa; contrato MTE-Caixa 07/2026 [F] | Sem participação documentada | Origem do dado falado: lote ou consulta direta [NE] | Sem participação documentada | Sem participação documentada | Sem participação documentada | Lote semanal; movimento diário Caixa → Dataprev [F] |

### 4.1 Leitura das duas decisões

**Decisão 1, após a resposta automática**

| Ramo | O que ocorre | Marca |
|---|---|---|
| Encerra na URA | A pessoa se dá por satisfeita ou desiste. Vai a E8 e depois a E9 | [R]; proporção [NE] |
| **Pede atendente (principal)** | Entra na fila, em E6 | [R]; momento em que a opção aparece [NE] |

**Decisão 2, na conversa com o atendente**

| Causa | O que ocorre | Próximo passo da pessoa | Marca |
|---|---|---|---|
| Na Caixa: crédito rejeitado ou bloqueio preventivo | A Caixa tenta canal alternativo de crédito ou atende o bloqueio | Sacar ou acompanhar com a Caixa; canal para bloqueio não definido no contrato | [F] a regra; [NE] como isso ocorre na ligação |
| **No MTE (principal):** habilitação pendente, indeferimento, dado divergente ou recurso | A Caixa informa o que tiver e remete ao MTE | gov.br ou CTPS Digital | [F] a orientação publicada no FAQ; [I] que o atendente a repita |
| Não identificada | O atendente não localiza a causa | Ligar de novo ou tentar outro canal | [I] |

### 4.2 Base da matriz, por coluna

| Coluna | Fontes principais | Confiança |
|---|---|---|
| Antes | [Res. 957/2022][res957], arts. 8º, 12, 20, 27, 40, 41 e 65; [Contrato 07/2026][contrato], TR 5.3; [Caixa, FAQ][faq]; [Caixa, Telefones][tel]; [gov.br, Solicitar][solicitar] | Alta; o perfil é suposição |
| Ligar | [Caixa, Telefones][tel]; [Trabalho IDP][idp] | Alta no número e horário; baixa no resto |
| Identificar-se e ouvir | [Trabalho IDP][idp], Tab. 2 e 3, pp. 13 e 16; item 2.1.1 | Baixa, fonte única |
| Esperar | [Trabalho IDP][idp], pp. 13 e 17 | Baixa, fonte única |
| Falar com atendente | [Trabalho IDP][idp], Tab. 1, 2 e 5; [Caixa, FAQ][faq] | Baixa, salvo a orientação do FAQ |
| Encerrar | [Trabalho IDP][idp], Tab. 4, p. 19 | Baixa, com lacuna de evidência |
| Depois | [Res. 957/2022][res957], arts. 21 e 27 a 31; [Contrato 07/2026][contrato], TR 5.3.6.5 e 5.3.8; [gov.br, Recurso][recurso] | Alta |

### 4.3 Origem do dado de vínculo: atores e sistemas

A habilitação depende de dados que nascem antes da ligação e fora da Caixa.

| Sistema | O que guarda | Ator que alimenta | Ator responsável pelo sistema | Marca |
|---|---|---|---|---|
| **Empregador Web** | Requerimento do Seguro-Desemprego: datas, salários e outros dados da dispensa | Empregador, com certificado ICP-Brasil | MTE | [F] [Res. 957/2022][res957], art. 40 |
| **eSocial** | Vínculo e salários; o desligamento entra pelo evento S-2299 | Empregador | Governo federal | [F] relatório v3, seção 3 |
| **CNIS** | Vínculos e benefícios | INSS, por meio da Dataprev, que processa eventos do eSocial | Dataprev, gestora da base | [F] [nota do eSocial][esocial], 18/03/2022; [TCU, Ac. 1114/2025][tcu1114], §§40-41 |

O INSS não foi citado na sessão `/grill-me`. Ele entrou aqui depois da rodada 7, ao conferir a nota do eSocial prometida naquela rodada.

**Caminho do dado, do empregador à parcela**

| Passo | Quem age | Passagem | Situação |
|---|---|---|---|
| 1 | Empregador | Informa a dispensa no Empregador Web **e** no eSocial | Documentada. São os mesmos dados, inseridos duas vezes: aqui podem divergir [F] |
| 2 | INSS/Dataprev | eSocial → CNIS | Documentada em nota de 2022 [F]; funcionamento atual não verificado |
| 3 | Dataprev, para o MTE | Bases → triagem do requerimento | Documentada só com dados até 2022 [F]; peso de cada base hoje [NE] |
| 4 | MTE | Triagem → decisão e notificação | Documentada na norma [F] |
| 5 | MTE → Caixa | Parcela habilitada → arquivo semanal | Documentada em contrato [F] |
| 6 | Caixa → atendente | Causa da divergência → explicação na ligação | [NE] |

**O que isso acrescenta à leitura.** O erro pode nascer no passo 1, e a pessoa só o percebe quando a parcela não cai. Quem atende no 0800 está na outra ponta. Se o atendente não vê esses sistemas, isso ajudaria a explicar por que a causa não é informada (F14). [I]

## 5. Fail points

São 15, ordenados pela **força da evidência**. Quase nenhum tem frequência medida, então a ordem não indica gravidade. "Onde nasce" evita atribuir à URA o que vem de outro lugar.

### Grupo A: apoio em documento oficial

| Falha | Onde aparece | Onde nasce | Efeito no cidadão | Tratamento atual | Base |
|---|---|---|---|---|---|
| **F1.** Recurso demorado e imprevisível | Depois | MTE | Espera; provável motivo de ligação [I] | Medida específica para recursos [NE] | [F] [TCU][tcu]; [Ouvidoria MTE][ouv], p. 9 |
| **F2.** Dados de vínculo divergentes | Antes | Duas origens: **(a)** Empregador Web × eSocial, por digitação dupla do empregador [F]; **(b)** vínculo divergente no CNIS [R] | Bloqueio, indeferimento ou recurso | O interessado providencia a correção antes de recorrer. TCU determinou ao MTE integrar o serviço ao eSocial em 180 dias | (a) [F] [TCU][tcu]; (b) [R] [Trabalho IDP][idp], item 2.1.1. Correção: [Res. 957/2022][res957], art. 27, §§6º e 7º |
| **F4.** Número e nome do canal inconsistentes | Antes | Páginas de Caixa e MTE | Ligar para o lugar errado [I] | [NE] | [F] os textos: [Telefones][tel], [FAQ][faq], [Cartão do Cidadão][cartao] |
| **F5.** Notificação não vista, com prazo correndo | Antes | Regra do CODEFAT: ciência presumida em 5 dias | Não saber a causa; perder prazo [I] | [NE] | [F] a regra: [Res. 957/2022][res957], art. 27, §4º |

### Grupo B: mais de uma fonte, ou dedução de texto oficial

| Falha | Onde aparece | Onde nasce | Efeito no cidadão | Tratamento atual | Base |
|---|---|---|---|---|---|
| **F7.** Parcela "devolvida" ou liberada e não creditada | Antes | [NE]; regra dos 67 dias ou crédito rejeitado são possíveis [I] | Procura Caixa e 158 | Reemissão em até 2 anos; canal para pedir [NE] | [R] [O Povo][opovo]; [F] a regra: [Res. 957/2022][res957], art. 21 |
| **F8.** Encaminhamento circular Caixa-MTE | Falar e Depois | Divisão entre quem paga e quem decide [I] | Novo contato e troca de canal | Caixa remete à CTPS Digital ou ao gov.br | [R] [Trabalho IDP][idp], Tab. 2; [O Povo][opovo] |
| **F29.** Ligar fora do horário humano ou para o 111 | Antes e Ligar | Horários e nomes diferentes por canal | Nova ligação | [NE] | [I] de [Telefones][tel] |

### Grupo C: fonte única, a testar em campo

Todas aparecem na ligação com a Caixa, segundo o [Trabalho IDP][idp], mas nem todas nascem nela. O relatório não localizou tratamento atual para nenhuma delas. [NE]

| Falha | Onde aparece | Onde nasce | Efeito no cidadão | Base |
|---|---|---|---|---|
| **F11.** Resposta sem causa nem próximo passo | Identificar-se e ouvir | URA | Vai à fila ou religa | [R] Tab. 2, etapa 3 |
| **F12.** Menu linear por teclas, sem triagem | Identificar-se e ouvir | URA | Escolha errada ou mais tempo [I] | [R] Tab. 2, p. 13 |
| **F13.** Espera **sem previsão** | Esperar | Fila da central; causa [NE] | Desistência possível [I] | [R] pp. 13 e 17 |
| **F14.** Bloqueio mal explicado | Falar com atendente | Consultas manuais em sistemas de Caixa, MTE e Dataprev | Encaminhado sem entender a causa | [R] item 2.1.1 |
| **F15.** Repetição de dados e da história | Falar com atendente | Falta de histórico entre contatos | Mais esforço | [R] Tab. 5 |
| **F16.** CPF não localizado | Identificar-se e ouvir | Cadastro; sistema não identificado | Atendimento não avança [I] | [R] item 2.1.1 |
| **F17.** Sistema fora do ar | Falar com atendente | Não especificado | Ligar depois [I] | [R] item 2.1.1 |
| **F18.** Barreira para surdos e baixa escolaridade (**transversal**) | De Ligar a Falar com atendente | Desenho do canal | Exclusão ou dependência de terceiros [I] | [R] item 2.1.2 |

Sobre a F18: a lista da Caixa mostra só vídeo em Libras, que exige internet. Pode haver um número adaptado não listado, então isso não deve ser chamado de descumprimento.

### Indicador de efeito: nova ligação

A F9 do relatório não entra como falha, porque religar é consequência de um problema anterior. O valor declarado é de **12,11%** (81.244 chamadas do mesmo CPF no mesmo dia, de out. a dez./2025) [R]. O painel é interno, não pode ser conferido, e não se sabe se filtra o Seguro-Desemprego.

### O que ficou de fora

- **Sem evidência, viram teste:** F23 (desligar sem protocolo) e F24 (queda da ligação).
- **Outros canais ou origem indefinida:** F3, F10 e F19 (MTE e 158), F20 (pedido digital) e F21 (canal não informado).
- **Outros cenários ou vínculo fraco com este:** F6, F22, F25, F26, F27, F28 e F30.

## 6. Tempos

Estimativas do [Trabalho IDP][idp], Tab. 2, sem método declarado. [R] As somas são deste trabalho. [I]

| Trecho | Faixa |
|---|---|
| Entrar na URA (E3) | 10-15 s |
| CPF e menu (E4 e parte de E5) | 15-25 s |
| Mensagem de situação (parte de E5) | 10-15 s |
| **Caminho automático, soma** | **35-55 s** |
| ⏳ Fila (E6) | 30-180 s |
| ⏳ Conversa e consulta (E7) | 60-180 s |
| **Caminho com atendente, soma** | **125-415 s** |

**Os 49,4 s ficam fora da linha do tempo.** O IDP dá esse valor como duração total da chamada, mas não esclarece se ele inclui espera e atendimento humano. Ele cabe na faixa do caminho automático e não na do atendente. Isso *sugere* que a maioria das chamadas termina sem humano, mas não prova.

**Tempos fora da ligação**

| Trecho | Prazo | Marca |
|---|---|---|
| Do pedido à 1ª parcela | 30 dias pela norma; 31 a 60 no gov.br | [F] |
| Prazo para recorrer | 120 dias da notificação | [F] |
| ⏳ Resposta ao recurso | Cerca de 30 dias anunciados; tempo real [NE] | [F] |
| ⏳ Próximo lote | Semanal | [F] |

A diferença entre 30 e 31 a 60 dias importa neste cenário: a pessoa pode ver atraso onde o gov.br ainda anuncia prazo normal. [I]

## 7. Exceções

| Onde | Exceção | O que se sabe |
|---|---|---|
| Ligar | Fora do horário humano (seg. a sex. 8h-21h; sáb. 10h-16h) | Só a parte eletrônica [I]; feriados [NE] |
| Identificar-se | CPF não localizado | Tratamento [NE] |
| Identificar-se, Falar | Outra pessoa liga pelo beneficiário | Sigilo e procuração específica limitam a resposta [I] |
| Falar, Depois | Bloqueio judicial | A Justiça é uma terceira origem de bloqueio, além de Caixa e MTE [R]. Tratamento na ligação [NE] |
| Depois | Parcela devolvida após 67 dias | Reemissão em até 2 anos [F]; canal para pedir [NE] |
| Depois | Reclamação não resolvida | SAC 0800 726 0101; Ouvidoria Caixa 0800 725 7474; ouvidoria do MTE [F] |

## 8. Notas

- **Emoções.** Ficam fora da matriz. São típicas do mapa de jornada, e todas as do relatório são atribuição do autor do IDP, sem pesquisa com usuários.
- **Códigos B1, B5 e B6.** O IDP os associa a bloqueio da Caixa, judicial e do MTE. [R] O significado não foi confirmado em norma pública.
- **Análise de risco no MTE.** O TCU descreveu, com dados até 2022, um laboratório que bloqueava pagamentos por pontuação. A situação atual não foi confirmada, por isso não está no desenho.
- **Pessoas sem internet.** São cerca de 28 milhões no país ([TIC Domicílios 2025][tic], p. 4). [F] Dos seis canais de consulta listados pela Caixa, só o telefone dispensa conexão. [I]

## 9. Limitações

1. **Fonte única.** O interior da ligação depende do [Trabalho IDP][idp], turma 2026/1, da mesma instituição deste mestrado e apoiado em painel interno que não pode ser conferido.
2. **Épocas diferentes.** Os números da URA são de out. a dez./2025, sob o contrato 11/2021, com efeitos até 05/04/2026. O contrato vigente é de 16/04/2026. Um novo fornecedor de atendimento da Caixa tinha vigência prevista a partir de 20/10/2026 ([Atlas Público][atlas]) [R], e não se sabe se atende esta central. A operação pode ter mudado.
3. **Sem observação direta.** Ninguém ligou, entrevistou ou visitou a central. A ligação de teste vai esclarecer o frontstage, mas não mostra o backstage.
4. **Leitura indireta.** Este blueprint usa o relatório v3 e reabriu só duas fontes: a notícia do TCU e a nota do eSocial. Confira artigo e página antes de citar literalmente.
5. **Origem do dado pode mudar em breve.** O TCU determinou, na sessão de 24/06/2026, que o MTE tome em 180 dias medidas para integrar o serviço ao eSocial ([TCU][tcu]). [F] A notícia não diz de quando o prazo conta. Se for da sessão, termina em 21/12/2026, data deste blueprint. [I] Não foi encontrada confirmação de cumprimento nem ato que dispense o Empregador Web. [NE]

## 10. Roteiro da ligação de teste

Faça duas ligações para o 0800 726 0207: uma em horário humano e outra fora dele. Use só os seus próprios dados e não registre dados de terceiros. Não informe senha. Se não tiver benefício ativo, anote isso, porque a mensagem pode ser diferente.

**Dados da ligação:** data ____ · início ____ · fim ____ · fixo ou celular ____ · horário humano? ____

| Nº | O que observar | Anotação | O que confirma na matriz | Lacuna |
|---|---|---|---|---|
| 1 | Nome do canal e texto da gravação de entrada | | Evidência em Ligar; F4 | L1 |
| 2 | O CPF vem antes, depois ou dentro do menu? | | Se E4 e E5 se separam | L1, L3 |
| 3 | Pede NIS, data de nascimento ou outro dado? | | Ação em Identificar-se | L3 |
| 4 | Aceita voz ou só teclas? | | Robô de voz; F18 | L1 |
| 5 | Opções do menu e número de níveis | | F12 | L1 |
| 6 | A mensagem diz a causa e o próximo passo? | | F11 | L1 |
| 7 | Quando aparece a opção de falar com atendente? | | Decisão 1 | L1 |
| 8 | Oferece agendamento ou indica outro canal? | | Frontstage, tecnologia | L4 |
| 9 | Na fila, há previsão ou posição? Quanto durou? | | F13; tempo de E6 | L5 |
| 10 | Que dados o atendente pediu de novo? | | F15 | L9 |
| 11 | O atendente soube dizer a causa? Para onde orientou? | | Decisão 2; F8, F14 | L9 |
| 12 | Se o caso é do MTE, a Caixa repassa ou é você quem procura? | | Fronteira Caixa-MTE | L9 |
| 13 | Recebeu protocolo, SMS ou pesquisa? | | Evidência em Encerrar; F23 | L11 |
| 14 | A ligação caiu? Em que ponto? | | F24 | - |
| 15 | Fora do horário: o que a URA informa? | | Exceção de horário; F29 | L2 |
| 16 | O atendente citou CNIS, eSocial, Empregador Web ou erro do empregador? | | Suporte, dados de vínculo; F2 | L9 |

**O que a ligação não responde:** sistemas do atendente, nível 2, regra da fila, fornecedor e volumes. Isso depende de entrevista com a Caixa ou de pedido via LAI (L5 a L10 do relatório).

Uma ou duas ligações mostram **o que pode acontecer**, não o que costuma acontecer. Na v2, os resultados devem entrar como observação datada.

## 11. Referências do método

Citadas de memória. **Confira os dados bibliográficos antes de usar.**

- SHOSTACK, G. L. Designing services that deliver. *Harvard Business Review*, 1984.
- KINGMAN-BRUNDAGE, J. The ABC's of service system blueprinting. 1989.
- BITNER, M. J.; OSTROM, A. L.; MORGAN, F. N. Service blueprinting: a practical technique for service innovation. *California Management Review*, 2008.

[res957]: https://www.legisweb.com.br/legislacao/?id=436595
[contrato]: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/072026completo.pdf
[faq]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
[tel]: https://www.caixa.gov.br/atendimento/Paginas/default.aspx
[cartao]: https://www.caixa.gov.br/servicos/cartao-cidadao/Paginas/default.aspx
[solicitar]: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
[recurso]: https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
[idp]: https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf
[tcu]: https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
[ouv]: https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/relatorios/relatorio-semestral_atualizado.pdf
[opovo]: https://mais.opovo.com.br/jornal/economia/2023/05/19/usuarios-reclamam-de-atraso-no-seguro-desemprego.html
[tic]: https://www.cetic.br/media/docs/publicacoes/2/pt-br/20260511173151/tic_domicilios_2025_resumoexecutivo%20pt.pdf
[atlas]: https://atlaspublico.com.br/noticias/caixa-assina-contratos-para-servicos-de-atendimento-e-83212
[tcu1114]: https://portal.tcu.gov.br/data/files/F4/F3/05/69/EB4F6910E5B0C269F18818A8/008.443-2024-6-BD%20-%20Auditoria_abono%20salarial_seguro%20desemprego%20_1_
[esocial]: https://www.gov.br/esocial/pt-br/noticias/parada-temporaria-na-integracao-dos-eventos-esocial-no-cnis
