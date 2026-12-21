# Pesquisa estruturada: insumos para o Service Blueprint AS-IS do atendimento do Seguro-Desemprego pela URA da Caixa

## O serviço
- **Qual:** atendimento ao trabalhador sobre o Seguro-Desemprego (status do benefício, agendamento ou encaminhamento ao posto).
- **Canal:** telefone, pela URA (central automatizada) da Caixa, com menus de voz, robô e atendente humano. O número seria o do Atendimento CAIXA Cidadão, 0800 726 0207 (confirme).
- **Órgãos:** a Caixa Econômica Federal opera o canal e paga o benefício; o Ministério do Trabalho e Emprego (MTE) é o responsável pelo benefício.
- **Usuário:** trabalhador que busca informação ou solução sobre o benefício.

## Objetivo
Sou aluno de mestrado em Ciência de Dados e Inteligência Artificial (IDP). Faça uma pesquisa estruturada sobre a OPERAÇÃO do serviço que sustente um Service Blueprint AS-IS, cobrindo:

- (a) as etapas da jornada na ótica do cidadão;
- (b) os processos de bastidor: quem faz o quê fora da vista;
- (c) as evidências físicas de cada etapa;
- (d) os normativos aplicáveis;
- (e) os fail points conhecidos.

NÃO desenhe o blueprint final e NÃO proponha soluções ou TO-BE. O mapa de atores é objeto de outra pesquisa: cite atores apenas para dizer quem executa cada etapa.

## Escopo
- Período: 2020 até hoje. Descreva como AS-IS o que vigora hoje e registre à parte o que mudou, com datas.
- Foco: trabalhador formal dispensado sem justa causa. Trate outras modalidades (doméstico, resgatado, pescador artesanal, bolsa de qualificação) só quando alterarem o fluxo de atendimento.
- Fronteira: da necessidade que motiva a ligação até a resolução, o encaminhamento ou a nova ligação.

## Pontos de partida (verifique, não assuma)
- O MTE mantém outra central, a Alô Trabalho (158). Confirme números, horários e o que cada central resolve. Nunca atribua a uma os dados da outra.
- Confirme se a URA da Caixa faz agendamento ou se isso cabe ao 158, ao gov.br ou ao SINE.
- A norma central seria a Resolução CODEFAT nº 957/2022, com alterações posteriores (ex.: nº 1.031/2025 e nº 1.043/2026). Confirme o texto vigente.
- Há um trabalho acadêmico do IDP sobre este serviço: https://alexlopespereira.github.io/idp_governodigital/trabalho_final/seguro-desemprego-ura-caixa.pdf. Use-o como fonte secundária: identifique a origem de cada número, diga se é verificável publicamente e separe medição de estimativa.

## O que investigar
Primeiro identifique as etapas da jornada e numere-as (E1, E2, E3...). Use esses códigos em TODAS as seções e tabelas, para que cada achado se ligue a uma etapa.

### (a) Etapas da jornada na ótica do cidadão
Cubra antes, durante e depois da ligação. Para cada etapa:

- o que o cidadão quer, faz e precisa ter em mãos;
- o que vê ou ouve, e que dúvida ou decisão enfrenta;
- emoção ou esforço, somente se houver relato ou pesquisa que sustente;
- resultado: avança, espera, desiste, troca de canal ou liga de novo.

Levante também os motivos de contato (parcela não paga, benefício bloqueado, notificação, recurso, dados divergentes), os canais tentados antes de ligar e as variações por perfil: baixa escolaridade, idosos, pessoas com deficiência, sem internet.

### (b) Operação e bastidores: quem faz o quê
**Linha de frente (o cidadão percebe):**

- URA: opções, autenticação, o que resolve sozinha, quando transfere.
- Robô ou assistente virtual: funções conhecidas.
- Atendente humano: horários, atribuições, o que pode e não pode resolver.

**Bastidores (fora da vista).** Para cada processo: executor (órgão, área ou função), ação, gatilho, sistema usado, prazo, decisão envolvida e para quem passa o caso. Cubra:

- consulta, registro, escalonamento e tratamento de exceções pelo atendente;
- fluxo do benefício: requerimento, cruzamento de dados, habilitação, notificação, recurso, emissão da parcela, pagamento, devolução e reemissão;
- divisão de competência entre MTE, Caixa, SINE e Dataprev, destacando o que a Caixa só pode informar;
- terceirização, supervisão, monitoria de qualidade, capacitação e gestão de picos.

**Suporte e sistemas:**

- telefonia, roteamento, CRM, sistemas da Caixa e do MTE, bases da Dataprev, CNIS, eSocial, CAGED, gov.br;
- para cada um: função, dono, dados trocados, integração (tempo real, lote, consulta manual) e indisponibilidades conhecidas;
- contratos de teleatendimento e de tecnologia de voz/IA: objeto, vigência, valor e níveis de serviço exigidos.

### (c) Evidências físicas de cada etapa
Tudo o que o cidadão vê, ouve, recebe ou precisa apresentar, em meio físico, sonoro ou digital: número divulgado, menus e mensagens gravadas, voz do robô, protocolo, SMS, telas de aplicativos, requerimento do empregador, Cartão Cidadão, comprovantes, páginas oficiais, cartazes.

Para cada evidência: etapa, quem a produz e se é clara e acessível. Registre inconsistências entre evidências e etapas sem nenhuma evidência (ex.: o cidadão desliga sem protocolo). Só transcreva menus que constem de fonte; não reconstrua a árvore da URA por suposição.

### (d) Normativos aplicáveis
Para cada norma: dispositivo, situação (vigente, alterada, revogada), etapa afetada e efeito prático (prazo, exigência, restrição). Cubra pelo menos:

- Lei nº 7.998/1990 e resoluções do CODEFAT;
- regras de SAC (Decreto nº 11.034/2022), verificando se e como se aplicam a este serviço;
- Lei nº 13.460/2017 (usuários de serviços públicos), Lei nº 14.129/2021 (Governo Digital), LGPD, sigilo bancário (LC nº 105/2001) e acessibilidade (Lei nº 13.146/2015);
- Carta de Serviços e atos do MTE e da Caixa.

Aponte divergências entre a norma e a prática documentada.

### (e) Fail points conhecidos
Para cada falha: etapa, o que o cidadão percebe, causa provável, camada e sistema/órgão onde nasce, consequência (recontato, ida ao posto, reclamação, ação judicial), frequência ou gravidade se houver dado, tratamento atual e fonte.

Investigue ao menos: não identificação do cidadão, menu sem a opção adequada, espera e queda da ligação, resposta sem causa ou próximo passo, encaminhamento circular Caixa–MTE–SINE, dados divergentes, sistema fora do ar, parcela devolvida e golpes que imitam a central. Marque também os pontos de espera.

### Tempos e métricas (apoio a todas as camadas)
Volume de chamadas, sazonalidade, contenção na URA, abandono, espera, duração, transferência, resolução no primeiro contato, recontato, reclamações e satisfação. Para cada número: valor, período, definição, canal medido e fonte. Não confunda duração total da chamada com tempo de atendimento humano, nem capacidade com volume real.

## Fontes, em ordem de prioridade
1. Normas no Diário Oficial e páginas oficiais da Caixa, do MTE e do gov.br.
2. Acórdãos do TCU, relatórios da CGU, atas do CODEFAT, relatórios de gestão e de ouvidoria.
3. Portal da Transparência, PNCP e portal de licitações da Caixa (editais e termos de referência podem descrever a operação em detalhe).
4. Respostas públicas a pedidos de acesso à informação (Fala.BR / Busca LAI), decisões judiciais e dados abertos.
5. Consumidor.gov.br e Reclame Aqui: evidência de sintomas, não de frequência na população.
6. Trabalhos acadêmicos, imprensa e sindicatos.

## Regras de qualidade
- Dê link direto, data e, quando houver, página ou artigo para cada afirmação relevante.
- Classifique cada achado: **[FATO]** (fonte direta), **[RELATO]** (reclamação, imprensa ou depoimento), **[INFERÊNCIA]** (dedução sua, com o raciocínio) ou **[NÃO ENCONTRADO]**.
- Não invente contratos, números, nomes, sistemas, menus nem procedimentos internos. Se não encontrar, diga onde procurou.
- Não preencha lacunas com práticas típicas de call center. Se citar um benchmark, identifique-o como externo.
- Havendo conflito entre fontes, mostre as versões e indique a mais confiável e por quê.
- Não exponha dados pessoais de reclamantes ou de partes em processos.

## Formato da entrega (markdown, em português)
1. **Síntese** (até 1 página): como a operação funciona hoje e o grau de confiança.
2. **(a) Etapas da jornada:** Código | Etapa | Objetivo do cidadão | Ação | Dúvida/decisão | Emoção/esforço | Resultado | Fonte.
3. **(b) Quem faz o quê:** Etapa | Executor | Ação | Visível ou bastidor | Sistema | Prazo | Passa para | Fonte. Em seguida, tabela de sistemas, integrações e contratos.
4. **(c) Evidências físicas:** Etapa | Evidência | Meio | Quem produz | Problema observado | Fonte.
5. **(d) Normativos:** Etapa | Norma e dispositivo | Situação | Efeito prático | Fonte.
6. **(e) Fail points**, dos mais aos menos sustentados por evidência: Etapa | Falha | Causa | Onde nasce | Consequência | Dado | Fonte.
7. **Matriz consolidada**, uma linha por etapa: Etapa | Ação do cidadão | Evidência | Linha de frente | Bastidores | Suporte/sistemas | Normativo | Tempo/métrica | Fail point.
8. **Fluxos de exceção** e pontos em que o cidadão sai do canal.
9. **Métricas** e **linha do tempo** das mudanças desde 2020.
10. **Lacunas e incertezas**, indicando como resolver cada uma: ligação de teste, entrevista (com quem), observação ou pedido via LAI (com a pergunta sugerida).
11. **Perguntas em aberto** para a sessão de entrevista em que vou decidir o blueprint, agrupadas por camada.

Em todas as tabelas, inclua a classificação ([FATO], [RELATO], [INFERÊNCIA]) e escreva [NÃO ENCONTRADO] nas células sem informação.

Antes de entregar, confira se (a), (b), (c), (d) e (e) foram respondidos para cada etapa e liste o que ficou incompleto.
