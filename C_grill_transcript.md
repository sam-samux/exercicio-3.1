# Transcript da sessão grill-me: Service Blueprint AS-IS do Seguro-Desemprego pela URA da Caixa

Sessão de 21/12/2026. Mensagens literais, extraídas do registro da sessão, inclusive com a grafia original. Ficaram de fora as chamadas de ferramentas, as instruções internas da skill e os avisos curtos de progresso.

O blueprint foi criado como `C_service_blueprint_as_is_v1.md`, nome que aparece nas mensagens. Na pasta, o arquivo hoje se chama `C_blueprint_asis.md`.


---

# Usuário · Pedido inicial

/grill-me

Quero elaborar conceitualmente um Service Blueprint AS-IS da jornada
"Atendimento ao Seguro-Desemprego pela URA da Caixa". Considere como
contexto o artefato @<B_relatorio_assistente_v3>. Siga a metodologia de Service
Blueprint de Shostack: camadas (Evidências Físicas, Ações do Cidadão,
Frontstage, Backstage, Processos de Suporte), as linhas divisórias
(interação, visibilidade, interação interna) e os fail points.


---

# Claude · Rodada 1: decisões de base (Q1 a Q6)

Li o relatório v3. E1, E2 e E9 têm boa base oficial. **E4 a E8, o interior da ligação, dependem quase só do trabalho do IDP**, e isso pesa em várias decisões abaixo.

## Rodada 1: decisões de base

Responda "sim" para aceitar a recomendação, ou diga o que muda.

❓ **Q1** - **Recorte**: o blueprint cobre a ligação como núcleo (E3 a E8), com E1-E2 e E9 resumidos como "antes" e "depois"? A alternativa é detalhar o ciclo inteiro, do requerimento até o dinheiro cair.

➡️ Sim, ligação como núcleo. O título fala em atendimento pela URA, e o ciclo inteiro viraria um blueprint do benefício. E1 e E9 continuam necessários porque as falhas mais bem comprovadas nascem fora da URA.

---

❓ **Q2** - **Cenário principal**: o caminho desenhado é o do trabalhador formal, dispensado sem justa causa, que liga porque **a parcela esperada não caiu** e ainda não sabe o motivo?
- (a) parcela não paga, causa desconhecida
- (b) benefício bloqueado
- (c) recurso em andamento

➡️ Sim, (a). É a finalidade oficial do canal, e (b) e (c) aparecem como causas descobertas durante a ligação. Começar por (b) ou (c) supõe que o cidadão já tem o diagnóstico que foi buscar.

---

❓ **Q3** - **Evidência fraca**: o que só o IDP sustenta entra no desenho com marca visível de "não confirmado", e o que não foi encontrado aparece como lacuna explícita?

➡️ Sim. Sem esse material, E4 a E8 ficam quase vazias. Sem a marca, hipótese passa por AS-IS confirmado. Eu usaria as classes do relatório: [F], [R], [I] e [NE].

---

❓ **Q4** - **Ligação de teste**: você pode ligar para o 0800 726 0207 antes de fecharmos o desenho, com seus próprios dados, uma vez em horário humano e outra fora dele?

➡️ Sim. É a ação com melhor retorno: pode esclarecer o menu, a ordem entre CPF e menu, o uso de voz, a oferta de atendente e o protocolo. Se não der, seguimos com as marcas da Q3.

---

❓ **Q5** - **Fundamentação metodológica**: podemos declarar o método como "Shostack, com a evolução posterior do blueprint"? O artigo de Shostack (1984) traz a linha de visibilidade, os fail points e os tempos de execução. As cinco camadas e as três linhas que você listou se consolidaram depois, com Kingman-Brundage e com Bitner, Ostrom e Morgan (2008).

➡️ Sim. A estrutura que você pediu não muda, só a atribuição, que uma banca de mestrado pode questionar. Digo isso de memória, então confira as referências antes de citar. De Shostack, eu manteria também os tempos por etapa.

---

❓ **Q6** - **Entrega**: o resultado é um documento Markdown nesta pasta, com a matriz camadas × etapas, as três linhas, a tabela de fail points e as lacunas, sem diagrama visual e sem propostas de melhoria?

➡️ Sim. Você pediu uma elaboração conceitual e AS-IS. O diagrama pode sair depois, a partir da matriz validada.

---

Suas respostas abrem a próxima rodada: ramificações do fluxo, posição da URA e do atendente nas camadas, fronteira Caixa-MTE-Dataprev e quais das 30 falhas entram no desenho.


---

# Usuário · Resposta à rodada 1

Concordo com os encaminhamentos ate aqui


---

# Claude · Rodada 2: estrutura do desenho (Q7 a Q13)

Rodada 1 fechada. A ligação de teste fica combinada, e nenhuma pergunta abaixo depende do resultado dela.

## Rodada 2: estrutura do desenho

❓ **Q7** - **Colunas**: usamos sete colunas, juntando E1+E2 em "Antes" e E4+E5 em "Identificar-se e ouvir a resposta automática", com E3, E6, E7, E8 e E9 separadas?

➡️ Sim. O IDP descreve CPF e menu no mesmo passo e dá um tempo único aos dois (15-25 s). Se a ligação de teste mostrar uma ordem clara, separamos E4 e E5.

---

❓ **Q8** - **Ramificações**: o fluxo tem só dois pontos de decisão?
- **Após a resposta automática:** encerra ou pede atendente.
- **Na conversa com o atendente:** a causa é da Caixa (crédito rejeitado, bloqueio preventivo), é do MTE (indeferimento, dado divergente, recurso) ou não é identificada.

➡️ Sim. O primeiro separa autosserviço de atendimento humano, e o segundo mostra o limite entre pagar e decidir. Fora do horário humano, CPF não localizado e ligação por terceiro ficam em uma tabela de exceções.

---

❓ **Q9** - **URA e atendente no frontstage**: a fala da URA e a do atendente ficam no frontstage, em duas subfaixas (tecnologia e pessoa), e a consulta aos sistemas durante a conversa fica no backstage?

➡️ Sim. Parte da literatura põe o contato telefônico no backstage, porque o cidadão não *vê* o atendente. Num serviço só de voz, a linha de visibilidade funciona melhor como linha de **percepção**: acima dela fica o que o cidadão ouve. Convém declarar essa adaptação no texto.

---

❓ **Q10** - **Caixa, MTE e Dataprev**: o backstage contém só a operação da Caixa (consulta, nível 2, fila, registro), e MTE, Dataprev, sistemas, arquivos de lote e contrato ficam em Processos de Suporte, abaixo da linha de interação interna?

➡️ Sim, com MTE e Dataprev numa subfaixa "externos à Caixa". Assim o blueprint mostra que a resposta que falta ao cidadão costuma estar em outro órgão. O custo é que o MTE, que decide o direito, aparece como "suporte", e uma nota precisa explicar isso.

---

❓ **Q11** - **Fail points**: das 30 falhas, entram as 16 que ocorrem neste cenário ou explicam a ligação?
- **Antes:** F2, F4, F5, F7, F29
- **Durante:** F11 a F18
- **Depois:** F1, F8, F9

➡️ Sim. Saem as falhas do 158 e dos canais do MTE (F3, F10, F19), as de outros cenários e as de vínculo fraco com este. F23 (sem protocolo) e F24 (queda da ligação) não têm evidência e viram lacunas a testar. Cada falha leva a marca de onde **nasce**, para não culpar a URA pelo que vem do MTE.

---

❓ **Q12** - **Tempos**: mostramos as faixas do IDP por etapa como estimativas e tratamos os 49,4 s como número ambíguo, fora da linha do tempo?

➡️ Sim. Somando as faixas, o caminho automático leva 35 a 55 s, e o caminho com atendente, 125 a 415 s. Os 49,4 s só cabem no primeiro. Isso *sugere* que a maioria das chamadas termina sem humano, mas não prova: o relatório não esclarece o que o número inclui.

---

❓ **Q13** - **Fim da jornada**: E9 termina quando o cidadão sabe a causa e o próximo passo, ou religa, sem acompanhar recurso e reemissão até o pagamento?

➡️ Sim. É coerente com a Q1. Recurso, reemissão e próximo lote aparecem só como destinos, com os prazos conhecidos.

---

Se você aceitar tudo, resta uma rodada curta: como incorporar a ligação de teste e a confirmação final do entendimento. Só então escrevo o documento.


---

# Usuário · Resposta à rodada 2

Q10 - o MTE deveria entrar como backstage também.
Demais tem meu aceite


---

# Claude · Rodada 3: fechamento (Q14 a Q16)

Q10 ajustada: o **MTE vai para o backstage**. Faz sentido, porque ele executa trabalho essencial do serviço (habilita, notifica, julga recurso, emite parcela), e não só apoio. Essa mudança abre duas decisões, e resta uma sobre a ligação de teste.

## Rodada 3: fechamento

❓ **Q14** - **Divisão do backstage**: o backstage passa a ter duas subfaixas, **Caixa** (consulta, nível 2, fila, registro) e **MTE** (habilitação, notificação, recurso, emissão), separadas por uma "fronteira organizacional"? Dataprev, sistemas, arquivos de lote e contrato ficam em Processos de Suporte.

➡️ Sim. A fronteira é uma anotação minha, não uma quarta linha do método. Sem ela, o desenho sugeriria que o atendente aciona o MTE como colega de equipe. O relatório não documenta transferência formal entre os dois, e é ali que nasce o encaminhamento circular (F8).

---

❓ **Q15** - **Canais visíveis do MTE**: gov.br, CTPS Digital, 158 e SINE aparecem no frontstage, só em "Antes" e "Depois", marcados como canais do MTE?

➡️ Sim. O cidadão interage diretamente com eles, então não cabem no backstage. Durante a ligação, o frontstage é só da Caixa.

---

❓ **Q16** - **Ligação de teste**: escrevo a v1 agora, com as marcas de não confirmado, e incluo um roteiro de uma página para você anotar a ligação e gerarmos a v2?

➡️ Sim. A v1 não fica parada à espera da ligação, e o roteiro mira nas células que ela pode confirmar: menu, dados pedidos, voz, oferta de atendente, aviso de fila e protocolo.

---

## Entendimento a confirmar

| Tema | Decisão |
|---|---|
| Cenário | Trabalhador formal, sem justa causa; a parcela não caiu e a causa é desconhecida |
| Recorte | A ligação é o núcleo; termina quando a pessoa sabe a causa e o próximo passo, ou religa |
| Colunas | Antes · Ligar · Identificar-se e ouvir · Esperar · Falar com atendente · Encerrar · Depois |
| Camadas | Evidências; Cidadão; Frontstage (tecnologia e pessoa); Backstage (Caixa e MTE); Suporte |
| Linhas | Interação; visibilidade, lida como percepção; interação interna |
| Decisões do fluxo | Encerrar ou pedir atendente; causa da Caixa, do MTE ou não identificada |
| Fail points | 16, com a origem de cada um; F23 e F24 como lacunas |
| Tempos | Faixas do IDP como estimativas; 49,4 s fora da linha do tempo |
| Evidência | Cada célula marcada com [F], [R], [I] ou [NE] |
| Método | Shostack com evolução posterior; referências a conferir por você |
| Entrega | Markdown, só AS-IS, sem diagrama e sem propostas de melhoria |

Você aceita Q14 a Q16 e confirma esse entendimento, para eu escrever o blueprint em `C_service_blueprint_as_is_v1.md`, nesta pasta?


---

# Usuário · Resposta à rodada 3

Vamos continuar com mais rodadas. Quero pelo menos 6 ao total


---

# Claude · Rodada 4: a pessoa e o caminho (Q17 a Q22)

Seguimos, então. **Q14 a Q16 continuam abertas**, e você pode respondê-las junto com esta rodada, cujas perguntas não dependem delas. O plano:

- **Rodada 4 (agora):** a pessoa e o caminho percorrido
- **Rodada 5:** fail points e evidência em profundidade
- **Rodada 6:** teste de resistência, com as objeções que uma banca faria

## Rodada 4: a pessoa e o caminho

❓ **Q17** - **Qual parcela não caiu**: é a **primeira**, com mais de 30 dias desde o pedido?

➡️ Sim. Nesse ponto cabem causas dos dois lados: habilitação pendente ou negada (MTE) e crédito rejeitado (Caixa). Numa parcela posterior, o direito já foi reconhecido e o problema tende a ser de pagamento. Há também uma tensão documentada: a norma fala em 30 dias, e o gov.br estima 31 a 60. A pessoa pode ligar achando que há atraso quando o próprio governo anuncia prazo maior.

---

❓ **Q18** - **Perfil de quem liga**: é alguém que tem celular, consultou um aplicativo, viu uma situação que não entendeu e só então ligou?

➡️ Sim, declarado como **suposição de cenário**, porque o relatório não achou dado público sobre quem usa o 0800. A alternativa forte é a pessoa sem internet: dos seis canais de consulta da Caixa, só o telefone dispensa conexão. Eu a trataria como variação em nota, porque nela a coluna "Antes" ficaria quase vazia.

---

❓ **Q19** - **Caminho principal**: a pessoa liga em horário humano, não se satisfaz com a resposta automática e fala com o atendente?

➡️ Sim, com o aviso de que este é o caminho **mais revelador**, não o mais frequente. Os 49,4 s até sugerem o contrário. Encerrar na URA fica como ramo alternativo.

---

❓ **Q20** - **Desfecho principal**: a causa está no MTE, e o atendente orienta a pessoa a procurar o gov.br ou a CTPS Digital, sem resolver na ligação?

➡️ Sim. É o encaminhamento que o próprio FAQ da Caixa indica para pedido parado há mais de 30 dias, e expõe o limite entre pagar e decidir. O risco é parecer que escolhemos o pior caso, então o ramo em que a Caixa resolve também precisa aparecer.

---

❓ **Q21** - **Emoções**: ficam fora da matriz, citadas só em uma nota?

➡️ Sim. Emoção é típica do mapa de jornada, não uma camada do blueprint. Além disso, todas as do relatório são atribuição do autor do IDP, sem pesquisa com usuários.

---

❓ **Q22** - **Códigos de bloqueio B1, B5 e B6**: ficam fora das células, apenas em nota como relato não confirmado?

➡️ Sim. O significado não foi confirmado em norma pública. Na matriz, basta dizer que o bloqueio pode nascer na Caixa, na Justiça ou no MTE.


---

# Usuário · Resposta à rodada 4

q18 - concordo, mas creio que a coluna antes pode ser tratada juntmente com as demais


---

# Claude · Rodada 5: fail points e evidência (Q23 a Q28)

Entendi assim a Q18: **"Antes" é preenchida com o mesmo nível de detalhe das demais colunas**, em todas as camadas, e a pessoa sem internet entra como variação dentro dela, não em nota à parte. Isso ajusta a Q1, que previa "Antes" resumida. Se não era isso, me corrija.

Como você só comentou a Q18, considero aceitas a Q17 e as Q19 a Q22. **Q14 a Q16 ainda esperam seu "sim"**: backstage dividido em Caixa e MTE, canais do MTE no frontstage, e v1 agora com roteiro da ligação de teste.

## Rodada 5: fail points e evidência

❓ **Q23** - **Ordem dos fail points**: ordenamos pela **força da evidência**, e não por gravidade?

➡️ Sim. Quase nenhuma falha tem frequência medida, então um ranking de gravidade seria opinião com aparência de dado. O efeito sobre o cidadão entra como descrição, sem nota.

---

❓ **Q24** - **F9, nova ligação no mesmo dia**: ela sai da lista de falhas e vira **indicador de efeito**, deixando 15 fail points?

➡️ Sim, e isso revisa minha proposta da Q11. Religar é consequência de uma falha anterior, não um ponto onde o processo quebra. O número (12,11%, 81.244 chamadas) fica em "Depois", com duas ressalvas: vem de painel não verificável e não se sabe se filtra o Seguro-Desemprego.

---

❓ **Q25** - **F18, barreira para surdos e baixa escolaridade**: aparece como falha **transversal**, de "Ligar" até "Falar com atendente", e não presa a uma coluna?

➡️ Sim. Ela decorre do desenho do canal, não de uma etapa. Vai com a ressalva do relatório: a lista da Caixa só mostra vídeo em Libras, mas pode haver um número adaptado não listado.

---

❓ **Q26** - **Pontos de espera**: recebem símbolo próprio, separado dos fail points?

➡️ Sim. Esperar não é falhar. Marcaríamos a fila, a consulta do atendente, o recurso e o próximo lote semanal. A falha F13 é a espera **sem previsão**, não a espera em si.

---

❓ **Q27** - **Tratamento atual**: a tabela de fail points inclui o que existe hoje para corrigir cada falha, mesmo que quase tudo fique "não encontrado"?

➡️ Sim. Prever a recuperação da falha faz parte da lógica do fail point, e continua sendo AS-IS. O vazio também é informativo: o relatório não achou tratamento para nenhuma das falhas do interior da ligação (F11 a F18).

---

❓ **Q28** - **Fatos antigos**: o que o TCU descreveu com dados até 2022, como o laboratório de análise de riscos, fica fora do desenho e entra só em nota datada?

➡️ Sim. Um AS-IS de dezembro de 2026 não deve apresentar como atual algo cuja situação não foi confirmada. A habilitação continua no backstage do MTE, apoiada na Resolução 957.


---

# Usuário · Resposta à rodada 5

Aceito todos os encaminhamentos, vamos para a rodada 6


---

# Claude · Rodada 6: teste de resistência (Q29 a Q34)

Rodada 5 fechada, e com ela as Q14 a Q16. Nesta procurei **contradições entre as decisões já tomadas** e pontos que uma banca atacaria.

## Rodada 6: teste de resistência

❓ **Q29** - **Contradição no final da jornada**: na Q13, a jornada termina quando a pessoa sabe a causa **e** o próximo passo. Na Q20, o atendente só a encaminha ao MTE, e a Caixa informa a causa apenas "se tiver o dado". Mudamos o fim para "a pessoa tem um próximo passo, **com ou sem a causa**, ou religa"?

➡️ Sim. No caminho principal, ela sairia sabendo *onde* procurar, mas talvez não *por que* não recebeu. Isso liga F14 (bloqueio mal explicado) a F8 (encaminhamento circular).

---

❓ **Q30** - **Quem leva o caso ao MTE**: o desenho mostra que nenhuma passagem formal do atendente ao MTE foi encontrada, e que é o cidadão quem leva o caso?

➡️ Sim, com a ausência marcada [NE] e a leitura marcada [I]. Talvez seja o achado conceitual mais forte do blueprint, e por isso mesmo não pode parecer fato. A troca de arquivos entre Caixa e MTE existe, mas trata de pagamentos, não de atendimentos.

---

❓ **Q31** - **Épocas misturadas**: o AS-IS tem data de referência em 21/12/2026, com aviso de que os números da URA são de out. a dez./2025?

➡️ Sim. Eles foram medidos sob o contrato anterior, cujos efeitos foram até 05/04/2026. Além disso, um novo fornecedor de atendimento da Caixa tinha início previsto para 20/10/2026, sem confirmação de que atenda esta central. A operação pode ter mudado desde a medição.

---

❓ **Q32** - **Pode se chamar AS-IS?**: usamos o subtítulo "versão documental, pendente de validação em campo" e declaramos que o interior da ligação depende de um único trabalho acadêmico, do próprio IDP?

➡️ Sim. A dependência de fonte única é a objeção mais provável, e declará-la antes enfraquece a crítica. A v2, com a ligação de teste, reduz o problema, mas não o elimina: uma ou duas ligações não mostram o backstage.

---

❓ **Q33** - **Mensagem central**: o documento afirma que as falhas **mais bem comprovadas** nascem fora da URA e aparecem na ligação, sem dizer que são as mais graves ou frequentes?

➡️ Sim. Há um viés a declarar: TCU e ouvidoria fiscalizaram o MTE, e não encontramos avaliação equivalente da central da Caixa. Falta de prova contra a URA não é prova de que ela funcione bem.

---

❓ **Q34** - **Bloqueio judicial**: ele vai para a tabela de exceções, em vez de virar um quarto ramo da conversa com o atendente?

➡️ Sim. A Q8 previu três ramos (Caixa, MTE, não identificada), e a Q22 trouxe a Justiça como terceira origem de bloqueio. Um ramo a mais complicaria o desenho para um caso sem detalhe documentado na ligação.

---

## O que mudou desde o resumo da rodada 3

| Tema | Decisão atual |
|---|---|
| Cenário | **Primeira** parcela, mais de 30 dias após o pedido; a pessoa já consultou um aplicativo |
| Caminho principal | Atendente em horário humano; pendência no MTE; encaminhamento ao gov.br ou à CTPS Digital |
| Coluna "Antes" | Mesmo detalhe das demais, com a variação sem internet |
| Fail points | **15**, por força da evidência, com origem e tratamento atual; F18 transversal |
| F9 (recontato) | Indicador de efeito, não falha |
| Esperas | Símbolo próprio |
| Fora da matriz | Emoções, códigos B1/B5/B6 e dados do TCU até 2022 |

Com isso, não vejo outra decisão em aberto. Se quiser mais uma rodada, diga qual tema aprofundar.

Você aceita Q29 a Q34 e confirma o entendimento completo, para eu escrever `C_service_blueprint_as_is_v1.md` nesta pasta, com o roteiro da ligação de teste incluído?


---

# Usuário · Resposta à rodada 6

Aceito todos os encaminhamentos, pode escrever o blueprint


---

# Claude · Entrega do blueprint

O blueprint está pronto em `C:\Users\Samux\exercicio-3.1\C_service_blueprint_as_is_v1.md`. Ele traz a matriz de 7 colunas com as três linhas divisórias, os 15 fail points, os tempos, as exceções, as limitações e o roteiro da ligação de teste.

**O que o desenho mostra**
- **As falhas mais bem comprovadas nascem fora da URA:** são a demora dos recursos no MTE e os dados de vínculo divergentes. Isso não significa que sejam as mais graves ou frequentes.
- **O cidadão leva o caso da Caixa ao MTE:** não encontrei passagem formal entre o atendente e o ministério. É o ponto conceitual mais forte, mas está marcado como inferência.
- **A pessoa pode desligar sabendo onde ir, mas sem saber por que não recebeu.**

**Antes de entregar**
1. **Confira as três referências do método** (Shostack, Kingman-Brundage e Bitner et al.). Citei de memória, e o documento avisa isso.
2. **Trate o interior da ligação como hipótese.** Da identificação ao encerramento, quase tudo vem do trabalho do IDP, com dados de out. a dez./2025, anteriores ao contrato atual.
3. **Confira as fontes que for citar literalmente.** Usei o relatório v3 como base e não reabri os originais.

**Escolhas minhas para você revisar**
- Agrupei os fail points em três níveis de evidência: documento oficial, mais de uma fonte ou dedução de texto oficial, e fonte única.
- Deixei a F30 (dois FAQs da Caixa com regras diferentes) fora do desenho, porque ela afeta mais o pedido do benefício do que a parcela que não caiu.

O próximo passo é a ligação de teste, com o roteiro de 15 itens da seção 10. Com as suas anotações, eu preparo a v2. Ela pode confirmar boa parte do que o cidadão ouve, mas os bastidores só se esclarecem com entrevista na Caixa ou pedido via Lei de Acesso à Informação.

---

# Usuário · Pedido da rodada 7

vamos para mais uma rodada do grill me? senti falta dos atores: CNIS, eSocial e Empregador Web,

---

# Claude · Rodada 7: a origem do dado de vínculo (Q35 a Q41)

Vamos. Você tem razão: os três estão espremidos em **uma única célula** do blueprint (Suporte, coluna "Antes"). Ao conferir, achei uma lacuna maior: **o empregador, que alimenta dois deles, não aparece na matriz**.

**O que apurei**
- **Empregador Web:** sistema do MTE. A norma manda o empregador transmitir o requerimento só por ele. Não achei ato oficial que o substitua ou dispense esse envio.
- **eSocial:** recebe o desligamento pelo evento S-2299, o que repete dados do Empregador Web. É a duplicidade apontada pelo TCU.
- **CNIS:** gerido pela Dataprev. Uma [nota do eSocial](https://www.gov.br/esocial/pt-br/noticias/parada-temporaria-na-integracao-dos-eventos-esocial-no-cnis) indica que ele recebe eventos do eSocial. Vi isso só no resumo da busca e vou abrir a página antes de citar.

## Rodada 7: a origem do dado de vínculo

❓ **Q35** - **Ator ou sistema**: os três entram como **sistemas**, cada um com o ator responsável ao lado?

➡️ Sim: Empregador Web (MTE; empregador preenche), eSocial (governo federal; empregador preenche) e CNIS (Dataprev). Sistema não decide nem responde por erro, e tratá-lo como ator esconderia quem inseriu o dado.

---

❓ **Q36** - **Visibilidade na matriz**: dividimos Processos de Suporte em três subfaixas: **dados de vínculo** (os três), **sistemas da central** (URA, PABX/ACD, SISDE, SIISO) e **pagamento** (lotes e contrato)?

➡️ Sim. Os três ganham linha própria sem virar uma camada nova. A matriz passa de 13 para 15 linhas.

---

❓ **Q37** - **Empregador**: ele entra no suporte, na subfaixa de dados de vínculo, como ator externo?

➡️ Sim. Ele fornece um insumo, mas não presta o serviço, ao contrário do MTE, que você pôs no backstage. O formulário que ele entrega ao trabalhador continua em Evidências.

---

❓ **Q38** - **Colunas**: os três aparecem em "Antes" (geram a habilitação) e em "Depois" (correção do dado antes do recurso), com [NE] em "Falar com atendente"?

➡️ Sim. O IDP diz que o atendente consulta dados de MTE e Dataprev, mas não achei prova de que ele veja esses três sistemas. Se não vê, isso ajudaria a explicar por que a causa não é informada. [I]

---

❓ **Q39** - **F2, dados divergentes**: continua uma falha só, com duas origens separadas?
- **Empregador Web × eSocial:** apontada pelo TCU [F]
- **CNIS:** citada só pelo IDP [R]

➡️ Sim. O efeito no cidadão é o mesmo, mas a força da prova não é. Os fail points continuam 15.

---

❓ **Q40** - **Caminho do dado**: incluímos uma tabela curta, do empregador até a parcela, marcando cada passagem como documentada ou não?

➡️ Sim. Caberia mal na matriz, e mostra onde o dado pode divergir antes de a pessoa ligar. A forma como cada base entra na habilitação só está descrita com dados até 2022, e isso iria marcado.

---

❓ **Q41** - **Prazo do TCU**: registramos que os 180 dias para integrar o serviço ao eSocial, contados de 24/06/2026, terminam **hoje, 21/12/2026**, sem afirmar que a integração ocorreu?

➡️ Sim, como alerta nas limitações. O prazo pode correr da notificação, e não da decisão, e não achei confirmação de cumprimento. Se a integração sair, esta parte do AS-IS envelhece primeiro.

---

Você aceita Q35 a Q41, para eu atualizar o `C_blueprint_asis.md` e acrescentar esta rodada ao `C_grill_transcript.md`?

---

# Usuário · Resposta à rodada 7

Agora sim, creio que está mais concreto e fica clara a diferença entre atores e sistemas. 
Atualize os arquivos e siga com o gh
