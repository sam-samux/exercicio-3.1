# Diagrama AS-IS: Atendimento ao Seguro-Desemprego pela URA da Caixa

Jornada do trabalhador formal cuja **primeira parcela não caiu** e que não sabe o motivo. O diagrama resume o [C_blueprint_asis.md](C_blueprint_asis.md), onde estão as fontes e as ressalvas. Versão documental, pendente de validação em campo.

```mermaid
flowchart TB
  subgraph ANTES["Antes da ligação"]
    EMP(["Empregador"]) -->|"informa a dispensa"| EW[("Empregador Web")]
    EMP -->|"informa os mesmos dados"| ES[("eSocial")]
    ES -.->|"alimenta"| CNIS[("CNIS")]
    EW -.-> DTP(["Dataprev cruza as bases"])
    CNIS -.-> DTP
    EW -.- F2[/"⚠ F2: dados de vínculo divergentes"/]
    ES -.- F2
    CNIS -.- F2
    DTP --> MTE["MTE habilita, notifica<br/>e emite o lote"]
    MTE -->|"arquivo semanal"| CXP["Caixa valida e paga"]
  end

  CID(["Cidadão: a parcela não caiu<br/>⚠ F4 F5 F7 F29"])
  MTE -.->|"notificação"| CID
  CXP -.->|"sem crédito"| CID

  subgraph LIGACAO["Ligação para o 0800 726 0207"]
    URA["URA atende<br/>⚠ F18, até o atendente"] ==> CPF["Pede CPF, oferece menu<br/>e informa a situação<br/>⚠ F11 F12 F16"]
    CPF ==> D1{"Decisão 1:<br/>pede atendente?"}
    D1 ==>|"sim"| FILA["Espera na fila<br/>⚠ F13"]
    FILA ==> AT["Atendente confirma dados<br/>e orienta<br/>⚠ F14 F15"]
    AT -.->|"consulta"| SIS[("SISDE e SIISO<br/>⚠ F17")]
    AT -.->|"caso escalado"| N2["Nível 2 da Caixa"]
    AT ==> D2{"Decisão 2:<br/>onde está a causa?"}
  end

  CID ==>|"disca"| URA

  subgraph DEPOIS["Depois da ligação"]
    FIM(["Encerra na URA"])
    CXR["Caixa trata crédito rejeitado<br/>ou bloqueio preventivo"]
    LEVA(["Cidadão leva o caso ao MTE<br/>por gov.br ou CTPS Digital<br/>⚠ F8"])
    REC["MTE julga o recurso<br/>⚠ F1"]
    REL(["Cidadão liga de novo"])
    LEVA ==> REC
    REC -->|"se provido"| LOTE["Próximo lote semanal"]
  end

  D1 -->|"não"| FIM
  D2 -->|"na Caixa"| CXR
  D2 ==>|"no MTE"| LEVA
  D2 -->|"não identificada"| REL

  classDef ator fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef front fill:#dcfce7,stroke:#15803d,color:#111827
  classDef back fill:#e5e7eb,stroke:#4b5563,color:#111827
  classDef sistema fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef falha fill:#fee2e2,stroke:#b91c1c,color:#111827
  class EMP,DTP,CID,FIM,LEVA,REL ator
  class URA,CPF,D1,FILA,AT,D2 front
  class MTE,CXP,N2,CXR,REC,LOTE back
  class EW,ES,CNIS,SIS sistema
  class F2 falha
```

## Como ler

| Elemento | Significado |
|---|---|
| Seta grossa | Caminho principal do blueprint: o mais revelador, não necessariamente o mais frequente |
| Seta fina | Outro passo do fluxo |
| Seta tracejada | Consulta, dado ou aviso |
| Azul, cantos arredondados | Cidadão e atores externos (empregador, Dataprev) |
| Verde | Frontstage: o que o cidadão percebe na ligação |
| Cinza | Backstage: Caixa e MTE |
| Roxo, cilindro | Sistema |
| ⚠ Fn | Fail point |

**As linhas do blueprint no diagrama.** A passagem de azul para verde cruza a linha de interação. De verde para cinza, a de visibilidade. De cinza para roxo, a de interação interna.

## Fail points no diagrama

| Onde | Falha |
|---|---|
| Dados do empregador e CNIS | **F2** dados de vínculo divergentes |
| Cidadão, antes de ligar | **F4** canal com nomes diferentes; **F5** notificação não vista; **F7** parcela devolvida ou não creditada; **F29** número ou horário errado |
| URA | **F11** resposta sem causa; **F12** menu linear; **F16** CPF não localizado; **F18** barreira de acesso, da URA ao atendente |
| Fila | **F13** espera sem previsão |
| Atendente | **F14** bloqueio mal explicado; **F15** repetição de dados; **F17** sistema fora do ar |
| Depois | **F1** recurso demorado; **F8** ida e volta entre Caixa e MTE |

## Cuidados

- **Não há seta do atendente para o MTE.** Nenhuma passagem formal do caso foi encontrada. Que o cidadão o leva por conta própria é inferência.
- **O trecho da ligação depende de fonte única**, o trabalho do IDP. A ordem entre CPF e menu não está confirmada.
- **O cruzamento de bases pela Dataprev** está documentado com dados até 2022.
- **O acesso do atendente** a Empregador Web, eSocial ou CNIS não foi encontrado, por isso não aparece.
