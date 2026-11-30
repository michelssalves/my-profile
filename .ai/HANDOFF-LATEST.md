# HANDOFF — Portfólio Michel Alves (my-profile)

> Última atualização: 2026-11-30 13:50 · Modelo de origem: Claude Opus 5.5
> Gatilho: G4 (etapa relevante concluída) · Sessão nº 3

## 0. LEIA ANTES DE QUALQUER COISA
1. Leia `C:\Users\f_dra\.claude\CLAUDE.md` (regras globais do usuário; idioma pt-BR em tudo).
   Este projeto não tem `CLAUDE.md` próprio.
2. Leia este arquivo inteiro.
3. Não existe `.ai/ENV.md` neste projeto.
4. NÃO refaça o que está em "Já concluído". NÃO mexa no que está em "Fora de escopo".
5. A sessão 2 (carrossel de destaques) está em `.ai/handoffs/HANDOFF-2026-11-23-2156.md`. As
   regras dela que continuam valendo foram copiadas para as seções 5 e 6 abaixo.

## 1. Objetivo
Site de portfólio pessoal do Michel Alves em Angular (componentes standalone, signals), com tema
escuro/claro e três idiomas (PT/EN/ES), publicado em https://michelssalves.github.io/my-profile/.

A sessão 3 fez três coisas:
- publicou no GitHub Pages as demos (dados fictícios) das telas PO-UI mais recentes;
- colocou essas demos no portfólio;
- refez o currículo (`.docx` + PDFs PT/EN/ES), que o site baixa pelo botão "Currículo".

## 2. Estado atual
- **Já concluído e validado (2026-11-30):**
  - **Demos PO-UI novas no ar.** Os dois repositórios são públicos e foram criados pelo usuário com "Publish Branch" no VS Code. A demo sai pelo build `-c demo` (`src/demo/protheus-simulado.ts`). As duas respondem 200 e têm `<base href>` certo.

    | Projeto | Pasta | Demo |
    |---|---|---|
    | entradas-enderecamento | `F:\Projetos\entradas-enderecamento` | https://michelssalves.github.io/entradas-enderecamento/ |
    | espelho-ponto | `F:\Projetos\espelho-ponto` | https://michelssalves.github.io/espelho-ponto/ |

  - **Gerencial RH NÃO é repositório separado.** O relatório gerencial é a tabela embaixo do Dashboard RH, no repositório `poui-dashboard-rh`. Por isso o cartão "Gerencial RH" foi tirado do portfólio. A pasta `F:\Projetos\gerencial-rh` existe só localmente (git sem remoto).
  - **poui-dashboard-rh:**
    - Commit `96e5b29`, com a mensagem do usuário, feito depois de limpar os traços da TCP.
    - Script `npm run deploy` acrescentado (`f707133`).
    - Deploy confirmado: o site no ar serve `main-EEXRPX6E.js`.
  - **Portfólio:**
    - Ganhou os cartões Entradas × Endereçamento (`id: 'entradas'`) e Espelho do Ponto (`id: 'espelho'`), cada um com print webp 1200×750, texto PT/EN/ES e cor de `.preview`.
    - O cartão Dashboard RH ganhou print novo, texto novo e stack WebChannel + Charts.
    - Os 7 links das demos respondem 200.
  - **Currículo:**
    - Os 3 PDFs no site são idênticos aos da Área de Trabalho (md5 conferido): `public/CV.Michel.pdf`, `public/cv/CV.Michel.en.pdf` e `public/cv/CV.Michel.es.pdf`.
    - O link leva `?v=20261130b` (`cvVersion` em `hero.ts`) para furar o cache do navegador.
  - **Deploy:** feito pelo usuário, e o site no ar serve `main-XXQRGYLM.js`. A `master` está igual à `origin/master` (topo `84ea7dc`).
- **Em andamento:** nada a registrar.
- **Bloqueado:** nada a registrar.

## 3. Arquivos tocados
| Caminho absoluto | O que é | Estado |
|---|---|---|
| F:\Projetos\my-profile\src\app\shared\portfolio-data.ts | cartões `entradas` e `espelho`; stack do `dashboardrh` | modificado (UTF-8 com BOM, LF) |
| F:\Projetos\my-profile\src\app\shared\language.service.ts | `projects.entradas`/`projects.espelho` e novo `projects.dashboardrh` em pt/en/es | modificado (UTF-8 sem BOM, LF) |
| F:\Projetos\my-profile\src\app\sections\projetos\projetos.css | `.preview[data-project='entradas'/'espelho']` | modificado |
| F:\Projetos\my-profile\src\app\sections\hero\hero.ts | `cvVersion` no link do currículo | modificado (UTF-8 com BOM) |
| F:\Projetos\my-profile\public\projects\{entradas-enderecamento,espelho-ponto,dashboardrh}.webp | prints das demos (1200×750) | criado / substituído |
| F:\Projetos\my-profile\public\CV.Michel.pdf, public\cv\CV.Michel.{en,es}.pdf | currículos publicados | substituídos |
| C:\Users\f_dra\Desktop\CV.Michel.novo.docx | **fonte do currículo PT** (o usuário editou o layout à mão) | modificado |
| C:\Users\f_dra\Desktop\CV.Michel.{en,es}.docx | traduções geradas a partir do PT | criado |
| C:\Users\f_dra\Desktop\CV.Michel.docx | currículo original do usuário | não tocar |
| F:\Projetos\{entradas-enderecamento,espelho-ponto}\README.md, src\demo\protheus-simulado.ts | README no molde dos publicados; dados fictícios sem nomes da TCP | modificado |

## 4. Decisões técnicas tomadas (e o PORQUÊ)
- **Nada da TCP nos repositórios públicos** (memória `feedback-projeto-portfolio-sem-card` da slug Protheusv12).
  - Saíram dos dados fictícios os nomes de CC e departamento com cara de terminal portuário (EMPILHADEIRA GP, TRANSTEINER, PORTUARIOS, PARANAGUA).
  - Saíram também os cards ERP-470/477, os fontes `TCP_*` dos READMEs/comentários e o `TCP_DASHBOARD_RH.PRW` numa mensagem de erro.
  - O usuário aprovou essa limpeza também no poui-dashboard-rh.
- **Gerencial RH sem cartão próprio:** a tela já está dentro do Dashboard RH, e o usuário apontou isso. Cartão duplicado com link 404 não serve.
- **Currículo editado no `.docx` do usuário, sem reconstruir.**
  - O layout é dele: contatos com `|`, valor hora numa linha própria, formação em 3 linhas.
  - As alterações são feitas por script Python que troca só o texto de `<w:t>` ou clona parágrafos (por exemplo, o de "Aprovações Pendentes" para criar projeto novo com hyperlink).
  - O PDF é exportado pelo Word via COM (`ExportAsFixedFormat(...,17)`).
- **Habilidades no formato JSON** dentro do currículo: decisão do usuário.
  - Protheus{Dev, Módulos}, PHP, JavaScript, SQL.
  - Módulos: Compras, Estoque, Gestão de Contratos, Contabilidade, Gestão de Pessoas, Ponto Eletrônico.
- **Caber em uma página cortando texto, nunca diminuindo fonte ou espaço.**
  - O resumo perdeu a frase "o que ajuda a entender a rotina…".
  - "Manutenção e correção de bugs" foi fundida ao 1º tópico da TCP.
- **EN/ES:** telefone com +55 e valor hora com "(BRL)"; idioma do documento trocado para en-US/es-ES.
- **`cvVersion` em `hero.ts`:** o PDF mantém o mesmo nome, e o navegador mostrava o antigo do cache (o servidor já tinha o novo). Troque o valor a cada atualização do currículo.

## 5. ⚠️ Armadilhas descobertas (gotchas)
- **Push e deploy bloqueados para o agente** pelo classificador do modo automático.
  - O usuário roda `! cd F:/Projetos/<repo> && git push && npm run deploy`.
  - No `!`, use **barras normais**: com `F:\Projetos\...` o bash come as barras invertidas, o `cd` falha e o comando roda na pasta errada. Aconteceu e republicou o my-profile sem querer.
- **Git Bash converte `--base-href /repo/`** em `C:/Program Files/Git/repo/`. O build passa e a página abre em branco.
  - Ao rodar `ng build` pelo Bash, use `MSYS_NO_PATHCONV=1`.
  - O `npm run deploy` não sofre disso.
  - Memória: `reference-git-bash-base-href-msys`.
- **Repositório novo no GitHub sem o `gh` instalado:** o "Publish Branch" do VS Code só cria o repositório se ele **não tiver `origin`**. Com `origin` apontando para um repositório inexistente, dá "Repository not found".
- **`.docx` aberto no Word fica travado** (PermissionError). Nunca grave por cima. Aplique numa cópia e peça para fechar o Word.
- **O Word picota texto em runs** ("Linke"/"d"/"In"). Para achar texto, junte os `<w:t>` do parágrafo ou rode `merge_runs.py` da skill docx. Esse script precisa de `defusedxml` e de rodar **sem `python -I`**, porque importa módulos da própria pasta.
- **A edição do usuário no `.docx` perdeu o hyperlink do "Portfólio"** (virou texto, escrito "Portifólio"). Depois de ele editar, confira os links no PDF: `re.findall(rb'/URI\s*\(([^)]*)\)')`.
- **Print das demos por CDP (Chrome headless):**
  - Em template string JS, `\d` vira `d`: use `[0-9]`.
  - No espelho-ponto, o "Consultar" exige marcar centro de custo (`po-multiselect` → `li` com código).
  - A seção Projetos do portfólio só aparece rolando com `Input.dispatchMouseEvent` `mouseWheel`, porque há animação de revelar ao rolar.
- **Commit do VS Code sem mensagem** abre a aba `COMMIT_EDITMSG` e trava a caixa de mensagem até fechar. Não dá para matar o processo pelo agente (bloqueado).
- Herdado da sessão 2:
  - O screenshot headless congela as animações CSS no quadro 0.
  - O orçamento `anyComponentStyle` está em 20/24 kB.
  - O build às vezes falha ao embutir o Google Fonts; basta repetir.
  - "Site off" logo depois do deploy é cache: use Ctrl+F5.

## 6. 🚫 Fora de escopo — NÃO MEXER
- **Não pôr dados, código, cards ou nomes internos da TCP** em repositório público, demo ou portfólio.
- **Não refazer o layout do currículo:** o usuário ajustou à mão. Só troque texto, mantendo o estilo.
- **Não sobrescrever `C:\Users\f_dra\Desktop\CV.Michel.docx`** (original do usuário).
- **Não voltar com o cartão Gerencial RH** (é parte do Dashboard RH).
- **Não diminuir fonte, margem ou espaçamento** do currículo para caber: corte texto e avise.
- Herdados da sessão 2:
  - Não pôr HBO no anúncio do carro.
  - Não voltar com o grupo "Projetos próprios".
  - Não reordenar o carrossel.
  - Não promover vídeo para o motorista.
  - Não gravar segredos (chave do biblia-quiz).
  - Não inventar números.

## 7. Próximos passos concretos
Nenhum pendente. Possíveis, se o usuário pedir:
1. **Nova demo PO-UI no portfólio:**
   1. Clonar um cartão em `portfolio-data.ts`.
   2. Criar a chave `projects.<id>` em pt/en/es e o `.preview[data-project='<id>']` no CSS.
   3. Gerar o print webp 1200×750 a partir da demo com dados.
2. **Novo projeto no currículo:**
   1. Clonar o parágrafo do último projeto nos três `.docx` (há script de exemplo no histórico desta sessão: `novos_projetos.py`).
   2. Exportar o PDF pelo Word e conferir que cabe numa página.
   3. Copiar para `public/` e trocar `cvVersion`.
3. **Apagar `F:\Projetos\gerencial-rh`:** só se o usuário quiser. Não está publicado em lugar nenhum.

## 8. Comandos de validação
```bash
cd /f/Projetos/my-profile
git log --oneline -3      # topo esperado: 84ea7dc (projetos novos nos currículos)
git status -sb | head -1  # esperado: master...origin/master, sem ahead
npx ng build 2>&1 | grep -iE "error|complete"

# site no ar: build atual (em 2026-11-30: main-XXQRGYLM.js)
curl -s "https://michelssalves.github.io/my-profile/?x=$RANDOM" | grep -oE 'main-[A-Z0-9]+\.js'

# todas as demos linkadas no portfólio devem responder 200
for u in poui-dashboard-rh poui-invoice-report-v2 livro-ibs-cbs aprovacoes-pendentes entradas-enderecamento espelho-ponto stock-contol-vue; do
  echo "$u $(curl -s -o /dev/null -w '%{http_code}' https://michelssalves.github.io/$u/)"; done

# currículos no ar iguais aos locais
for f in CV.Michel.pdf cv/CV.Michel.en.pdf cv/CV.Michel.es.pdf; do
  [ "$(curl -s "https://michelssalves.github.io/my-profile/$f?v=20261130b" | md5sum | cut -c1-8)" = "$(md5sum < public/$f | cut -c1-8)" ] && echo "$f ok" || echo "$f DIFERENTE"; done
```
O usuário roda a publicação: `! cd F:/Projetos/my-profile && git push && npm run deploy`

## 9. Decisões pendentes do usuário
- Se mantém ou apaga a pasta local `F:\Projetos\gerencial-rh`.
- Herdado da sessão 2: HBO no anúncio, que depende de a aba existir no app `F:\Projetos\app-car-auto`.
- Herdado da sessão 1: logos oficiais de Protheus/ADVPL/TLPP. O valor hora R$ 80 no `.docx` já foi resolvido.

## 10. Histórico resumido das sessões
| Sessão | Data | Modelo | O que foi feito |
|---|---|---|---|
| 1 | 2026-11-09 | Claude Opus 5.5 | Favicon MA, valor hora R$ 80 nos CVs, WhatsApp/Gmail + botão flutuante, stack com ícones, efeitos visuais, prints dos projetos |
| 2 | 2026-11-16 a 23 | Claude Opus 5.5 | Carrossel de destaques (Vídeos no Carro, Trilhas, MargemHub, Quiz da Bomba, Learning English); grupo "Projetos próprios" removido |
| 3 | 2026-11-30 | Claude Opus 5.5 | Demos entradas-enderecamento e espelho-ponto publicadas; poui-dashboard-rh com deploy e limpeza TCP; portfólio com 2 cartões novos e Dashboard RH renovado; currículo refeito (.docx + PDF PT/EN/ES) com habilidades em JSON e 6 projetos; `cvVersion` contra cache |
