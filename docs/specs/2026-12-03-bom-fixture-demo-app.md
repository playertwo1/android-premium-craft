# Spec: atualizar o BOM da fixture demo-app

**Repositório:** `playertwo1/android-premium-craft`  
**Prioridade:** P (melhoria)  
**Estado:** READY (só especificação; a implementação fica para outro responsável)  
**Origem:** auditoria do Revisor de PR em 03/12/2026, achado 3 (android-premium-craft, rodízio em `56061b5f`). Aprovado pelo Rafael para abrir PR com spec.  
**Conferido no `main` em `56061b5fa1043b93d42d51e54077bbae4b928105` (`Merge pull request #6 from playertwo1/feat/apple-hig-base`).** O SHA curto `56061b5f` é o mesmo que a auditoria citou; nada andou de linha.  
**Este PR não contém implementação.** Abre apenas este documento para outro responsável executar o trabalho.

## Problema

A fixture `demo-app` se apresenta como um app que compila e roda, com 13 falhas plantadas de UI e acessibilidade. O BOM do Compose nela está em `2024.09.00`, dois anos atrás do estável atual, enquanto o próprio projeto já usa AGP 9.1.1, Kotlin 2.2.10, `compileSdk`/`targetSdk` 36 e Gradle 9.3.1. Essa defasagem **não** está em `PLANTED.md`. Paralelamente, `project_probe.py` só relata o valor do BOM: não avisa quando ele está atrasado.

Evidência no `main` atual (`56061b5f`):

- `skills/android-premium-craft/evals/fixtures/demo-app/app/build.gradle.kts:12` — `implementation(platform("androidx.compose:compose-bom:2024.09.00"))`.
- `skills/android-premium-craft/evals/fixtures/demo-app/build.gradle.kts:2-3` — `com.android.application` na versão `9.1.1` e `org.jetbrains.kotlin.plugin.compose` na versão `2.2.10`, ambos com `apply false`.
- `skills/android-premium-craft/evals/fixtures/demo-app/app/build.gradle.kts:7-9` — `compileSdk = 36`, `targetSdk = 36`, `buildFeatures { compose = true }`.
- `skills/android-premium-craft/evals/fixtures/demo-app/gradle/wrapper/gradle-wrapper.properties` — `gradle-9.3.1-bin.zip`.
- `skills/android-premium-craft/evals/fixtures/demo-app/PLANTED.md:1-19` — a tabela vai de F1 a F13 e só lista falhas de craft (tema roxo, contraste, emoji no título, alvo de toque, orientação travada, etc.), descobertas por regras do lint (`D010`, `A001`, `L001`…). Não há linha sobre BOM, AGP, Kotlin ou dependência defasada.
- `skills/android-premium-craft/scripts/project_probe.py:123` — a extração: `bom = re.search(r'compose-bom:([\d.]+(?:-[\w]+)?)', allt)`. O achado da auditoria apontou esta linha.
- `skills/android-premium-craft/scripts/project_probe.py:125-128` — o dicionário `versions` guarda `compose_bom` (ou o valor do catálogo, ou `'unknown'`). Não há campo de status nem aviso.
- `skills/android-premium-craft/scripts/project_probe.py:230` — o relatório Markdown só imprime o valor: `**Compose BOM:** {v['compose_bom']} | **Material 3:** …`. É aqui que o aviso deveria aparecer e não aparece.
- `skills/android-premium-craft/tests/test_tools.py:58-65` — `test_fixture_recon` exerce o probe na fixture **sloppy-app** (BOM `2026.09.00`) e não cobre a demo-app nem qualquer aviso de BOM defasado.
- `skills/android-premium-craft/evals/fixtures/sloppy-app/app/build.gradle.kts:14` — a outra fixture já está em `compose-bom:2026.09.00`.
- `skills/android-premium-craft/modules/01-discover/project-recon.md:64` — o exemplo do módulo de recon também cita `BOM 2026.09.00`.

O cabeçalho de `project_probe.py` (linhas 1-5) deixa explícito que o script é só regex: não roda Gradle, não resolve plugin e não baixa nada. Qualquer aviso de defasagem tem de usar uma constante versionada no código, não uma consulta ao Maven em tempo de execução.

### Decisão: atualizar o BOM, não plantar a falha

A auditoria pediu para escolher uma de duas saídas: listar o `2024.09.00` em `PLANTED.md` como falha plantada, ou subir o BOM para uma versão estável compatível com esse AGP/Kotlin.

Esta spec escolhe **subir o BOM**. Motivos:

- As falhas F1-F13 são defeitos de UI e acessibilidade que o `ui_audit` e o smoke da demo devem encontrar. Um BOM atrasado é deriva de toolchain, não uma falha plantada da mesma família.
- A demo-app é o app «que compila e roda» (`evals/README.md:3`, `CHANGELOG.md` na entrada da fixture). Deixar um BOM de setembro de 2024 no mesmo arquivo que AGP 9.1.1 e Kotlin 2.2.10 ensina o contrário do que o recon pede (`SKILL.md:24`: nunca assumir API que a versão do projeto não tem — e a fixture deveria parecer um projeto atual).
- O Revisor, nos próximos passos da auditoria de 03/12, recomendou «atualizar o BOM da fixture demo-app».

`PLANTED.md` **não** ganha uma linha F14 para o BOM.

## Versão alvo do BOM

Conferido em 03/12/2026:

- O metadado oficial do Google Maven, `https://dl.google.com/dl/android/maven2/androidx/compose/compose-bom/maven-metadata.xml`, tem `<latest>2026.12.00</latest>` e `<release>2026.12.00</release>` (`lastUpdated` `20261202170754`, ou seja 02/12/2026 17:07:54 UTC).
- A tabela oficial [BOM to library version mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping) (atualizada em 02/12/2026) lista `2026.12.00` no topo do seletor. Essa versão mapeia Compose UI/Foundation/Runtime/Animation `1.13.1` e Material 3 `1.5.0`.

A página de setup do Compose ([Set up Compose dependencies](https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler), atualizada em 01/12/2026) ainda cita `2026.11.01` no texto. O mapeamento e o Maven já passaram dessa versão no dia seguinte. A implementação deve usar **`2026.12.00`**, ou a `release` estável mais nova do mesmo `maven-metadata.xml` se ela tiver avançado no momento da implementação. Não usar artefato `-alpha` nem `-beta`.

Compatibilidade com a toolchain da fixture: o compilador do Compose nesta demo já é o plugin Gradle `org.jetbrains.kotlin.plugin.compose` na versão `2.2.10` (`build.gradle.kts` da raiz). Esse plugin acompanha o Kotlin, não o BOM. O BOM só alinha as bibliotecas `androidx.compose.*`. Não há, nesta fixture, um compilador Compose antigo amarrado ao `2024.09.00`. Portanto `2026.12.00` é a versão estável compatível a usar com AGP 9.1.1 e Kotlin 2.2.10. A dependência `androidx.activity:activity-compose:1.10.1` (linha 13 do `app/build.gradle.kts`) fica como está: ela não entra no BOM e não faz parte deste achado.

A constante de «BOM conhecido como atual» no `project_probe.py` deve nascer no mesmo valor (ou no estável mais novo, se o Maven tiver andado). Assim a demo-app atualizada não dispara o aviso, e um `2024.09.00` dispara.

## Desenho proposto

### 1. Atualizar a fixture demo-app

Em `skills/android-premium-craft/evals/fixtures/demo-app/app/build.gradle.kts:12`, trocar

```kotlin
implementation(platform("androidx.compose:compose-bom:2024.09.00"))
```

por

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.12.00"))
```

(ou o estável mais novo, conforme a regra acima). Não alterar AGP, Kotlin, SDKs, `activity-compose` nem o código da `MainActivity`. Não editar `PLANTED.md`.

A fixture `sloppy-app` permanece em `2026.09.00`. `test_fixture_recon` (`test_tools.py:61`) continua afirmando esse valor. Se a constante do probe for `2026.12.00`, o relatório da sloppy-app passará a trazer o aviso de BOM defasado — isso é aceitável e até útil, porque o probe é um relatório, não um gate. Não é necessário (nem pedido) alinhar a sloppy-app neste trabalho.

### 2. Aviso de BOM defasado no `project_probe.py`

O script continua sem rede e sem Gradle. Incluir uma constante no módulo, por exemplo `COMPOSE_BOM_KNOWN_STABLE = "2026.12.00"`, com um comentário de que o valor é o estável conhecido na última atualização da skill e deve ser revisto quando o BOM oficial avançar.

Comparar o `compose_bom` já extraído (regex da linha 123 ou valor do catálogo nas chaves já usadas: `composeBom`, `compose-bom`, `androidx-compose-bom`) com essa constante. Reaproveitar `parse_version` (linhas 75-81) se a forma `YYYY.MM.PP` couber no regex atual (`^(\d+)\.(\d+)\.(\d+)(?:-(alpha|beta|rc)(\d+))?`); `2024.09.00` e `2026.12.00` cabem. Se não couber algum formato real visto nas fixtures, estender o parser só o suficiente, com teste.

Regras:

- Se a versão parseada for **estritamente menor** que a constante, o BOM está defasado. Preencher um campo no relatório JSON (por exemplo `compose_bom_status: "outdated"` e uma string de aviso) e, no Markdown, uma linha explícita junto da linha do BOM (hoje a linha 230), em inglês, no mesmo tom do restante do relatório. A linha deve citar a versão encontrada e a constante usada como referência.
- Se a versão for igual ou maior que a constante, não avisar (`current` ou equivalente).
- Se o BOM for `'unknown'` ou não parseável, não avisar. O probe já trata `unknown` como resposta válida.
- Artefatos `-alpha` / `-beta` não são o estável de referência. Se aparecerem, podem ser relatados à parte (por exemplo `prerelease`); não contar como «em dia» só porque o número YYYY.MM.PP é alto. Não é necessário recusar o probe.
- O aviso **não** altera `screenshot_advice`, não muda o código de saída do CLI e não transforma o probe num gate de release.

Não consultar Maven, não gravar data de «hoje» no critério (isso quebraria o teste no futuro) e não exigir que o usuário passe a versão atual por flag.

### 3. Testes

Acrescentar casos em `skills/android-premium-craft/tests/test_tools.py`, na classe `ProbeTests`, com projetos temporários (o arquivo já usa `tempfile.TemporaryDirectory` e `build.gradle.kts` escrito na hora):

- Um módulo com `compose-bom:2024.09.00` produz aviso / `outdated`. Cobre o valor que a demo-app tem hoje.
- Um módulo com `compose-bom:2026.12.00` (ou o valor da constante) **não** produz aviso.
- Ausência de BOM: `compose_bom` continua `'unknown'` e não há aviso.
- BOM declarado só no catálogo (`gradle/libs.versions.toml`, chave já reconhecida pelo probe) também entra na comparação. Se estiver abaixo da constante, avisa.
- Depois da atualização, um `probe` na demo-app (`evals/fixtures/demo-app`) afirma `compose_bom` igual à versão alvo e ausência de aviso.
- `test_fixture_recon` continua passando com `compose_bom == '2026.09.00'` na sloppy-app. Se o aviso passar a aparecer nesse relatório, o teste atual não quebra (ele não afirma a ausência). Não é obrigatório assertar o aviso na sloppy-app; se o implementador quiser um assert extra, que seja em teste novo, não mudando o contrato já existente além do necessário.

`PlantedFaultTests` em `test_ui_audit.py` não deve precisar de ajuste: as falhas F1-F13 não dependem da versão do BOM. Se algum teste de lint da demo-app falhar só por causa da subida do BOM, isso é regressão e precisa ser investigado, não silenciado.

## Arquivos que mudam na implementação

- `skills/android-premium-craft/evals/fixtures/demo-app/app/build.gradle.kts` — só a versão do BOM na linha 12.
- `skills/android-premium-craft/scripts/project_probe.py` — constante, comparação, campo no JSON e linha de aviso no Markdown.
- `skills/android-premium-craft/tests/test_tools.py` — testes novos em `ProbeTests`.

Não mudam: `PLANTED.md`, a sloppy-app, AGP, Kotlin, SDKs, `activity-compose`, `README.md` / `README.pt-BR.md` (são objeto da outra spec, de trocar PNG por SVG).

## Critérios de aceitação

- [ ] AC-01. `demo-app/app/build.gradle.kts` declara `androidx.compose:compose-bom:2026.12.00` (ou o estável mais novo do Maven no momento da implementação). O restante do arquivo permanece igual.
- [ ] AC-02. `PLANTED.md` continua com F1-F13 apenas; o BOM atrasado não é plantado como falha.
- [ ] AC-03. `project_probe.py` avisa quando o BOM parseado é estritamente mais antigo que a constante documentada, tanto no JSON quanto no Markdown, sem fazer rede.
- [ ] AC-04. Não avisa quando o BOM é igual ou mais novo que a constante, nem quando é `'unknown'`.
- [ ] AC-05. Os testes novos de `ProbeTests` descritos acima passam. `test_fixture_recon` continua verde.
- [ ] AC-06. `python3 -m unittest discover -s tests -v` na pasta `skills/android-premium-craft` passa (no `main` atual, a linha de base é 84 testes, 2 pulados em `test_windows_launcher.py` porque o host não é Windows). `python3 scripts/validate_skill.py .` continua `OK`.

## Riscos

- A constante do probe envelhece. Sem um processo de atualizá-la, o aviso deixa de pegar defasagens novas. O comentário no código precisa deixar isso explícito; esta spec não pede job de CI que consulte o Maven.
- Comparar só o artefato `compose-bom:` na forma coordenada e esquecer o catálogo reabriria o buraco para projetos que já usam `libs.versions.toml` (o probe já lê essas chaves para o valor; o aviso tem de usar a mesma origem).
- Subir o BOM pode, em tese, mudar APIs usadas pela `MainActivity` e alterar o que o lint da demo-app vê. O código da fixture é pequeno e as falhas plantadas são de UI; ainda assim a suíte tem de rodar depois da troca.
- Tratar `"unknown"` como defasado geraria ruído em todo projeto cuja versão o regex não alcança, contra o contrato do script.
- Usar a data do relógio ( «mais de N meses atrás de hoje» ) tornaria o teste instável. A comparação é contra a constante, não contra `datetime.now()`.
- Alinhar de passagem a sloppy-app para `2026.12.00` quebraria `test_fixture_recon` e sairia do escopo.

## Fora de escopo

- Implementação neste PR (este arquivo é a entrega).
- Plantar o BOM atrasado em `PLANTED.md`.
- Atualizar o BOM da sloppy-app, o exemplo de `project-recon.md` ou o `activity-compose:1.10.1`.
- Fazer o probe baixar o `maven-metadata.xml` ou recusar o processo com código de saída não zero só por BOM defasado.
- Trocar os PNG do README pelos SVG (spec irmã).
- Atualizar a menção «81 tests» em `README.md:414` (no `main` atual a suíte já tem 84 testes; não faz parte deste achado).
