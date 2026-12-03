# Spec: trocar os PNG do README pelos SVG

**Repositório:** `playertwo1/android-premium-craft`  
**Prioridade:** P (cortar)  
**Estado:** READY (só especificação; a implementação fica para outro responsável)  
**Origem:** auditoria do Revisor de PR em 03/12/2026, achado 4 (android-premium-craft, rodízio em `56061b5f`). Aprovado pelo Rafael para abrir PR com spec.  
**Conferido no `main` em `56061b5fa1043b93d42d51e54077bbae4b928105` (`Merge pull request #6 from playertwo1/feat/apple-hig-base`).** O SHA curto `56061b5f` é o mesmo que a auditoria citou; as linhas do README apontadas continuam iguais.  
**Este PR não contém implementação.** Abre apenas este documento para outro responsável executar o trabalho.

## Problema

Em `docs/images/` convivem os mesmos diagramas em PNG e em SVG. Os seis PNG somam 9.806.776 bytes (9,35 MiB; a auditoria arredondou para 9,4 MB). O `README.md` aponta para os PNG em seis figuras; o SVG equivalente já está versionado ao lado, e o próprio README já usa um SVG no scorecard. Manter os PNG só infla o clone.

Evidência no `main` atual (`56061b5f`):

- `docs/images/` contém exatamente seis PNG e sete SVG. Cada PNG tem um SVG com o mesmo radical. Sobra um SVG sem PNG: `critique-scorecard.svg`.
- Tamanhos dos PNG, em bytes: `hero.png` 1.825.314, `device-matrix.png` 1.855.070, `anchors.png` 1.755.387, `before-after.png` 1.632.236, `lint-output.png` 1.406.106, `craft-loop.png` 1.332.663. Soma: 9.806.776.
- Os SVG correspondentes cabem em dezenas de kilobytes (o maior é `before-after.svg`, cerca de 23K).
- `README.md:2` — `<img src="docs/images/hero.png" …>`
- `README.md:63` — `<img src="docs/images/before-after.png" …>`
- `README.md:163` — `<img src="docs/images/craft-loop.png" …>`
- `README.md:176` — já aponta para `docs/images/critique-scorecard.svg`. Este é o precedente que a auditoria citou.
- `README.md:194` — `<img src="docs/images/anchors.png" …>`
- `README.md:204` — `<img src="docs/images/lint-output.png" …>`
- `README.md:282` — `<img src="docs/images/device-matrix.png" …>`
- A auditoria citou só o `README.md`. O `README.pt-BR.md` repete as mesmas seis figuras em PNG: linhas 2 (`hero.png`), 44 (`before-after.png`), 98 (`craft-loop.png`), 104 (`anchors.png`), 112 (`lint-output.png`), 126 (`device-matrix.png`). O scorecard já está em SVG na linha 83.
- Nenhum outro arquivo do repositório (fora esses dois READMEs) referencia `docs/images/*.png`. A menção a `a.png` / `b.png` em `README.md:297` é exemplo de argumento da CLI `compare`, não é asset deste diretório.

Não há PNG órfão: todos os seis têm SVG correspondente. Não é necessário inventar ou exportar arte novo.

## Correspondência PNG → SVG e linhas que mudam

Trocar apenas o `src` de `.png` para `.svg`. Manter `alt`, `width` e o restante da tag.

| PNG | Bytes | SVG correspondente | `README.md` | `README.pt-BR.md` |
|---|---:|---|---|---|
| `docs/images/hero.png` | 1.825.314 | `docs/images/hero.svg` | 2 | 2 |
| `docs/images/before-after.png` | 1.632.236 | `docs/images/before-after.svg` | 63 | 44 |
| `docs/images/craft-loop.png` | 1.332.663 | `docs/images/craft-loop.svg` | 163 | 98 |
| `docs/images/anchors.png` | 1.755.387 | `docs/images/anchors.svg` | 194 | 104 |
| `docs/images/lint-output.png` | 1.406.106 | `docs/images/lint-output.svg` | 204 | 112 |
| `docs/images/device-matrix.png` | 1.855.070 | `docs/images/device-matrix.svg` | 282 | 126 |

`docs/images/critique-scorecard.svg` — sem PNG correspondente; já referenciado em `README.md:176` e `README.pt-BR.md:83`. Não muda.

O `README.pt-BR.md` entra no mesmo trabalho. Se só o README em inglês passar a apontar para os SVG, a tradução fica inconsistente e, se os PNG forem apagados depois, as seis figuras em português quebram.

## Desenho proposto

### 1. Atualizar as tags `<img>`

Nas doze ocorrências da tabela, trocar o sufixo do `src` de `.png` para `.svg`. Não reescrever o `alt`. Não mudar ordem, largura nem o restante do Markdown/HTML.

O padrão a copiar é o que já funciona no GitHub:

```html
<p align="center"><img src="docs/images/critique-scorecard.svg" alt="…" width="100%"></p>
```

### 2. Apagar ou manter os PNG — decisão em aberto

Esta spec **não** apaga os PNG e **não** manda o implementador apagá-los por conta própria. A decisão fica para o implementador e o Rafael no PR de implementação, depois que as tags já apontarem para os SVG e a renderização no GitHub tiver sido conferida.

Duas saídas honestas:

- **Apagar os seis PNG** (`hero`, `before-after`, `craft-loop`, `anchors`, `lint-output`, `device-matrix`). O clone perde 9,35 MiB. É o sentido do achado («cortar»). Só fazer isso quando nenhum arquivo do repositório ainda apontar para eles e as figuras SVG tiverem sido vistas no README renderizado do GitHub (não só no clone local).
- **Manter os PNG** por enquanto, já sem referência. O repositório continua pesado; o ganho fica só na página do README. Se esta for a escolha, registrar no PR de implementação por que os binários ficaram.

Não apagar os SVG. Não apagar `critique-scorecard.svg`. Não commitar PNG novo.

## Critérios de aceitação

- [ ] AC-01. As seis tags do `README.md` (linhas 2, 63, 163, 194, 204, 282 no `main` atual) apontam para o SVG correspondente, com o mesmo `alt` e o mesmo `width`.
- [ ] AC-02. As seis tags equivalentes do `README.pt-BR.md` (linhas 2, 44, 98, 104, 112, 126 no `main` atual) fazem a mesma troca.
- [ ] AC-03. `README.md` e `README.pt-BR.md` continuam apontando para `docs/images/critique-scorecard.svg` como já fazem.
- [ ] AC-04. As figuras renderizam no README do GitHub (preview do PR ou visão do branch). O precedente é o scorecard já em SVG. Se algum SVG específico não renderizar, não «voltar para PNG» no silêncio: registrar o caso no PR e só então decidir exceção com o Rafael.
- [ ] AC-05. Nenhum PNG é apagado neste trabalho sem a decisão explícita da seção 2. Se a decisão for apagar, os seis arquivos saem no mesmo PR de implementação (ou num commit seguinte, ainda com o sim do Rafael), e um `rg 'docs/images/.*\.png'` no repositório não encontra referência residual nos READMEs.
- [ ] AC-06. `python3 -m unittest discover -s tests -v` e `python3 scripts/validate_skill.py .` na pasta `skills/android-premium-craft` continuam passando. Esta mudança não exige teste unitário novo: não há código de produção envolvido. Na linha de base do `main` atual: 84 testes, 2 pulados, `validate_skill` OK.

## Riscos

- Um SVG pode não ser fac-símile visual perfeito do PNG (fonte, recorte, fundo). Por isso o AC-04 pede conferência no GitHub, não só a troca de sufixo.
- O GitHub renderiza SVG referenciado em `<img>` no README (já ocorre com o scorecard). Hospedar o SVG por outro caminho (`blob/`, `raw.githubusercontent.com` sem cuidado com `Content-Type`) pode quebrar a figura; manter o mesmo `src` relativo `docs/images/…svg`.
- Apagar os PNG antes de atualizar o `README.pt-BR.md` quebraria as seis figuras em português.
- Um link externo, issue ou site fora do repo ainda pode apontar para o PNG no `main` atual. Depois de um apagamento, esse URL passa a 404. É um argumento para apagar só com o sim do Rafael, não um motivo para manter os binários para sempre.
- Recriar PNG «para fallback» reintroduz o peso que o achado quer cortar.

## Fora de escopo

- Implementação neste PR (este arquivo é a entrega).
- Apagar os PNG neste PR de spec. A decisão de apagar fica para o PR de implementação, com o Rafael.
- Redesenhar, otimizar ou substituir o conteúdo dos SVG.
- Atualizar o BOM da fixture demo-app (spec irmã).
- Corrigir a menção «81 tests» em `README.md:414`.
