# Relatório de Segurança e Verificações: SeguraLab

Registro das cinco vulnerabilidades identificadas e corrigidas na aplicação local (`http://127.0.0.1:8788`), conforme o roteiro do [README.md](README.md).

## Tabela de entrega

| Incidente | Causa identificada | Correção realizada | Evidência antes/depois |
|---|---|---|---|
| SEC-01 | `App.buscar` montava a SQL por concatenação direta com `Statement` e deixava `%` e `_` ativos como curingas do `LIKE`. | Uso de `PreparedStatement` para `autor` e filtro, somado ao método `escaparLike` (`\`, `%`, `_`) com `LIKE ? ESCAPE '\'`. | **Antes:** `q=d'agua` deu `500` (`SQLITE_ERROR`); `x%' OR 1=1 --` como `bia` retornou `200` com 4 chamados (incluindo `103` e `104` de `leo`); `q=%` e `q=_` retornaram todos os 6 chamados de `bia`. **Depois:** `q=d'agua` retornou `200 []` (e `q=D'AGUA` retornou só `#108` após cadastro); payload SQLi retornou `200 []`; `q=%` retornou só `#105` (`Taxa 100% no link`) e `q=_` só `#106` (`bancada_04 offline`). |
| SEC-02 | `cartao(c)` em `web/app.js` usava `descricao.innerHTML = c.descricao`, convertendo texto do usuário em HTML na listagem e no detalhe. | Troca de `innerHTML` por `textContent` em `web/app.js` e envio do cabeçalho `Content-Security-Policy` restritivo no servidor. | **Antes:** `web/app.js` (linha 18) gravava `c.descricao` em `innerHTML`, sem CSP na resposta de `GET /`. **Depois:** `POST /api/chamados` com `<b>Exemplo</b> texto normal` retornou `201` preservando a string no JSON; `web/app.js` (linha 23) grava em `textContent` (`node --check web/app.js` saiu com `0`); `GET /` envia `Content-Security-Policy: default-src 'self'; script-src 'self'; ...`. |
| SEC-03 | `App.detalhar` consultava o chamado pelo `id` sem verificar se o usuário autenticado era o autor ou tinha perfil de suporte. | Validação de posse após a leitura do registro: se `!pessoa.admin && !pessoa.id.equals(c.autor)`, o servidor lança `Erro(403, ...)`. | **Antes:** com perfil `bia`, `GET /api/chamados/103` retornava `200` exibindo o chamado de `leo`. **Depois:** `bia` em `GET /api/chamados/103` recebeu `403` (`{"erro":"Acesso proibido a este chamado."}`), `GET /api/chamados/101` continuou `200` e `admin` em `GET /api/chamados/103` continuou `200`. |
| SEC-04 | `App.criar` aceitava qualquer entrada sem `strip()`, sem validar tamanho (`3..80` e `5..400`), sem bloquear controles e assumindo `"MEDIA"` quando `prioridade` faltava. | Normalização com `strip()` e `\r\n` para `\n`, checagem de comprimentos e caracteres de controle em `criar` e validação estrita de `prioridade` (`BAIXA`, `MEDIA`, `ALTA`). | **Antes:** título `"ab"`, apenas espaços, 81 caracteres, descrição `"abcd"`, apenas espaços, 401 caracteres, `prioridade=URGENTE` e prioridade ausente retornaram `201` e salvaram no banco. **Depois:** todos os inválidos retornaram `400`; entrada `"  Titulo aparado  "` e `"  Descricao aparada  "` com `ALTA` salvou aparada com `201`. |
| SEC-05 | `App.detalhar` chamava `Integer.parseInt` sem validar formato nem tratar `NumberFormatException`, e `atender` devolvia ambiente, string JDBC e stack trace no erro `500`. | Criação de `parseProtocolo` aceitando apenas inteiros positivos (`[1-9][0-9]*` em `int`) com `400`, além de logar exceções apenas em `System.err` com JSON genérico `500`. | **Antes:** `/api/chamados/abc`, `/9999999999999` e `/` retornaram `500` com `ambiente=LAB-FICTICIO`, `banco=jdbc:sqlite::memory:` e stack trace; `/0` e `/-1` deram `404`; `/+101` deu `200`. **Depois:** todos esses casos inválidos deram `400` (`{"erro":"Protocolo invalido."}`) e `/999` manteve `404`. |

---

## Detalhamento por vulnerabilidade

### SEC-01: Pesquisa não confiável
- **Localização:** `App.buscar` em `src/br/edu/seguralab/App.java` (linhas 42 a 50 na versão original; linhas 42 a 66 na versão corrigida).
- **Causa:** A consulta era montada concatenando `pessoa.id` e `termo.toLowerCase(Locale.ROOT)` diretamente na string SQL executada por `Statement.executeQuery(sql)`. Um apóstrofo encerrava a string SQL e causava erro de sintaxe; condições booleanas alteravam o filtro de perfil; e os caracteres `%` e `_` eram interpretados pelo SQLite como curingas do operador `LIKE`.
- **Correção aplicada:** Commits `550efba` e `1097875`. Substituição por `PreparedStatement` com placeholders `?` para `autor` e padrão de busca, e criação de `escaparLike` para escapar `\`, `%` e `_` antes de aplicar `LOWER(titulo) LIKE ? ESCAPE '\'`.
- **Evidências coletadas:**
  - **Antes:**
    - `GET /api/chamados?q=d'agua` (sessão `bia`): `500` com `SQLITE_ERROR (near "agua": syntax error)` e stack trace.
    - `GET /api/chamados?q=x%' OR 1=1 --` (sessão `bia`): `200` retornando `#101`, `#102` (`bia`) e também `#103`, `#104` (`leo`).
    - Após cadastrar `#105` (`Taxa 100% no link`), `#106` (`bancada_04 offline`), `#107` (`bancada 04 normal`) e `#108` (`Caixa d'agua sala 2`), `q=%` e `q=_` retornaram todos os 6 chamados da `bia`.
  - **Depois:**
    - `GET /api/chamados?q=d'agua` (antes de cadastrar `#108`): `200 []`. Após cadastrar `#108`, `q=D'AGUA`: `200` retornando apenas `#108`.
    - `GET /api/chamados?q=x%' OR 1=1 --`: `200 []`.
    - `GET /api/chamados?q=%`: `200` retornando apenas `#105`. `GET /api/chamados?q=_`: `200` retornando apenas `#106` (sem incluir `#107`).
    - `GET /api/chamados?q=INVENTARIO` (sessão `admin`): `200` retornando `#103`.

### SEC-02: Formatação inesperada
- **Localização:** `cartao(c)` em `web/app.js` (linha 18 na versão original; linha 23 na versão corrigida) e cabeçalhos em `App.resposta` (`src/br/edu/seguralab/App.java`, linhas 160 a 169).
- **Causa:** Enquanto título, protocolo, prioridade e autor usavam `textContent`, a descrição do chamado era atribuída a `descricao.innerHTML`. Como `cartao(c)` gera os elementos tanto em `listar()` quanto em `detalhar()`, qualquer marcação HTML salva na descrição era interpretada pelo navegador.
- **Correção aplicada:** Commits `4f8c5b0` e `66bf636`. Alteração para `descricao.textContent = c.descricao;` em `web/app.js` (mantendo quebras de linha pelo CSS `white-space: pre-wrap` já existente em `web/styles.css`) e adição dos cabeçalhos `Content-Security-Policy`, `X-Frame-Options: DENY` e `Referrer-Policy: no-referrer` em `App.resposta`.
- **Evidências coletadas:**
  - **Antes:** `web/app.js` gravava `c.descricao` em `innerHTML`, permitindo criação de tags HTML a partir da entrada do usuário; `GET /` não retornava `Content-Security-Policy`.
  - **Depois:** `POST /api/chamados` com `titulo=Teste formatacao` e `descricao=<b>Exemplo</b> texto normal` retornou `201` mantendo `"descricao":"<b>Exemplo</b> texto normal"` no JSON; `web/app.js` utiliza `textContent` na montagem do `<p>` (sintaxe validada com `node --check web/app.js`, código `0`); `GET /` inclui `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`.

### SEC-03: Registro fora do perfil
- **Localização:** `App.detalhar` em `src/br/edu/seguralab/App.java` (linhas 51 a 61 na versão original; linhas 77 a 90 na versão corrigida).
- **Causa:** O método recebia o objeto `Persona pessoa`, porém consultava `WHERE id = ?` e devolvia o chamado encontrado sem conferir se o solicitante era o autor do registro ou se possuía perfil `admin`.
- **Correção aplicada:** Commit `bd1f076`. Após carregar `Chamado c`, o método verifica `if (!pessoa.admin && !pessoa.id.equals(c.autor))` e lança `new Erro(403, "Acesso proibido a este chamado.")`, atendendo ao contrato HTTP `403` do `README.md`.
- **Evidências coletadas:**
  - **Antes:** com cookie da sessão `bia`, `GET /api/chamados/103` retornou `200` com `{"id":103,"autor":"leo","titulo":"Revisao de inventario",...}`.
  - **Depois:** com sessão `bia`, `GET /api/chamados/101` retornou `200`, e `GET /api/chamados/103` retornou `403` (`{"erro":"Acesso proibido a este chamado."}`). Com sessão `admin`, `GET /api/chamados/103` retornou `200`.

### SEC-04: Solicitações inconsistentes
- **Localização:** `App.criar` em `src/br/edu/seguralab/App.java` (linhas 62 a 70 na versão original; linhas 91 a 117 na versão corrigida).
- **Causa:** As restrições de preenchimento existiam apenas nos atributos HTML (`required`, `minlength`, `maxlength` e `<select>`) de `web/index.html`. No servidor, `criar` não aplicava `strip()`, não conferia tamanho nem caracteres de controle e aceitava qualquer string em `prioridade`, além de usar `"MEDIA"` como fallback se o campo não fosse enviado.
- **Correção aplicada:** Commits `e99bcee`, `c10cc53` e `c5234e3`. Normalização com `strip()` e conversão de `\r\n`/`\r` para `\n` na descrição; validação de tamanho de título (`3..80`) e descrição (`5..400`) com bloqueio de caracteres de controle (`contemControleInvalido`); e checagem de `prioridade` contra `Set.of("BAIXA", "MEDIA", "ALTA")`, usando `COALESCE(MAX(id), 100) + 1` para o novo protocolo.
- **Evidências coletadas:**
  - **Antes (`POST /api/chamados` como `bia`):**
    - `titulo=ab` (`2` chars), `titulo="     "` (só espaços), `titulo` com `81` chars: todos retornaram `201` e foram gravados.
    - `descricao=abcd` (`4` chars), `descricao="       "` (só espaços), `descricao` com `401` chars: todos retornaram `201` e foram gravados.
    - `prioridade=URGENTE` e requisição sem o campo `prioridade`: ambos retornaram `201` (`URGENTE` salvo no banco e ausência convertida em `MEDIA`).
    - `"  Titulo aparado  "` foi salvo sem remover os espaços das bordas.
  - **Depois (`POST /api/chamados` como `bia`):**
    - Todos os casos inválidos acima (mais título com quebra de linha `\n` e descrição com byte nulo `\0`) retornaram `400` sem inserir no banco.
    - `titulo="  Titulo aparado  "`, `descricao="  Descricao aparada  "`, `prioridade=ALTA` retornou `201` salvo como `"Titulo aparado"` e `"Descricao aparada"`.
    - `descricao="Linha 1\r\nLinha 2"` retornou `201` normalizada como `"Linha 1\nLinha 2"`.

### SEC-05: Informação interna em mensagens de erro
- **Localização:** `App.detalhar` e bloco `catch (Exception e)` de `App.atender` em `src/br/edu/seguralab/App.java` (linhas 52 e 147 a 150 na versão original; linhas 67 a 76 e 206 a 210 na versão corrigida).
- **Causa:** `Integer.parseInt(numero)` lançava `NumberFormatException` sem captura para letras, vazio ou números acima de `Integer.MAX_VALUE`, além de aceitar `0`, negativos e prefixo `+`. Toda exceção não prevista caía no `catch (Exception e)`, que serializava `ambiente=LAB-FICTICIO | banco=jdbc:sqlite::memory:` e todo o stack trace Java na resposta JSON `500`.
- **Correção aplicada:** Commits `c9ee211` e `d60ada6`. Extração de `parseProtocolo`, que aceita apenas `[1-9][0-9]*` dentro da faixa de `int` e lança `Erro(400, "Protocolo invalido.")`, e alteração do `catch (Exception e)` para registrar o stack trace apenas em `System.err` no servidor, devolvendo `500` com `{"erro":"Erro interno inesperado."}`.
- **Evidências coletadas:**
  - **Antes:**
    - `GET /api/chamados/abc`, `/api/chamados/9999999999999` e `/api/chamados/`: `500` expondo `ambiente=LAB-FICTICIO | banco=jdbc:sqlite::memory: | java.lang.NumberFormatException...`.
    - `GET /api/chamados/0` e `/api/chamados/-1`: `404` (`Chamado nao encontrado.`).
    - `GET /api/chamados/+101`: `200` retornando o chamado `101`.
  - **Depois:**
    - `GET /api/chamados/abc`, `/0`, `/-1`, `/+101`, `/9999999999999` e `/`: todos `400` com `{"erro":"Protocolo invalido."}` e sem detalhes internos.
    - `GET /api/chamados/999`: `404` com `{"erro":"Chamado nao encontrado."}`.
