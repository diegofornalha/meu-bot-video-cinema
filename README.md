# meu-bot-video-cinema

O **Vídeo de cinema** do [meu-bot](https://github.com/diegofornalha/meu-bot): um plano de cinema de poucos segundos,
feito no Blender a partir de uma frase: gráfico de barras, dominó ou fundo em laço. O agente escreve a ficha do plano,
você confirma; ele constrói a cena olhando fotos dela, você aprova um quadro de teste, e só então o Estúdio renderiza e
entrega o MP4.

Módulo `video-cinema`, página **Estúdio de cinema** em `127.0.0.1:8873`. Antes morava em `cinema/` do
[meu-bot-video](https://github.com/diegofornalha/meu-bot-video); o histórico veio junto. O
[Vídeo de fantasia](https://github.com/diegofornalha/meu-bot-video-fantasia) leva uma cópia da parte do Blender daqui.

## Instalar colando o link

1. No meu-bot, abra **Módulos › Meus módulos › Importar pelo link**.
2. Cole `https://github.com/diegofornalha/meu-bot-video-cinema`.
3. Confira a prévia (nome, descrição, requisitos, porta 8873, versão e commit) e clique em **Instalar**.
4. Abra o **Estúdio de cinema** e escreva o que o plano deve mostrar.

**Atualizar** baixa de novo e mostra o commit novo antes de trocar. **Remover** para a página e apaga a cópia. Os
planos ficam em `~/.local/share/meu-bot-video/cinema`, a mesma pasta de quando o módulo vinha no meu-bot-video, então
nada se perde ao trocar de um para o outro.

Requisitos: Blender 4.2 ou mais novo (usado sem janela; não precisa abrir), Claude Code, Node 22 ou mais novo e ffmpeg.
Placa de vídeo ajuda: sem ela o render usa o processador e demora mais. O instalador não baixa nada; o `testar.sh` diz
se o Blender falta, é antigo ou não abre sem janela.

## Rodar pelo terminal

```sh
git clone https://github.com/diegofornalha/meu-bot-video-cinema
cd meu-bot-video-cinema
sh modulo-cinema/instalar.sh          # sobe o Estúdio em http://127.0.0.1:8873
sh modulo-cinema/testar.sh            # termina em teste=ok
sh modulo-cinema/desinstalar.sh       # para a página; nunca apaga dados
```

Sem `MODULO_PAGINA_TOKEN` a página abre sem token (só em `127.0.0.1`). Para testar sem tocar no Estúdio de verdade nem
nos seus projetos, use outra porta e outra pasta de dados:

```sh
D=$(mktemp -d); echo tokenDeTeste > "$D/pagina.token"
export MODULO_DIR="$D" MODULO_PAGINA_TOKEN="$D/pagina.token" MODULO_OPCOES="$D/opcoes.json" MODULO_DADOS="$D/dados" PORTA_DE_TESTE=8895
sh modulo-cinema/instalar.sh
open "http://127.0.0.1:8895/?token=tokenDeTeste"
sh modulo-cinema/testar.sh
sh modulo-cinema/desinstalar.sh
```

| Variável | Padrão | Para quê |
|---|---|---|
| `MODULO_DADOS` ou `MEU_BOT_VIDEO_DADOS` | `~/.local/share/meu-bot-video` | onde ficam os planos (em `cinema/`); a memória de gostos vem de `gostos/GOSTOS.md` daqui |
| `MEU_BOT_VIDEO_ENTREGAS` | `entregas` do `config.json` | para onde vai o MP4 pronto (em `cinema/`) |
| `MEU_BOT_VIDEO_BLENDER` | `blender` do `config.json`, depois os lugares de costume | o executável do Blender |
| `MODULO_PAGINA_TOKEN` | nenhum | arquivo com o token que a página exige |
| `MODULO_OPCOES` | `~/.local/share/meu-bot/modulos/video-cinema/opcoes.json` | as opções salvas no app |
| `PORTA_DE_TESTE` | `8873` | outra porta, para testar ao lado do Estúdio de verdade |

## O que tem aqui

```
modulos.json            a ficha do módulo (um só), a que o meu-bot lê na prévia
config.json             a pasta de entregas e o caminho padrão do Blender
docs/produto.md         o que o agente pode dizer sobre o meu-bot (tirado de agentesgrok.com)
modulo-cinema/          instalar.sh, desinstalar.sh e testar.sh (o contrato do meu-bot)
cinema/                 o Estúdio: server.mjs, receitas, Blender sem janela (blender.mjs), render e ui/
  base/                 o palco (palco.py) e a biblioteca mbv.py que a cena.py importa
  receitas/, exemplos/  as três receitas e as cenas de partida
  CONTRATO.md           o que a cena.py tem de declarar
  MANUAL.md             o ofício do plano, que o agente lê antes de construir
ferramentas/checar.sh   a prova: sintaxe, JSONs, versão e testes; termina em "erros: 0"
tests/                  o contrato com o meu-bot e uma instalação de verdade numa porta livre
CHANGELOG.md            o que mudou em cada versão
```

## Versões

`x.y.z` em três lugares sempre iguais: `versao` no `modulos.json`, a seção de cima do `CHANGELOG.md` e a marca
`video-cinema-v<versão>` no git (criada sozinha ao mesclar). O que está na `main` é o que o app baixa.

## PR entra sozinha

Como no meu-bot: PR de quem é do repositório entra na `main` sem ninguém apertar botão.

- **Testes** (`testes.yml`) roda o `ferramentas/checar.sh` em toda PR, inclusive de fork, só com leitura e sem segredo.
- **Revisão Claude** (`revisao-pr.yml`) comenta a PR quando ela abre (precisa do segredo `CLAUDE_CODE_OAUTH_TOKEN`).
- **Entrar** (`entrar.yml` + `ferramentas/entrar.mjs`) junta a PR com a `main`, roda a checagem e, passando, mescla e
  cria a marca da versão.
- **Segura a PR:** rascunho, rótulo `nao-mesclar`, "NÃO MESCLAR" no título, conversa da revisão sem resolver, conflito
  ou checagem falhando. PR de fork e PR que mexe em `.github/workflows` entram à mão.

## Licença

[MIT](LICENSE). Nada de terceiros vem no repositório; o Blender (GPL) é um programa à parte, que o Estúdio só chama.

Como contribuir: [CONTRIBUTING.md](CONTRIBUTING.md).
