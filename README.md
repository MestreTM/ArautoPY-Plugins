# ArautoPY-Plugins

Índice curado de plugins para o [ArautoPY](https://github.com/MestreTM/ArautoPY-Integrador-Terminais-de-consulta-ERP-PDV).

Este repositório **não contém código de plugin nenhum**. Ele guarda só a
lista (`index.json`) de plugins conhecidos e aprovados, com nome, descrição
e ícone de cada um. O código de cada plugin vive no próprio repositório do
autor.

## Como funciona

Sem servidor, sem API key, sem configuração — o conteúdo deste repositório
é servido publicamente via [jsDelivr](https://www.jsdelivr.com/), que
espelha repositórios públicos do GitHub automaticamente:

```
https://cdn.jsdelivr.net/gh/MestreTM/ArautoPY-Plugins@main/index.json
```

O ArautoPY consulta essa URL pra montar a lista de plugins disponíveis
para instalação/atualização online. Ícones seguem o mesmo esquema:

```
https://cdn.jsdelivr.net/gh/MestreTM/ArautoPY-Plugins@main/icons/<id-do-plugin>.<png|jpg|gif>
```

## Estrutura

```
ArautoPY-Plugins/
├── index.json      # lista curada de plugins
├── icons/           # um ícone por plugin, nome = <id>.<png|jpg|gif>
└── README.md
```

## Formato do `index.json`

```json
[
  {
    "id": "propagandas_tc506",
    "repo": "MestreTM/propagandas_tc506_plugin",
    "tag": "v1.0.0",
    "nome": "Propagandas TC-506M",
    "descricao": "Gera propagandas 480×272 BMP a partir de template e envia aos terminais TC-506 conectados.",
    "icone": "icons/propagandas_tc506.png",
    "min_versao_app": "2.4.0"
  }
]
```

| Campo | Obrigatório | Descrição |
|---|---|---|
| `id` | Sim | Identificador único do plugin. Deve bater com o `id` do `plugin.json` do próprio plugin. |
| `repo` | Sim | Repositório do plugin, formato `owner/repo`. |
| `tag` | Sim | Tag da release aprovada para distribuição. Nunca aponta pra `main`/branch. |
| `nome` | Sim | Nome de exibição. |
| `descricao` | Sim | Descrição curta (1–2 frases), usada na listagem. |
| `icone` | Sim | Caminho relativo dentro deste repo, pasta `icons/`. |
| `min_versao_app` | Não | Versão mínima do ArautoPY compatível com essa versão do plugin. |

> Os campos usam os mesmos nomes em português do `plugin.json` local do
> ArautoPY (`nome`, `descricao`), pra manter um único vocabulário no
> projeto — não usar `name`/`description` em inglês em entradas novas.

## Ícones

- Formatos aceitos: **PNG, JPG ou GIF**.
- Nome do arquivo: `icons/<id-do-plugin>.<extensão>` — precisa bater com o
  `id` da entrada correspondente no `index.json`.
- Recomendado: imagem quadrada, até 256×256px, arquivo leve (menor que 200 KB).

## Como publicar um plugin

1. O código do plugin vive no **seu próprio repositório**, público, com
   pelo menos uma Release publicada (tag no formato `vX.Y.Z`).
2. Na raiz do repo, na tag da release, deve existir um `plugin.json`
   seguindo o formato usado pelo ArautoPY (`id`, `nome`, `versao`,
   `descricao`, `autor`, e opcionalmente `min_versao_app`, `repo`, `tag`).
3. Abra um **Pull Request** neste repositório (`ArautoPY-Plugins`)
   adicionando:
   - Uma entrada em `index.json` (formato acima)
   - Um ícone em `icons/`
4. O PR é revisado antes do merge. Só entra no índice o que for aprovado.

## Sobre integridade e segurança

- Só o que passa por Pull Request revisado entra neste índice — esse é o
  portão de confiança do sistema, não um checksum.
- O ArautoPY instala plugins a partir daqui **sempre mediante confirmação
  explícita do usuário**; nada é baixado ou atualizado automaticamente em
  segundo plano.
- Um `checksum_sha256` opcional pode ser incluído no `plugin.json` do
  próprio plugin como informação adicional, mas não é usado como bloqueio
  de instalação — tarballs gerados automaticamente pelo GitHub não têm
  checksum garantido como estável ao longo do tempo.

## Atualizando uma versão já publicada

Editar a entrada correspondente em `index.json` (campo `tag`, e `nome`/
`descricao`/`icone` se mudaram) via Pull Request. Depois do merge, o cache
do jsDelivr para arquivos presos à branch `@main` pode levar alguns
minutos para atualizar; para forçar:

```
https://purge.jsdelivr.net/gh/MestreTM/ArautoPY-Plugins@main/index.json
```