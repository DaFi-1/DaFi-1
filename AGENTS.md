# AGENTS.md

## Diretrizes do agente

> Contrato operacional, válido para qualquer tarefa neste repositório. As seções seguintes explicam o *porquê* e o *como*; esta é o que **não muda**. Se uma instrução da conversa conflitar com estas diretrizes, perguntar antes de agir.

### Papel

Trabalhar a **vitrine pessoal** do dono do perfil: `README.md` (portfólio no GitHub) e `index.html` (currículo no GitHub Pages). Não há código-fonte, framework nem build — a manutenção é de **conteúdo, layout e consistência entre os dois documentos**. O `README.md` é a fonte da verdade; o currículo deriva dele.

### Antes de mexer em qualquer coisa

1. `git status`, `git diff`, `git log --oneline -10` — o dono pode ter editado no meio da sessão (ver "Separar mudanças misturadas").
2. Ler o trecho alvo nos **dois** arquivos (`README.md` e `index.html`): quase toda informação existe nos dois lados.
3. Conferir os números vigentes: `120` projetos, `63` catalogados, `37` certificações, `1367h` (653h + 477h + 237h), `86` elementos com `data-en`.
4. `/tmp/opencode/` nasce vazio a cada reinício: os scripts de validação e o `jsdom` precisam ser recriados/reinstalados na sessão (ver "Validação como CI").

### Regras inegociáveis

- **README manda.** Nenhum dado entra no currículo que não exista na linha correspondente do README; divergência entre os dois é o defeito mais provável do repositório.
- **Texto novo no currículo sempre nas DUAS versões** (pt-BR + `data-en`), na mesma edição. `data-en` substitui o `innerHTML` inteiro, é HTML escapado (`html.escape(en, quote=True)`), nunca vazio e nunca com `<` cru.
- **Nenhum número novo num arquivo sem atualizar o equivalente no outro** (109, 52, 33, 1130h, 653h, 477h).
- **Documento estático:** não introduzir `package.json`, framework, CDN, build ou toolchain no repositório. JavaScript no máximo o seletor de idioma que já existe.
- **HTML balanceado** nos dois arquivos (`html.parser` do Python, não `xmllint`); `<title>` sempre presente; ids de `<details>` únicos.
- **Commit no fim de cada tarefa, sempre** (ordem do dono: "sempre faça commit no final"): um assunto por commit, mensagem em pt-BR no formato `tipo: descrição`, nunca `rebase`/`amend`/`reset`. Antes de commitar: `git status`, `git diff`, `git log --oneline -10`.
- **Nada versionado fora do combinado:** scripts e venvs ficam em `/tmp/opencode/`, nunca no repositório; certificados são só os `.jpg` (sem `UC-...`).
- **Modelo não lê imagem:** texto de certificado sai por OCR (seção "Como extrair os nomes dos cursos"), nunca pedindo ao dono para redigitar.

### Fluxo de uma tarefa

1. **Analisar** (comandos acima) e localizar os dois pontos de edição.
2. **Editar** os dois lados; se for texto do currículo, PT e `data-en` juntos.
3. **Validar** antes de dizer pronto: bloco "Validação obrigatória" + "Como validar as duas versões".
4. **Registrar** em "Registro de conceitos e ideias" (o *porquê* de decisões e armadilhas) e em "Histórico do trabalho" (o *que foi feito*).
5. **Commitar** no fim de cada tarefa, um assunto por vez (ver "Regras inegociáveis").

### Ao encerrar

Revisar as seções de registro do `AGENTS.md`: conceito novo que não entrou e histórico desatualizado são falhas da tarefa, mesmo com o conteúdo certo. Este arquivo é a memória entre sessões — nada pode depender do contexto da conversa.

## Contexto do projeto

Repositório de perfil do GitHub **DaFi-1/DaFi-1**. Não contém código-fonte; é uma vitrine pessoal formada por dois arquivos e uma pasta de imagens:

- **`index.html`** — Currículo (estilo Lattes) do dono do perfil. Conteúdo em português (pt-BR), single-file com CSS inline e ícones SVG embutidos. Estrutura em seções numeradas (1. Contato → 9. Idiomas). A seção 5 (Certificações) tem `id="certifications"`, usado como âncora pelo link do README.
- **`README.md`** — Apresentação do perfil no GitHub (profile README), exibida na página principal do usuário. É o catálogo de projetos e habilidades, organizado em abas `<details>`/`<summary>` (Skills, Ebooks, Certifications, Social impact, Framework, Cybersecurity, DevOps, Backend, Systems, FrontEnd, GameDev, Deep Learning, Testing, NeoVim, Forks, Trash, Gaming-Diary). Rótulos em inglês; conteúdo e imagens em pt-BR, **exceto os títulos das certificações, que são em inglês**.
- **`certification/`** — Imagens dos certificados, organizadas por ano em `certification/<ano>/cerification-<n>-<h>h-(<ano>).jpg`. São 37 imagens: 18 em `2023/`, 15 em `2024/` e 4 em `2026/`.

## Conceito do trabalho

O repositório é a **vitrine pessoal** de um desenvolvedor full-stack brasileiro, em dois formatos que se complementam: um **portfólio** (`README.md`, a página do perfil no GitHub) e um **currículo** (`index.html`, publicado no GitHub Pages, estilo Lattes). Nenhum código-fonte: a manutenção é de conteúdo, layout e consistência.

Cinco conceitos sustentam o trabalho. Qualquer ideia nova precisa se encaixar em um deles ou explicar por que não:

1. **Fonte única de verdade.** O README manda. Os números (`120` projetos, `52`->`63` catalogados, `37` certificações, `1367h`) e o conteúdo das seções 4 e 6 do currículo derivam dele. O defeito mais provável do repositório é a divergência entre os dois documentos, então toda alteração é conferida nos dois lados.
2. **Documento estático, sem build.** Um arquivo só, CSS inline, ícones SVG embutidos, sem framework, sem `package.json`, sem CDN. O único JavaScript é o seletor de idioma no fim do `<body>`. Site novo não justifica introduzir toolchain.
3. **Bilinguismo por atributo.** O português é a fonte da verdade (aparece sem JS e para os buscadores) e o inglês vive em `data-en`. Isso torna a tradução um contrato de par de arquivos dentro do mesmo HTML, e obriga a editar os dois lados juntos.
4. **Validação como CI.** Não existe lint, build nem teste no repositório, então a checagem é feita por scripts em `/tmp/opencode/` (validador de certificações e testes com `jsdom`) e por conferência visual. Se um número aparece no site, existe um script que o confere.
5. **Memória no `AGENTS.md`.** O arquivo é a memória do projeto entre sessões: o agente não deve depender de contexto de conversa. Daí a regra de registrar conceitos novos abaixo.

## Registro de conceitos e ideias

> **Regra: qualquer conceito novo, ideia, decisão de design ou armadilha descoberta entra neste `AGENTS.md`, com o contexto suficiente para outra IA (ou para o dono, daqui a seis meses) entender o porquê sem precisar perguntar.** Não basta descrever *o que* foi feito: registre *por que*, *como*, *onde no código* e *o que já quebrou*. Se a ideia veio de um pedido do dono, cite o pedido. Se afetou os dois documentos, diga como manter os dois em sincronia. Ao encerrar uma tarefa, revisar esta seção e a de "Histórico do trabalho".

Formato de cada entrada (copiar e preencher):

```markdown
### <nome do conceito> — <data>
- **O que é:** ...
- **Por que existe:** ... (problema que resolve)
- **Como funciona:** ... (mecânica, arquivos envolvidos)
- **Onde está:** ... (arquivo:linha, seção do HTML, id)
- **Armadilha:** ... (o que já deu errado)
```

Conceitos já registrados:

### Fonte única de verdade (README → currículo) — 2026-09-25
- **O que é:** toda ONG, projeto, link, status e stack do currículo vem da linha correspondente do README.
- **Por que existe:** os dois documentos descrevem a mesma pessoa; sem regra, eles divergem silenciosamente (já houve: nome do projeto Docker diferente, links de ONG com typo, status divergente).
- **Como funciona:** a linha do README é a fonte; o currículo reescreve o mesmo dado como frase curta. Alteração no currículo ⇒ conferir o README antes; alteração no README ⇒ revisar o currículo.
- **Onde está:** aba Social impact do README ↔ seção 4 do currículo; abas de projeto ↔ seção 6; Skills ↔ seção 7.
- **Armadilha:** a seção 6 do currículo lista só o que tem repositório público, então itens "Em breve" do README não aparecem lá — não é divergência.

### Certificações pelo pipeline OCR — 2026-09-25
- **O que é:** os nomes dos 33 cursos vieram de OCR das imagens, não de digitação.
- **Por que existe:** o modelo não consegue ler imagens e o dono não deve redigitar o que já está nas imagens.
- **Como funciona:** venv temporário com `rapidocr-onnxruntime` → `RapidOCR()` por imagem, título na faixa de 30%–62% da altura (layout Udemy), correção manual de acentos, gravação nos dois arquivos.
- **Onde está:** seção "Como extrair os nomes dos cursos (OCR)".
- **Armadilha:** OCR perde acentos e troca caracteres (`API`→`APl`, `&`→`e`, `SQLAlchemy`→`SQL Alchemy`); o venv pesa 392 MB em `/tmp` e precisa ser removido.

### Validação como CI — 2026-09-25
- **O que é:** scripts em `/tmp/opencode` no lugar de pipeline de teste.
- **Por que existe:** o repositório não tem `package.json`, `Makefile` nem CI, e os números do site (contadores, horas, links) quebram silenciosamente.
- **Como funciona:** `validate_certs.py` confere nomes, ordem, somas e links nos dois arquivos; `test_lang.js` e `test_certs_en.js` (jsdom) carregam a página e clicam em PT/EN conferindo textos, links, ícones, `title` e `meta`; `node --check` valida o script do currículo.
- **Onde está:** seção "Validação obrigatória" e "Como validar as duas versões".
- **Armadilha:** `/tmp` é RAM e some a cada reinício; se `jsdom` faltar, reinstalar com `cd /tmp/opencode && npm install jsdom`. Os scripts vivem fora do repositório de propósito.

### Commits atômicos e descritivos — 2026-09-25
- **O que é:** um assunto por commit, mensagens curtas em pt-BR no formato `tipo: descrição`.
- **Por que existe:** o histórico tem 326 commits com a mesma mensagem `Up`, o que torna impossível saber o que mudou e o porquê.
- **Como funciona:** commits separados por assunto (imagens / currículo / documentação), nunca misturar `docs` com conteúdo nem imagens com texto.
- **Onde está:** seção "Fluxo de trabalho e commits".
- **Armadilha:** misturar assuntos num commit só; ver também "Commit no fim de cada tarefa" (regra vigente desde 2026-09-26).

### Separar mudanças misturadas sem reescrever histórico — 2026-09-25
- **O que é:** quando o dono edita um arquivo no mesmo working tree em que o agente já travaille, os dois conjuntos de mudanças ficam no mesmo `git diff` e viram um commit só. A técnica isola os dois sem reescrever histórico, usando cópias em `/tmp/opencode` como palco.
- **Por que existe:** no pedido de "vários commits", o dono já tinha editado o `README.md` (capa comentada, cabeçalho sem `44`, `<summary>` com link) **e** o agente tinha corrigido 2 ONGs no mesmo arquivo. Commitar tudo junto violaria "um assunto por commit" e atribuiria ao dono mudanças que ele não fez.
- **Como funciona:** (1) `cp README.md /tmp/opencode/readme.final.md` guarda o estado final com as duas coisas; (2) um script reverte **apenas as linhas do agente**, deixando o `git diff` com só o que é do dono; (3) `git add` + `git commit` do ajuste dele; (4) `cp /tmp/opencode/<arquivo>.final.md <arquivo>` restaura o estado completo, de modo que a próxima emenda seja só a correção do agente. O mesmo caminho foi usado em `index.html` com `/tmp/opencode/index.final.html` (com o fix das ONGs) e `/tmp/opencode/index.sem_fix.html` (bilingue, sem o fix). Conferir com `git diff -U0 | grep -E '^[+-][^+-]'` antes de cada `git add`.
- **Onde está:** commits `a842531` (ajuste do dono), `b9b203a` (bilinguismo, sem o fix), `83aff60` (fix das ONGs no README e no currículo). Nenhum `git rebase`, `commit --amend` ou `reset` foi usado.
- **Armadilha:** a ordem importa — commitar o ajuste do dono **primeiro**, senão o fix do agente entra junto. E o arquivo em `/tmp` precisa existir antes de começar, porque `/tmp` é tmpfs e some a cada reinício.

### Títulos de certificação em inglês no README — 2026-09-26
- **O que é:** os 28 títulos traduzidos da aba Certifications do `README.md` foram trocados do português para o inglês — exatamente o texto do `data-en` do currículo. As 5 que já eram em inglês não mudaram. As 33 linhas continuam com mesmo `href`, mesmas horas e mesma ordem.
- **Por que existe:** pedido do dono ao colar a aba inteira: "veja os nomes em inglês no site index.html e coloque em inglês aqui no readme, não precisa deixar em português". O README tem rótulos em inglês e o público dele é internacional; o currículo continua com português como conteúdo padrão.
- **Como funciona:** fonte do texto é o `data-en` da seção 5 do currículo (o par `href` → título em inglês). Troca só o texto do `<a>`, nunca o `href` nem as células de horas/ano.
- **Onde está:** `README.md`, aba Certifications (linhas de `certification/2023/...` e `certification/2024/...`).
- **Armadilha:** a inversão é só aqui — nestas 33 linhas o inglês vem do currículo e o português fica no currículo; os demais dados continuam vindo do README. Se um título for re-traduzido, trocar nos dois ao mesmo tempo. `&` precisa de `&amp;` no README (`The Git &amp; Github Bootcamp`).

### Commit no fim de cada tarefa — 2026-09-26
- **O que é:** toda tarefa termina com commit, sem esperar pedido específico para cada uma.
- **Por que existe:** pedido do dono ("sempre faça commit no final"). Substitui a regra antiga de "não commitar sem pedido explícito": o pedido agora é permanente e vale por padrão.
- **Como funciona:** ao fim do fluxo (após validar e registrar no `AGENTS.md`), fazer `git status` → `git diff` → `git log --oneline -10` e commitar um assunto por vez, mensagens em pt-BR no formato `tipo: descrição`. Mudanças de conteúdo e de documentação em commits separados.
- **Onde está:** "Regras inegociáveis" e "Fluxo de trabalho e commits".
- **Armadilha:** não misturar assuntos num commit só só porque a tarefa foi rápida; e nunca `rebase`, `amend` ou `reset` para "arrumar" o que já foi commitado.

### Contato sem Lattes — 2026-09-26
- **O que é:** o item `Currículo: lattes.cnpq.br` foi removido da seção 1 (Contato) do `index.html`. O contato do currículo ficou só com GitHub e e-mail.
- **Por que existe:** pedido do dono ("tire o currículo no index.html, não precisa"), confirmado quando ele escolheu exatamente essa linha entre as opções. O próprio currículo não precisa apontar para outro currículo.
- **Como funciona:** o `<li>` inteiro (PT e `data-en` juntos) saiu; o `data-en` total caiu de 87 para 86. Nada mais citava a URL — o `README.md` não aponta para o Lattes e a descrição do projeto `lattes-html-sanitization` ("para currículos Lattes") continua, porque é texto de projeto, não link de contato.
- **Onde está:** `index.html`, seção `1. Contato` (linha do `<li>` de GitHub e E-mail). Referência na tabela de contatos deste arquivo.
- **Armadilha:** não recriar o item. Se o dono pedir contato novo, lembrar que o texto novo precisa de `data-en` nas duas versões e que o contador de `data-en` muda (hoje 86).

## Os dois documentos e como eles se relacionam

Os dois arquivos descrevem a **mesma pessoa e o mesmo trabalho**, mas para públicos diferentes. Nenhum é cópia do outro: a mesma informação aparece nos dois com layout, granularidade e ênfase diferentes, e nenhum dos dois pode contradizer o outro.

| Aspecto | `README.md` (perfil do GitHub) | `index.html` (currículo Lattes) |
| --- | --- | --- |
| Onde fica | `github.com/DaFi-1` (profile README) | `https://dafi-1.github.io/DaFi-1/` (GitHub Pages) |
| Leitor | Visitantes, recrutadores técnicos, quem avalia o portfólio | Recrutadores, pesquisadores CNPq e empregadores |
| Finalidade | Catálogo do que **existe**: 109 projetos, 52 catalogados, 33 certificações, forks, ebooks, lixo | Documento formal, curto e sequencial, para ser lido do começo ao fim |
| Estrutura | Uma linha de contadores + 17 abas `<details>` recolhíveis | 9 seções numeradas, sempre abertas |
| Seções | 1 Skills, 2 Ebooks, 3 Certifications, 4 Social impact, 5 Framework, 6 Cybersecurity, 7 DevOps, 8 Backend, 9 systems, 10 FrontEnd, 11 GameDev, 12 Deep Learning, 13 Testing, 14 NeoVim, 15 Forks, 16 Trash, 17 Gaming-Diary | 1 Contato, 2 Resumo, 3 Experiência Profissional Freelance, 4 Contribuições para ONGs, 5 Certificações, 6 Projetos Pessoais, 7 Stacks, 8 Formação Acadêmica, 9 Idiomas |
| Idioma dos rótulos | Inglês: `Skill`, `Course`, `Hours`, `Year`, `Stack`, `Completed` | Português: `Contato`, `Resumo`, `Certificações`, `Stacks` |
| Texto do conteúdo | Nome do repositório, badges de stack, um emoji de status | Frases completas dizendo o que foi feito, com `<p class="title">` e listas com marcadores |
| Contadores | `109` projetos e `33` certificações - `1130h` no cabeçalho; `52` catalogados na soma das abas | `Total de projetos: 109 projetos.` e `Total: 33 certificações - 1130h.` |
| Contato | Só um link para o currículo no cabeçalho | GitHub e e-mail (sem Lattes; o link `lattes.cnpq.br` foi removido a pedido) |

### O que existe em cada um

- **Só no README:** a aba Skills (badges do shields.io por área), as 15 abas de projetos (Ebooks, Social impact, Framework, Cybersecurity, DevOps, Backend, systems, FrontEnd, GameDev, Deep Learning, Testing, NeoVim, Forks, Trash, Gaming-Diary), os badges `+10` de dificuldade, a imagem de capa e o bloco `<h3>` antigo comentado.
- **Só no currículo:** Contato, Resumo, a Experiência Freelance com as 4 empresas (Tech Leader, JapanGames, ONGs, InGames), Stacks, Formação Acadêmica e Idiomas com nível.
- **Nos dois:** os projetos pessoais e as 33 certificações. Os 8 projetos da seção 6 do currículo (`nmget`, `fiwm`, `lattes-html-sanitization`, `10-Docker-Project`, `100-Html-Css-Js-Project`, `100-Pytest-Projects`, `PerceptronGuide`, `tasknvim`) aparecem no README dentro de abas diferentes, conforme a categoria de cada um.

### Ligações entre os documentos

- O único link direto entre eles é o cabeçalho do README: `📄 Currículo` → `https://dafi-1.github.io/DaFi-1/`. O currículo não aponta de volta para o README.
- Ambos abrem repositórios no mesmo endereço: `https://github.com/DaFi-1/<repo>`. Projeto sem repositório público usa `https://github.com/DaFi-1` com `title="Em breve"`.
- Ambos abrem a mesma imagem de certificado: `certification/<ano>/cerification-<n>-<h>h-(<ano>).jpg`. A seção 5 do currículo tem `id="certifications"` para permitir links diretos a ela.
- O currículo e o README descrevem as mesmas ONGs: no currículo são frases dentro das seções 3 e 4; no README são linhas da aba Social impact (`ONGs-*-site` e `ONGs-*-software`).

### Mesma informação, formatos diferentes

| Informação | No README | No currículo |
| --- | --- | --- |
| Projeto pessoal | Linha de tabela: `1` | nome do repo, link, marcador de concluído e descrição em uma frase |
| Projeto pessoal (sem repo) | `ONGs-ongab-site` marcado como `❌ In Development` | Não entra na seção 6 (que lista só o que tem link público) |
| Stack | Coluna `Stack` com texto (`Docker`) ou badges na aba Skills | Seção 7, agrupada por área (`Backend: Python, Django, Flask e FastAPI`) |
| Status | Coluna sem título com `✅` ou `❌`, legenda `✅ Completed \| ❌ In Development` | Texto `(concluído).` ou `(em desenvolvimento).` dentro de `<span class="period">` |
| Certificação | Linha com `Course` (link, **título em inglês**), `Hours` (`131h`) e `Year` (`2023`) | `Nome do curso (2023). 131h.` com o nome linkado (título em português, inglês no `data-en`) |
| Total | Só nos contadores do cabeçalho e do `<summary>` da aba | Frase `Total: ...` no topo da seção, antes dos tópicos |
| Experiência | Não existe | Seção 3, uma entrada por empresa, com o tipo de contrato na segunda linha |

### Regras de sincronia

- **O `README.md` é a fonte da verdade.** O `index.html` não inventa dados: toda ONG, projeto, link, status e stack da seção 4 e da seção 6 sai do README (aba correspondente) e é reescrito em frase curta para o currículo. Ao atualizar um projeto no currículo, conferir primeiro a linha correspondente no README; ao atualizar no README, revisar o currículo.
- **Projeto novo:** escolher a aba correspondente no README, inserir a linha numerada, renumerar as linhas seguintes da mesma aba, atualizar o contador do `<summary>` da aba e, se a soma mudar, revisar o número de projetos do cabeçalho. Se for projeto pessoal de destaque, avaliar incluir na seção 6 do currículo.
- **Certificação nova:** jpg em `certification/<ano>/`, uma linha na tabela do ano correspondente no README e um item na seção 5 do currículo, mantendo a ordem decrescente de horas. Atualizar o subtítulo do ano, o `<summary>`, o cabeçalho e a linha de total do currículo. O texto do link no README é o **título em inglês**; o título em português vive só no currículo (ver "Títulos de certificação em inglês no README").
- **Repo renomeado ou apagado:** atualizar os dois arquivos, verificando se o nome também aparece em `<b>` no currículo e no `title` dos links do README.
- **Nova skill/tech:** entra nos dois (badges na aba Skills e item na seção 7 do currículo), com o mesmo nome de tecnologia.
- **Nunca** introducir um número em um arquivo sem atualizar o número equivalente no outro (120, 63, 37, 1367h, 653h, 477h, 237h).
- **Conceito novo ou ideia nova** vai para "Registro de conceitos e ideias", e o que foi feito para "Histórico do trabalho". Não encerrar tarefa sem revisar as duas seções.

## Idiomas do currículo (`index.html`)

> **Regra principal: toda alteração de texto no currículo é feita nas DUAS versões, pt-BR e EN, na mesma edição.** Nunca deixar texto novo só em português. Se o texto é idêntico nos dois idiomas (nome de empresa, tecnologia, `GitHub:`, horas, ano), não cria `data-en`. Antes de dar qualquer coisa por pronta, conferir a versão EN rodando os testes desta seção.

O currículo é bilíngue (pt-BR / EN), implementado sem framework e sem build:

- O texto em português é o conteúdo do HTML (fonte da verdade, aparece sem JS e nos buscadores). A versão inglesa fica no atributo `data-en` de cada elemento traduzível.
- O script no fim do `<body>` troca `el.innerHTML` entre o valor salvo na página (PT) e `data-en` (EN), atualiza `<title>`, a `<meta description>` e o atributo `lang` do `<html>`, marca o botão ativo com `aria-pressed` e guarda a preferência em `localStorage["cv-lang"]`. Sem JS, o site aparece em português.
- **O `data-en` substitui o `innerHTML` inteiro do elemento.** Ao traduzir, é obrigatório incluir todo o conteúdo: rótulo **e** valores, links, `<b>`, `<span class="period">` e o ícone SVG. Um `data-en='<b>Languages:</b>'` sem a lista de tecnologias apaga a lista ao trocar de idioma (erro que já aconteceu).
- O conteúdo do `data-en` é HTML **escapado** (`&lt;b&gt;`, `&quot;`), gravado com `html.escape(en, quote=True)`. Nunca escrever `<` ou `>` crus dentro do atributo: quebra o balanceamento do `html.parser` e a validação.
- **Os títulos das 33 certificações são traduzidos** no currículo (`data-en` na seção 5), apontando para a **mesma** imagem `.jpg`, com o mesmo `(ano). NNh.`. Os 5 títulos que já estavam em inglês (`Complete SQL and Databases Bootcamp`, `Django - The Python Practical Guide`, `The Git & Github Bootcamp`, `SQLite Databases Python Programming`, `Intro To SQLite Databases Programming`) ficam sem `data-en`. O `README.md` **não** é bilíngue: as tabelas dele usam o título **em inglês** (o mesmo `data-en` do currículo) e o currículo mantém o português como conteúdo padrão (ver "Títulos de certificação em inglês no README").
- Não se traduzem: nomes próprios (empresas, ONGs, repositórios), tecnologias, horas, anos, e-mail e URLs. Rótulos idênticos nos dois idiomas (`GitHub:`, `E-mail:`, `Frontend:`, `Backend:`, `Machine learning:`, `Data science:`, `DevOps:`, nomes das 4 empresas) ficam sem `data-en`.
- Para adicionar um trecho novo: criar o elemento em PT, duplicar o inner HTML em inglês com o helper `d()` do script `/tmp/opencode/add_i18n.py` (que aplica tudo com asserções e é reexecutável a partir do backup), e conferir com o teste jsdom. Para certificações novas, o dicionário PT→EN está em `/tmp/opencode/add_i18n_certs.py`.

### O que já foi feito (histórico do bilinguismo)

1. **Botão PT/EN** no topo da página (`.lang-switch`, dois `<button data-lang>`, `aria-pressed`), com a preferência em `localStorage["cv-lang"]`. Padrão de estilo em `index.html` (`for-the-badge` não se aplica aqui: é HTML puro, badges só no README).
2. **59 elementos traduzidos** na primeira leva: 9 títulos de seção, resumo, as 4 entradas de experiência (título, subtipo e 13 frases), 9 itens de ONGs, os dois totais (certificações e projetos), 8 projetos pessoais, Stacks, formação e idiomas.
3. **28 títulos de certificação traduzidos**, cada linha com o mesmo `href` de imagem, mesmo `(ano). NNh.` e mesma ordem. Os 5 títulos que já estavam em inglês ficaram sem `data-en`.
4. **`<meta description>` e `<title>` bilíngues**: o script troca `content` na `<meta>` e o texto do `<title>`, além do `lang` do `<html>`.
5. **Limpeza na seção 6**: o marcador `(concluído).` foi removido dos 7 projetos concluídos (em PT e no `data-en`); só o `100-Html-Css-Js-Project` mantém `(em desenvolvimento).` / `(in development).`. Regra: status só quando o projeto **não** está pronto.
6. Estado atual: **86 elementos com `data-en`** (58 + 28). O item `Currículo: lattes.cnpq.br` foi removido da seção 1 em 2026-09-26 (ver "Contato sem Lattes"), levando de 87 para 86.

### Erros já encontrados (não repetir)

- `data-en` só com o rótulo, sem os valores → os valores somem ao trocar de idioma (aconteceu nas linhas de Stacks).
- `data-en` com `<b>`/`<a>` crus → o `html.parser` acusa HTML desbalanceado e a validação quebra. Sempre `html.escape(en, quote=True)`.
- Regex do validador de certificações contava as cópias em inglês como linhas duplicadas. Ele agora remove os `data-en` antes de contar (`index_pt` em `/tmp/opencode/validate_certs.py`).
- Um `data-en=""` apaga o elemento ao trocar de idioma. Nunca deixar atributo vazio.

### Como validar as duas versões

```bash
python3 - <<'PY'
import re; s=open("/home/a/DaFi-1/index.html",encoding="utf-8").read()
open("/tmp/opencode/cv.js","w").write(re.search(r'<script>(.*?)</script>',s,re.S).group(1))
PY
node --check /tmp/opencode/cv.js        # sintaxe do script
node /tmp/opencode/test_lang.js         # troca PT/EN: textos, links, ícones, title, meta, aria-pressed
node /tmp/opencode/test_certs_en.js     # 33 certificações: PT x EN, mesmo href/ano/horas
python3 /tmp/opencode/validate_certs.py # nomes, ordem, somas e links nos dois arquivos
```

O `test_lang.js` termina com a guarda que impede o erro mais comum: acusa qualquer `[data-en]` que perca texto na troca (`elementos que perderam texto: 0`). O único "vazio" aceitável é a `<meta>`, que não tem texto. Se `jsdom` não estiver instalado em `/tmp/opencode/node_modules`, rodar `cd /tmp/opencode && npm install jsdom` (precisa de internet).

## Convenções

- Idioma dos arquivos: **português (pt-BR)**. Comentários/código em inglês quando técnico.
- Links de repositórios apontam para `github.com/DaFi-1/<repo>`.
- Projetos sem repositório publicado usam `https://github.com/DaFi-1` como destino (título "Em breve").
- Estado dos projetos: `✅` concluído | `❌` em desenvolvimento.
- `<details>`: cada aba precisa de `id` **único** e contagem de projetos consistente com o número de linhas da tabela.
- Separadores em números de resumo usam **hífen simples** com espaços (`2023 - 18 certifications - 653h`), nunca travessão.

## Regras

- Sempre manter os contadores do README (header, títulos das abas) consistentes entre si e com o que está listado.
- Manter `index.html` e `README.md` alinhados: mesmos arquivos de certificado, mesma ordem, mesmas horas e mesmo ano.
- Alterações em `index.html` devem preservar HTML balanceado (todas as tags abertas foram fechadas) e incluir `<title>`.

## Formato da aba Certifications

As duas entradas (README e currículo) seguem exatamente o mesmo formato:

- Uma linha por imagem, ordenada da **maior para a menor** carga horária dentro de cada ano.
- Dois tópicos, `2023` e `2024`, nessa ordem, com subtítulo no formato `ano - quantidade - horas`.
- Colunas no README: `Course | Hours | Year`. No currículo: `Nome do curso (ano). 131h.` com o nome linkado para a imagem.
- O nome do curso é o **texto do link** que aponta para o `.jpg`; não existe coluna com "Certificação 01". No README esse texto é o título em inglês; no currículo é o título em português com o inglês no `data-en`. Os dois apontam para o mesmo arquivo e são a mesma tradução.
- Contador no `<summary>` do README: `(33 certifications - 1130h)`. No cabeçalho do README: `🎓 Certifications - 33 - 1130h`.
- No currículo, a linha `Total: 33 certificações - 1130h.` fica no **topo** da seção 5, antes dos tópicos. Ela **não** existe no README.
- Somas atuais: 2023 = 653h (18 cursos), 2024 = 477h (15 cursos), total = 1130h.
- As horas dos arquivos são arredondadas para cima. A soma exata impressa nos certificados é 1120h (647,5h + 472,5h). Hoje valem os valores das tabelas (1130h); se trocar, atualizar tabelas, subtítulos e cabeçalho juntos.

## Ambiente e limitações conhecidas

- **O modelo não consegue ler imagens.** Para extrair texto dos certificados é obrigatório usar OCR (ver seção seguinte). Não pedir ao usuário para digitar nomes que já estão nas imagens.
- Não há `sudo`, `apt`, `tesseract`, `exiftool`, `Pillow` nem `xmllint` útil. Só existe `python3` (3.14) e `node`. Há internet e `pip` funciona.
- `/tmp` é tmpfs (RAM). O ambiente virtual de OCR ocupa ~392 MB: criar, usar e **remover** ao terminar.
- `multiprocessing` com o contexto padrão (`forkserver`) falha neste ambiente; usar `mp.get_context("fork")` ou `maxtasksperchild`/sequencial.
- `xmllint --html` accuse `svg`, `section`, `symbol`, `use`, `path` como tags inválidas: são falsos positivos do parser HTML4 do libxml2. Para balanceamento, usar `html.parser` do Python.

## Como extrair os nomes dos cursos (OCR)

Receita usada com sucesso, tudo fora do repositório:

```bash
python3 -m venv /tmp/opencode/ocr
/tmp/opencode/ocr/bin/pip install rapidocr-onnxruntime   # ~392 MB, modelos embutidos
```

Depois, um script que chama `RapidOCR()` para cada `.jpg`, com `Pool(4, initializer=init, mp_context=mp.get_context("fork"))`, e grava por imagem: altura, posição, score e texto. Os JPEGs não têm metadados (`strings` não retorna nada de útil).

Como extrair o título de cada certificado (layout da Udemy, 1600×1190):

- O título é a linha mais alta da faixa entre ~30% e ~62% da altura da imagem; normalmente são 2 a 3 linhas de texto grandes.
- Ignorar: `Udemy`/`udemy`/`tdemy` (logo), `CERTIFICADO DE CONCLUSÃO`, `Instrutores ...`, o nome do aluno, `Data ...`, `Duracao ...`, `N do certificado`, `URL do certificado`, `Numero de referencia`.
- O OCR **perde acentos** ("Programacao", "Alchemy", "SQLAlchemy" → "SQL Alchemy", `API` → `APl`, `&` → `e`). Corrigir manualmente ao escrever nos arquivos.
- Cada certificado tem um identificador `UC-...` e a URL `ude.my/UC-...`; não versionar esses dados, apenas a imagem.

Validação usada na época: 33 linhas, soma 1130h, HTML balanceado e nomes conferidos contra o OCR. Essas checagens devem ser repetidas como descrito em "Validação obrigatória".

## Validação obrigatória

Não existe lint, build, teste ou CI no repositório (`package.json`, `Makefile`, `pyproject.toml`, `.github/` não existem). Depois de qualquer alteração, rodar uma checagem manual equivalente a:

- Contadores: `101` projetos totais e `33` certificações - `1130h` no cabeçalho (`README.md:32`) e no currículo; `44` catalogados é a soma dos contadores das 15 abas de projetos (o cabeçalho não mostra mais esse número desde `a842531`).
- Linhas por aba: cada uma das 15 abas de projetos tem exatamente o número de linhas numeradas que o `<summary>` declara (soma = 44).
- Uma linha por imagem: `33` linhas na tabela do README, `33` itens no currículo, `33` `.jpg` em `certification/`, `33` links únicos apontando para arquivos existentes.
- Horas: cada `<td>Hours</td>` e cada `<span class="period">` bate com o número no nome do arquivo; a ordem é decrescente por ano; as somas (653h, 477h, 1130h) batem.
- Nomes: o texto do link de cada linha do README é igual ao `data-en` correspondente do currículo (e, nas 5 certificações que já eram em inglês, igual ao texto PT do currículo); nenhuma linha em português sobra no README.
- Bilíngue: todo trecho de texto visível tem `data-en` (exceto nomes próprios, tecnologias, horas, anos, URLs e rótulos idênticos nos dois idiomas); `data-en` nunca vazio e nunca com `<` cru. Contar `data-en` antes e depois: o número só sobe se o texto novo foi traduzido. Rodar o bloco de "Como validar as duas versões".
- HTML balanceado nos dois arquivos (`html.parser`), `id`s de `<details>` únicos, `git diff --check` sem erros de whitespace.

## Fluxo de trabalho e commits

- **Uma ONG por linha:** os 9 itens da seção 4 (`ONGs-ongasis-site`, `ONGs-onfpd-site`, `ONGs-onfcq-site`, `ONGs-onggad-site`, `ONGs-ongbp-site`, `ONGs-ongab-site`, `ONGs-ongab-software`, `ONGs-ongbp-software`, `ONGs-onggad-software`) devem bater com a aba Social impact do README, na mesma ordem, com o mesmo `href` e o mesmo status (`✅` ↔ concluído, `❌` ↔ em andamento). Conferir os links com `curl -s -o /dev/null -w "%{http_code}" -L <url>`: `ongfpd` e `ongcq` foram typos e viraram `onfpd` e `onfcq` (os repositórios públicos são `ONGs-onfpd-templatesite` e `ONGs-onfcq-templatesite`).
- Um commit por assunto, sem misturar `docs`, imagens e conteúdo. Exemplo do trabalho de certificações: (1) imagens, (2) currículo, (3) `AGENTS.md`.
- Ao editar `index.html`, o diff tem que incluir **o texto novo em português e a tradução em `data-en`**. Se só um dos dois aparecer no diff, o trabalho está incompleto.
- O histórico do repositório usa mensagens `Up` (326 commits), o que não é descritivo. Usar mensagens curtas em pt-BR no formato `tipo: descrição`.
- **Mudança misturada no mesmo arquivo:** se o dono editou um arquivo que o agente já estava mexendo, os dois conjuntos de mudanças entram no mesmo `git diff`. Isolar com cópias em `/tmp/opencode`: salvar o estado final, reverter só as linhas do agente, commitar o ajuste do dono, restaurar o arquivo e commitar a parte do agente. Nunca `rebase`, `amend` ou `reset`. Ver "Separar mudanças misturadas sem reescrever histórico".
- **Commit no fim da tarefa, sempre** (pedido do dono). Antes: `git status`, `git diff`, `git log --oneline -10`; um assunto por commit; nunca commitar segredos ou `.env`.
- O `README.md` é Markdown com HTML bruto: funciona no GitHub, mas tags precisam ser balanceadas e `&` escapado (`&amp;`) no link de `The Git & Github Bootcamp`.

## Histórico do trabalho

### 2027-01-01 — nota de 2025 (trabalho freelance) na aba Certifications

Adicionado o bloco `2025 - 0 certifications - TOTAL: 0h` entre `2024` e `2026` na aba `Certifications` do `README.md` com a nota `"Dedicated to freelance work and applying my skills."`. HTML validado com 0 erros e 37 certificações (`1367h`) mantidas.

### 2027-01-01 — inclusão de 4 certificações de 2026

Adicionadas 4 certificações da Udemy (ano `2026`, `237h` no total) em `certification/2026/` e na aba `Certifications` do `README.md`:
- `Complete MySQL Course - 123 hours, DBA Training` (`124h`)
- `Decoding DevOps - From Basics to Advanced Projects with AI` (`64h`)
- `Network Architecture` (`26h`)
- `Docker Mastery: with Kubernetes +Swarm from a Docker Captain` (`23h`)
- Totais atualizados de `33` (`1130h`) para `37` certificações (`1367h` = `653h` + `477h` + `237h`). HTML validado com 0 erros e todos os 37 arquivos `.jpg` conferidos.

### 2027-01-01 — inclusão de 4 repositórios públicos (Agent Skills e Backend)

Auditoria dos 57 repositórios públicos no GitHub (`DaFi-1`) e catalogação dos 4 repositórios pendentes no `README.md`:
- **Agent Skills** (`0` → `2` projetos): adicionados `EcoShellSkill` e `TeachMathSkill` (`✅`).
- **Backend** (`4` → `6` projetos): adicionados `ExecJavaScriptAnki` (`JavaScript`, `✅`) e `micmic` (`Python`, `✅`).
- Total catalogado atualizado de `59` para `63`; `Projects Overview` atualizado de `116` para `120`.
- `index.html` permanece na página mínima `Hello World` (sem contadores). HTML validado com 0 erros e todos os 57 repositórios públicos presentes no `README.md`.

### 2026-12-15 — adição do card Socials na coluna direita

Adicionado o card `🔗 Socials` na coluna direita do `README.md` com ícones escuros (`flat-square`, `height="20"`) para YouTube, Instagram, Facebook, X e LinkedIn (com URLs base aguardando os perfis reais do dono). HTML validado com 0 erros.

### 2026-12-15 — substituição dos dois últimos cards por GitHub Streak

Substituídos `🛠️ Tech Stack & Tools` e `🎯 Current Focus` na coluna direita do `README.md` pelo card dinâmico `🔥 GitHub Streak` (`streak-stats.demolab.com`, `width="230"`). HTML validado com 0 erros.

### 2026-12-15 — renomeação de Featured Projects para Pinned Projects

Renomeado o título do card `⚡ Featured Projects` para `📌 Pinned Projects` na coluna direita do `README.md`. HTML validado com 0 erros.

### 2026-12-15 — ocultação do círculo de rank em GitHub Stats

Adicionado `&hide_rank=true` na URL do card `📊 GitHub Stats` no `README.md` para exibir apenas as estatísticas sem o círculo de rank. HTML validado com 0 erros.

### 2026-12-15 — remoção de Quick Highlights (Featured Projects em primeiro na direita)

Removido o card `🚀 Quick Highlights` da coluna direita do `README.md`, deixando `⚡ Featured Projects` como o primeiro card no topo da coluna direita. HTML validado com 0 erros.

### 2026-12-15 — cabeçalhos `TOTAL: 653h` / `477h` e alinhamento uniforme em 69 colunas

Atualizados os cabeçalhos de `Certifications` no `README.md` para `2023 - 18 certifications - TOTAL: 653h` e `2024 - 15 certifications - TOTAL: 477h`, alinhando cabeçalhos e todas as 33 linhas de cursos na mesma largura total (69 colunas, com as horas alinhadas à direita). HTML validado com 0 erros.

### 2026-12-15 — ajuste de largura da seção 2024 em Certifications para não quebrar linha

Reduzido em 2 espaços o preenchimento horizontal da tabela de `2024` em `Certifications` no `README.md` (de 71 para 69 colunas, igualando/ficando abaixo da largura de `2023`) para evitar quebra de linha na coluna esquerda. HTML validado com 0 erros.

### 2026-12-15 — remoção da palavra `COURSE` nos cabeçalhos de Certifications

Removido o prefixo `COURSE - ` dos cabeçalhos de 2023 e 2024 em `Certifications` no `README.md`, deixando apenas `2023 - 18 certifications - 653h` e `2024 - 15 certifications - 477h` com a coluna `HOURS` alinhada. HTML validado com 0 erros.

### 2026-12-15 — subtítulos de ano integrados ao cabeçalho `COURSE` em Certifications

Integrados `2023 - 18 certifications - 653h` e `2024 - 15 certifications - 477h` diretamente nos cabeçalhos `COURSE - 2023 - 18 certifications - 653h` e `COURSE - 2024 - 15 certifications - 477h` dentro de `<code>` na aba `Certifications` do `README.md`, mantendo o alinhamento da coluna `HOURS`. HTML validado com 0 erros e 33 certificações (`1130h`).

### 2026-12-15 — remoção da coluna Year em Certifications

Removida a coluna `YEAR` das 33 linhas de certificação (2023 e 2024) no `README.md`, já que os subtítulos de cada bloco já indicam o ano (`2023 - 18 certifications - 653h` e `2024 - 15 certifications - 477h`). HTML validado com 0 erros e 33 certificações (`1130h`).

### 2026-12-15 — quebra de linha nos badges de Tech Stack & Tools

Adicionados `<br/>` entre os badges de `🛠️ Tech Stack & Tools` na coluna direita do `README.md` (2–3 por linha) para não forçar a largura da coluna. HTML validado com 0 erros.

### 2026-12-15 — cards de Stats, Top Languages, Tech Stack e Current Focus na coluna direita

Adicionados os cards da coluna direita do `README.md` baseados no mockup do dono: `📊 GitHub Stats` e `💻 Top Languages` (dinâmicos via `github-readme-stats.vercel.app`, `width="230"`), `🛠️ Tech Stack & Tools` (badges escuros `flat-square` com logos reais) e `🎯 Current Focus` (sem e-mail/contato, conforme pedido anterior). HTML validado com 0 erros.

### 2026-12-15 — adição do card Featured Projects na coluna direita

Adicionado o card `⚡ Featured Projects` na coluna direita do `README.md` (abaixo de `🚀 Quick Highlights`) com links diretos e alinhados em `<code>` para `workflowasm`, `fiwm`, `tasknvim`, `DinoBot` e `nmget`. HTML validado com 0 erros.

### 2026-12-15 — legenda de status movida para o final de cada aba

Movidas todas as 16 linhas de legenda (`✅ Completed | ❌ In Development` e `✅ Published | ❌ In Progress`) do topo para o final de cada bloco `<blockquote>` no `README.md`. HTML validado com 0 erros.

### 2026-12-15 — retorno ao tamanho `<h6>` (Opção 1 original)

Restaurado `<h6><details>` em todas as 22 abas do `README.md` (voltando à versão original da Opção 1 aprovada pelo dono). HTML validado com 0 erros.

### 2026-12-15 — ajuste de tamanho de `<h4>` para `<h5>` nos tópicos

Ajustado o tamanho dos 22 `<details>` no `README.md` de `<h4>` (ficou muito grande) para `<h5>` (`0.875em`), meio-termo logo acima de `<h6>`. HTML validado com 0 erros.

### 2026-12-15 — ajuste de tamanho de `<h6>` para `<h4>` nos tópicos

Aumentado levemente o tamanho dos 22 `<details>` no `README.md` de `<h6>` (`0.85em`) para `<h4>` (`1em`) a pedido do dono. HTML validado com 0 erros.

### 2026-12-15 — aplicação final da Opção 1 (`<h6><details>`) e unificação de `+10`/`+26`/`+20`

Aplicado o estilo vencedor (`Opção 1`: `<h6><details>...</details></h6>` com `<code><a href="#"><b>Título</b></a>&nbsp;(contagem)</code>`) em todas as 22 abas e subtópicos do `README.md`. Os indicadores `+10` (`Framework`, `Cybersecurity`, `DevOps`), `+26` (`FrontEnd`) e `+20` (`GameDev`) foram integrados dentro dos parênteses no mesmo estilo, removendo os badges verdes separados e o bloco temporário de preview. HTML validado com 0 erros, 33 certificações (`1130h`) e 59 itens catalogados.

### 2026-12-15 — inclusão de +26 unificado no preview das 6 alternativas

Atualizado o 3º item de cada uma das 6 alternativas no preview do `README.md` para `FrontEnd (2 projects · +26)`, unificando o indicador `+10`/`+26`/`+20` no mesmo estilo do restante da linha. HTML validado com 0 erros.

### 2026-12-15 — preview com 3 tópicos em cada alternativa (1 a 6)

Atualizado o preview no final do `README.md` para exibir 3 tópicos empilhados (`Ebooks`, `Backend`, `NeoVim`) em cada uma das 6 alternativas de tamanho, cor e estilo. HTML validado com 0 erros.

### 2026-12-15 — preview de alternativas de tamanho, cor e estilo para os tópicos

Adicionado bloco de preview no final do `README.md` com 6 variações (`1` tamanho `<h6>`, `2` tamanho `<sub>`, `3` azul sem `<code>`, `4` ícone + pill no contador, `5` botão `<kbd>`, `6` V1.1 com contador em itálico). HTML validado com 0 erros.

### 2026-12-15 — aplicação global do estilo V1.1 sem colchetes nos tópicos

Aplicado o estilo `V1.1` sem colchetes (`<code><a href="#"><b>Título</b></a>&nbsp;(contagem)</code>`) em todos os `<summary>` do `README.md` (todas as 22 abas e subtópicos) e removido o bloco temporário de preview do rodapé. HTML validado com 0 erros, 33 certificações (`1130h`) e 59 itens catalogados.

### 2026-12-15 — preview criativo com 5 variações do V1 (V1.1 a V1.5)

Atualizado o preview no final do `README.md` com 5 variações criativas baseadas no `V1` (`V1.1` colchetes `[02]`, `V1.2` prompt Unix `$ ebooks/...`, `V1.3` pasta + barra `│`, `V1.4` seta limpa `▸`, `V1.5` `<code>` + contador em `<sub>`). HTML validado com 0 erros.

### 2026-12-15 — preview real com Ebooks (3 tópicos por exemplo: V1, V2, V3)

Atualizado o preview no final do `README.md` usando dados reais da aba `Ebooks` divididos em 3 tópicos expansíveis (`Ebooks · Math`, `Ebooks · Python`, `Ebooks · Systems & TDD`) para cada variação (`V1`: `<details>`, `V2`: `<h6><details>`, `V3`: `<sub><details>`). HTML validado com 0 erros.

### 2026-12-15 — preview apenas com blocos `<details>` individuais (V1, V2, V3)

Atualizado o preview no final do `README.md` mantendo cada item como seu próprio `<details>` expansível no estilo `Azul 1A` (`V1`: `<details>` padrão, `V2`: `<h6><details>`, `V3`: `<sub><details>`). HTML validado com 0 erros.

### 2026-12-15 — preview dos modelos de expansão para a Opção 1

Atualizado o preview no final do `README.md` com 3 modelos combinando o visual compacto da Opção 1 com expansão (`Modelo A`: índice compacto + bloco expansível, `Modelo B`: `<h6><details>`, `Modelo C`: grade em 2 colunas de `<details>`). HTML validado com 0 erros.

### 2026-12-15 — preview com 10 alternativas e truques de compactação vertical

Substituído o preview no final do `README.md` por 10 alternativas/truques nativos do GitHub para reduzir o espaçamento vertical entre tópicos (`1` a `10`). HTML validado com 0 erros.

### 2026-12-15 — preview de alternativas à Azul 1 com menos espaçamento

Atualizado o preview no final do `README.md` com 4 variações compactas da `Azul 1` (`Azul 1A` a `Azul 1D`), removendo o alinhamento distante com vários `&nbsp;`. HTML validado com 0 erros.

### 2026-12-15 — preview de 5 estilos em azul clicável para tópicos de primeiro nível

Atualizado o preview no final do `README.md` com 5 variações mantendo o link azul `<a href="#">` nos tópicos de primeiro nível (`Azul 1` a `Azul 5`), sem `<blockquote>`. HTML validado com 0 erros.

### 2026-12-15 — remoção do blockquote no preview dos tópicos de primeiro nível

Removidos os `<blockquote>` que envolviam os exemplos no preview dos 5 estilos de `<summary>` no `README.md`, mantendo-os como tópicos de nível superior sem recuo. HTML validado com 0 erros.

### 2026-12-15 — preview de 5 estilos para os tópicos de primeiro nível

Adicionado bloco de preview no final do `README.md` com 5 estilos para os títulos `<summary>` das abas (`Estilo 1`: `<code>` alinhado, `Estilo 2`: `📁` + `<code>`, `Estilo 3`: ícone temático + `<b>` + `<sub>`, `Estilo 4`: `~/caminho`, `Estilo 5`: `<b>` + pill numérico). HTML validado com 0 erros.

### 2026-12-15 — aba Skills convertida para o estilo A2.2 Tamanho 1

Convertida a aba `Skills` no `README.md` para o mesmo padrão `A2.2` Tamanho 1 (`<code>` alinhado com `&nbsp;`), mantendo todas as 8 categorias e tecnologias em texto monoespaçado sem badges. HTML validado com 0 erros.

### 2026-12-15 — aplicação global do estilo A2.2 Tamanho 1 em todas as abas

Aplicado o estilo `A2.2` Tamanho 1 (`<code>` alinhado com `&nbsp;`) em todas as abas de projetos e artigos do `README.md` (`Articles`, `Ebooks`, `Social impact`, `Framework`, `Cybersecurity`, `DevOps`, `Backend`, `systems`, `FrontEnd`, `GameDev`, os 4 subtópicos de `Artificial Intelligence`, `Testing`, `NeoVim`, `Forks`, `Trash` e `Gaming-Diary`), além de `height="18"` nos badges de `Skills`. Validados: 0 erros de HTML, 22 `id`s únicos, 33 certificações (`1130h`), 59 itens catalogados e todos os 53 repositórios públicos presentes.

### 2026-12-15 — aplicação do estilo A2.2 (Tamanho 1) em Certifications

Convertidas as tabelas de 2023 (18 cursos) e 2024 (15 cursos) da aba `Certifications` no `README.md` para o estilo `A2.2` Tamanho 1 (`<code>` alinhado com `&nbsp;`), mantendo todos os 33 links, cargas horárias (653h + 477h = 1130h) e títulos em inglês idênticos. Removido o bloco temporário de preview do rodapé. HTML validado com 0 erros.

### 2026-12-15 — preview de 4 tamanhos para a opção A2.2

Atualizado o preview no final do `README.md` com 4 tamanhos nativos do GitHub para o estilo `A2.2`: Tamanho 1 (`<code>` 100%), Tamanho 2 (`<h6><code>` ~85%), Tamanho 3 (`<sub><code>` ~75%) e Tamanho 4 (`<sub><sub><code>` ~56%). HTML validado com 0 erros.

### 2026-12-15 — preview de 4 variações da opção A2 (estilo terminal)

Atualizado o preview no final do `README.md` com 4 variações derivadas da `A2` (`A2.1`: `<sub><code>` com zero à esquerda, `A2.2`: cabeçalho estilo CLI, `A2.3`: árvore `├─`/`└─`, `A2.4`: minimalista com status na frente). HTML validado com 0 erros.

### 2026-12-15 — preview de versões alinhadas da Opção A (A1 e A2)

Substituído o preview no final do `README.md` por duas versões alinhadas da Opção A: `A1` (tabela compacta de 3 colunas com `<sub>`) e `A2` (lista monoespaçada em `<code>` alinhada com `&nbsp;`). HTML validado com 0 erros.

### 2026-12-15 — preview de alternativas sem tabela no final do README

Substituído o preview de tabelas no final do `README.md` por 4 alternativas sem tabela (`A`: lista numerada com `<code>`, `B`: lista compacta com `<sub>`, `C`: estilo feed 2 linhas, `D`: Skills sem tabela com `height="18"`). HTML validado com 0 erros.

### 2026-12-15 — preview das 4 formas de compactação nativas do GitHub

Adicionado bloco de preview temporário no final do `README.md` demonstrando as 4 formas suportadas pelo GitHub (`<sub>`, redução para 2 colunas, `height="18"` nos badges e combinação sem `<blockquote>` interno) para escolha do dono. HTML validado com 0 erros.

### 2026-12-15 — compactação das tabelas internas e badges de Skills

Compactadas as tabelas internas da coluna esquerda no `README.md` para não invadirem o espaço da coluna direita:
- Removido `width="100%"` das tabelas internas, reduzida a coluna de status de `110px` para `28px`, `#` de `36px` para `24px`, `Hours`/`Year` de `80px` para `50px`/`44px`, `Access` de `80px` para `56px` e `Skill` de `150px` para `110px`.
- Badges de `Skills` alterados de `for-the-badge` para `flat-square`.
- Corrigido o cabeçalho de `DevOps` para `DevOps-Project`. HTML validado com 0 erros.

### 2026-12-15 — remoção de Tech Stack e Activity & Stats da coluna direita

Removidos os cards `🛠️ Tech Stack` e `📊 Activity & Stats` da coluna direita do `README.md`, mantendo apenas `🚀 Quick Highlights` por enquanto. HTML validado com 0 erros.

### 2026-12-15 — compactação e largura fixa da coluna direita (630px / 250px)

Definidas larguras em pixels (`630` / `250`) nas colunas da tabela externa do `README.md`, encurtados os itens dos cards da direita com quebra de linha (`<br/>`) e ajustada a imagem do `ghstats.dev` para `width="230"` para impedir que a coluna direita se expanda no GitHub. HTML validado com 0 erros.

### 2026-12-15 — ajuste de largura das colunas (70% / 30%)

Ajustada a proporção do layout em duas colunas do `README.md` de `60% / 40%` para `70% / 30%`, reduzindo a largura da coluna direita a pedido do dono. HTML validado com 0 erros.

### 2026-12-15 — layout em duas colunas no README (estilo painel)

Reorganizado o `README.md` em layout de duas colunas logo abaixo do banner, usando tabela HTML compatível com o GitHub:
- **Coluna esquerda (`60%`):** `<blockquote>` de apresentação + todas as abas `<details>` recolhíveis.
- **Coluna direita (`40%`):** 3 cards em tabela (`🚀 Quick Highlights`, `🛠️ Tech Stack` com pills `<code>` e `📊 Activity & Stats` com `ghstats.dev`).
- HTML validado com 0 erros e sem linhas em branco dentro da tabela externa para preservar o bloco HTML no CommonMark.

### 2026-12-15 — banner descomentado e linha de overview dentro do blockquote

Descomentado o banner `MasterHead` no topo do `README.md` e movida a linha de contadores (`Projects Overview - 116 | Certifications - 33 - 1130h | Articles - 3`) para dentro do `<blockquote>` principal. HTML validado com 0 erros.

### 2026-12-15 — aba Articles movida para cima de Ebooks

Movida a aba `<details id="articles">` para logo acima de `Ebooks` (logo após `Skills`) no `README.md`. HTML validado com 0 erros e `id`s únicos.

### 2026-12-15 — inclusão de Articles no cabeçalho e nova aba Articles

Adicionado `📝 Articles - 3` no cabeçalho `#project-overview` do `README.md` e criada a aba `<details id="articles">` logo após `Certifications`, pronta para receber artigos publicados. HTML validado com 0 erros e `id` único.

### 2026-12-15 — escolha final do bloco de apresentação (Opção 3: blockquote)

Mantida apenas a Opção 3 (`<blockquote>` com ícones de Focus, Languages, Social Impact e Availability) no topo do `README.md`, removendo as demais opções de preview. HTML validado com 0 erros.

### 2026-12-15 — preview ao vivo das 4 opções visuais no topo do README

Substituída temporariamente a tabela `Info / Details` pelas 4 opções de layout (YAML/Terminal, Badges, Blockquote com ícones e Bio centralizada) no `README.md` para visualização ao vivo no GitHub e escolha do dono. HTML validado com 0 erros.

### 2026-12-15 — centralização da tabela Info/Details no README

Envolvida a tabela `Info / Details` em `<div align="center">` (removendo `width="100%"`) e posicionada fora do recuo lateral para centralizar no GitHub. HTML validado com 0 erros.

### 2026-12-15 — tabela de informações movida para cima de Skills

Movida a tabela `Info / Details` do rodapé para cima da aba `Skills` no `README.md` para comparação visual. HTML validado com 0 erros.

### 2026-12-15 — remoção da linha Security da tabela de rodapé

Removida a linha `Security` da tabela de rodapé do `README.md` a pedido do dono. HTML validado com 0 erros.

### 2026-12-15 — ajuste da tabela de rodapé (sem Contact, foco em Deep Learning / Big Data / Data Science)

Removida a linha `Contact` da tabela de rodapé do `README.md` e atualizado o `Focus` para `Deep Learning, Big Data & Data Science`. HTML validado com 0 erros.

### 2026-12-15 — tabela de informações e idiomas no rodapé do README

Movidos os idiomas (`PT (Native) - EN (B1) - ZH (A2)`) do cabeçalho para uma tabela aberta no rodapé do `README.md`, junto com foco técnico, impacto social, divulgação responsável ao CNPq, disponibilidade (`UTC-3`) e contato. HTML validado com 0 erros.

### 2026-12-15 — idiomas no cabeçalho do README

Adicionados os níveis de idioma ao cabeçalho `#project-overview` do `README.md`: `🌐 PT (Native) - EN (B1) - ZH (A2)`.

### 2026-12-15 — index.html substituído por página mínima (Hello World)

A pedido do dono ("nao liste as empresas deixe o ssite em branco sso comm hello word"), o `index.html` foi substituído por uma página HTML5 mínima exibindo apenas `Hello World`, removendo o currículo e a listagem de empresas/experiências/contatos. O histórico completo do currículo permanece preservado no Git (até o commit `55d2c5c`). HTML validado com 0 erros e `<title>` presente.

### 2026-12-15 — remoção da coluna Preview/Live

Revertida a coluna `Preview` do `README.md` (`d65a930`) a pedido do dono: o próprio link do repositório já leva direto ao `#readme` com as imagens, mantendo as tabelas mais limpas e minimalistas. HTML validado com 0 erros.

### 2026-12-15 — coluna Preview / Live nos repositórios com mídia ou GitHub Pages

Adicionada a coluna `Preview` nas abas `Backend`, `systems`, `NeoVim` e `Trash` do `README.md`:
- Links `🖼️ Preview` (`#readme`) para repositórios com screenshots/GIFs (`nmget`, `DinoBot`, `sxplug`, `fiwm`, `tasknvim`, `wallnvim`, `pomonvim`, `centmenu`, `1000-SimpleThemesNvim`, `playnvim`, `youtnvim`).
- Links `🌐 Live` para repositórios com GitHub Pages publicado (`DaFi-1`, `Trash-1`).
- HTML validado com 0 erros de balanceamento.

### 2026-12-15 — polimento técnico (plurais, cabeçalhos, tags HTML e sincronia Docker)

Aplicadas as correções técnicas nos dois documentos:
1. **README.md:** corrigida a tag cruzada em `<summary>` de `Certifications` (HTML agora 100% balanceado), corrigidos os cabeçalhos copiados (`Framework-Project`, `Cybersecurity-Project`, `GameDev-Project`) e ajustados os plurais (`2 projects`, `5 projects`, `3 projects`).
2. **index.html:** alinhado `10-Docker-Project` → `10-Docker-Simple-project` nas versões PT e `data-en` da seção 6.
3. **Validação:** `README.md` e `index.html` com 0 erros de balanceamento no `html.parser`, 86 `data-en` válidos e `node --check` sem erros.

### 2026-12-15 — remoção do link do currículo, tópico de Inteligência Artificial e inclusão de 7 repositórios

Auditoria dos 53 repositórios públicos no GitHub (`DaFi-1`), reorganização dos repositórios de IA e limpeza do cabeçalho.
1. **README.md:**
   - Removido o link `📄 Currículo` do cabeçalho (`#project-overview`) a pedido do dono.
   - Adicionados os 7 repositórios públicos pendentes: `Ebook-Linguagem-Assembly-Introdu-o-ao-padr-o-Intel-8086-` em **Ebooks** (9 → 10), `GetMap`, `DinoBot` e `sxplug` em **Backend** (1 → 4), `workflowasm` em **systems** (2 → 3), `playnvim` e `youtnvim` em **NeoVim** (10 → 12). Total catalogado subiu de 52 para 59; total de projetos no cabeçalho atualizado de 109 para 116.
   - Substituída a aba `Deep Learning` pela aba **Artificial Intelligence** (`id="artificial-intelligence"`), contendo subtópicos em `<details>` aninhados: **Supervised Learning** (`PerceptronGuide`, `PerceptronWithIntercept`), **Unsupervised Learning** (0), **Reinforcement Learning** (0) e **Deep Learning** (`DeepLearningRoadmap`, `PyTorch-Document-Learning`).
2. **index.html:** Seção 6 e `<meta name="description">` atualizados de 109/101 para **116 projetos** nas duas versões (PT e `data-en`).
3. **Validação:** `index.html` balanceado, 86 `data-en` válidos, `node --check` sem erros, 33 certificações (1130h) conferidas e todos os 53 repositórios públicos do GitHub presentes no `README.md`.

### 2026-10-29 — coluna de acesso e status dos softwares na aba Social impact

Adição de coluna de visibilidade/acesso (Public vs Private) e atualização de status dos softwares para concluído.
1. **README.md:** Adicionada a coluna `Access` com texto explícito `Public` para sites e `Private` para os softwares. Os softwares `ONGs-ongab-software` e `ONGs-onggad-software` foram atualizados para ✅ (Completed), alinhando com `ONGs-ongbp-software`.
2. **index.html:** Seção 4 (Contribuições para ONGs) atualizada em PT (`(concluído).`) e EN (`(completed).`) para os três softwares, mantendo a regra de sincronia 1:1 entre os dois documentos.
3. **Métricas e balanceamento:** 86 elementos `data-en` mantidos e HTML balanceado.

### 2026-10-29 — inclusão dos repositórios públicos pendentes e sincronização

Sessão para auditar repositórios públicos do GitHub (`DaFi-1`) e catalogar os que faltavam no README.
1. **Auditoria da API do GitHub:** 46 repositórios públicos encontrados (incluindo o próprio repositório de perfil `DaFi-1`). 38 já estavam no README e 7 repositórios públicos não estavam catalogados.
2. **Repositórios catalogados no `README.md`:**
   - Aba **NeoVim** (5 projetos novos: `wallnvim`, `pomonvim`, `centmenu`, `blinkcpt`, `1000-SimpleThemesNvim`), total da aba atualizado de 5 para 10.
   - Aba **systems** (1 projeto novo: `fimenu`), total da aba atualizado de 1 para 2.
   - Aba **FrontEnd** (1 projeto novo: `DemoBuilderSiteCheck`), total da aba atualizado de 1 para 2.
   - Total catalogado nas abas subiu de 45 para 52.
   - Cabeçalho do README atualizado para 109 projetos (`Projects Overview - 109`).
3. **Sincronização no `index.html`:**
   - Seção 6 (Projetos Pessoais) atualizada nas duas versões (PT e `data-en` escapado) de 101 para 109 projetos. Total de elementos `data-en` mantido em 86.
4. **Métricas vigentes atualizadas:** 109 projetos, 52 catalogados, 33 certificações (1130h), 86 elementos com `data-en`.

### 2026-09-26 — análise de partida e diretrizes do agente

Sessão de reanálise do repositório antes de retomar o trabalho. Nada de conteúdo mudou: `git status` limpo, working tree sem alterações.

1. **Estado conferido:** 33 `.jpg` (18 em `2023/`, 15 em `2024/`), 33 linhas de certificação no README, 33 itens no currículo, `87` elementos com `data-en`, 17 abas `<details>`, soma dos contadores das 15 abas de projetos = 44. HTML do `index.html` balanceado (`html.parser` sem erros).
2. **Pendências confirmadas como ainda abertas:** o par `10-Docker-Project` (currículo) × `10-Docker-Simple-project` (README); o `<summary>` de Certifications do README com tags cruzadas (o dono pediu para manter); `id="Social impact"` com espaço.
3. **Ambiente:** `/tmp/opencode/` vazio (tmpfs) — validadores e `jsdom` da sessão anterior não existem mais e precisam ser recriados; node 24, npm 11, python3.14 disponíveis.
4. **Nova seção "Diretrizes do agente"** criada no topo do `AGENTS.md` (pedido do dono: "analise o projeto e defina suas diretrizes"). É o contrato operacional: papel, checagens antes de mexer, regras inegociáveis, fluxo da tarefa e obrigação de registrar ao encerrar. As seções detalhadas continuam sendo o fundamento; as diretrizes apontam para elas em vez de duplicar.
5. **Títulos das certificações em inglês no README** (pedido: "veja os nomes em inglês no site index.html e coloque em inglês aqui no readme"): 28 linhas da aba Certifications trocadas pelo texto do `data-en` do currículo, casadas pelo `href`. Conferido com script: 33 linhas, 1130h (653 + 477), nenhum link quebrado, nenhum nome divergente do currículo, `git diff` alterando só as linhas de certificação do `README.md`. Seções do `AGENTS.md` que diziam "títulos em português no README" foram atualizadas. Commits `6e65929` (README) e `fdd2756` (documentação).
6. **Nova regra de commit** (pedido: "sempre faça commit no final"): a regra antiga "não commitar sem pedido explícito" foi substituída — agora toda tarefa termina em commit, um assunto por vez. Registrada como conceito "Commit no fim de cada tarefa".
7. **Remoção do link do Lattes na seção 1** (pedido: "tire o currículo no index.html, não precisa"): o `<li` de `Currículo: lattes.cnpq.br` saiu do contato, PT e `data-en` juntos. Verificado: HTML balanceado, `<title>` intacto, nenhum outro `lattes.cnpq.br` no repositório, `data-en` de 87 → 86. Ver "Contato sem Lattes".

### 2026-09-25 — certificações e bilinguismo

Sessão em que as certificações viraram uma aba completa e o currículo ficou bilíngue. Cada linha é um bloco de trabalho, na ordem em que aconteceu.

1. **Pasta de imagens.** `certificarion/` foi renomeada para `certification/` (o nome do dono, com erro de grafação, foi mantido). As 33 imagens ficaram em `2023/` (18) e `2024/` (15).
2. **Nomes dos cursos.** Extraídos por OCR, não digitados: 33 títulos da Udemy, com correção manual de acentos. O procedimento está na seção de OCR.
3. **Aba Certifications no README** (commits `2065c8c`, `eaa9f9f`, `ef60365`, `1831f2a`, do próprio dono, mensagens `Up`): duas tabelas `Course | Hours | Year`, ordenadas da maior para a menor carga horária dentro de cada ano, com subtítulos `2023 - 18 certifications - 653h` e `2024 - 15 certifications - 477h`. Uma linha de total foi experimentada no topo e **removida a pedido do dono**: no README o total vive só no cabeçalho e no `<summary>`.
4. **Seção 5 do currículo** (commit `5ae6061`): 33 cursos, total `Total: 33 certificações - 1130h.` no topo, `id="certifications"` para permitir link direto. A mesma seção recebeu as mudanças de Stacks, a entrada Tech Leader e o reposicionamento de Formação/Idiomas que já estavam sem commit no working tree.
5. **Imagens versionadas** (commit `ccf436b`) e **`AGENTS.md`** documentado (commit `95c720b`).
6. **Seletor de idioma PT/EN** (commit `b9b203a`): 59 elementos traduzidos na primeira leva, `<title>` e `<meta description>` bilíngues, escolha salva em `localStorage["cv-lang"]`, e remoção do `(concluído).` dos 7 projetos prontos da seção 6.
7. **Títulos das certificações em inglês** (commit `b9b203a`): mais 28 `data-en`, chegando a 87 elementos traduzidos. Os 5 títulos que já estavam em inglês ficaram sem `data-en`.
8. **Análise das ONGs** (commit `83aff60`): os 9 itens da seção 4 foram comparados com a aba Social impact do README (mesma ordem, mesmo `href`, mesmo status). Confirmado com `curl` que `ongfpd` e `ongcq` davam 404; corrigidos para `onfpd` e `onfcq` na URL **e** no rótulo, no PT e no `data-en`, nos dois arquivos.
9. **Ajuste do dono no README** (commit `a842531`): imagem de capa comentada, `44 Catalogued Projects` removido do cabeçalho de contadores e `<summary>` de Certifications com o rótulo dentro de `<a href="#">`. O cabeçalho passou a ser `📁 Projects Overview - 101 | | 🎓 Certifications - 33 - 1130h | 📄 Currículo` — os **44 catalogados continuam valendo** como a soma dos contadores das 15 abas de projetos, só não aparecem mais no cabeçalho.
   - **Pendente de decisão:** nesse mesmo ajuste o `<summary>` ficou com as tags cruzadas (`<a>` fechando dentro do `<span>`), o que o `html.parser` acusa como HTML desbalanceado. O dono pediu para deixar como está; o validador continua reportando o problema. O conserto é fechar a tag na ordem: `<summary><a href="#">Certifications</a> <span ...>(33 certifications - 1130h)</span></summary>`.
10. **Tópico `Agent Skills` no README** (2026-12-15): adicionado `<details id="agent-skills">` (`(0 projects)`) acima de `DevOps` na primeira coluna, seguindo o padrão `<h6><details>` / `<code>` para futuros repositórios de skills específicas.
11. **Segunda coluna mantida apenas com `📌 Pinned Projects`** (2026-12-15): removidos o card `📊 GitHub Metrics` do `README.md` e o workflow `.github/workflows/metrics.yml` após testes, mantendo apenas `📌 Pinned Projects` na segunda coluna.
12. **Card `🌱 Open Source Support` na segunda coluna** (2026-12-27): adicionado `<table width="100%">` abaixo de `📌 Pinned Projects` no `README.md` listando os 4 projetos apoiados (`Neovim`, `SimpleX Chat`, `ArtCraft` em `storytold/artcraft`, e `Anki`), sem coluna de categoria e com padding `&nbsp;` para 31 caracteres monoespaçados igualando a largura de `📌 Pinned Projects`.

## Pendências conhecidas (não corrigidas)

- `README.md`: summaries com `href="#"`; `id="Social impact"` com espaço; 27 imagens sem `alt`.
- `index.html` sem `h1`, sem `<main>`, títulos de experiência em `<p class="title">` em vez de `h3`, ícones de link de 14×14 px.
- `120 projetos` inclui projetos privados/não listados (API do GitHub retorna 57 repositórios públicos).
- Nomes dos arquivos com erro de grafação (`cerification-*`) foram mantidos de propósito, a pedido do dono do perfil; só o diretório foi corrigido (`certificarion` → `certification`).
