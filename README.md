<div align="center">

# cloudflare-atlas

**Skill para o Claude Code montar e revisar sistemas na Cloudflare sem inventar preço, limite ou configuração.**

[![versão 1.0.0](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)](CHANGELOG.md)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)](#instalação-manual)
[![Cloudflare catálogo](https://img.shields.io/badge/Cloudflare-catálogo-f38020)](#uso)
[![licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

<img src="docs/fluxo.svg" alt="Sua pergunta leva o Claude ao catálogo da skill, à documentação ao vivo e à resposta" width="760">

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Aviso de risco](#aviso-de-risco)
- [Instalar com um prompt](#instalar-com-um-prompt)
- [Instalação manual](#instalação-manual)
- [Uso](#uso)
- [Como é testado](#como-é-testado)
- [Créditos e licenças](#créditos-e-licenças)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limites conhecidos](#limites-conhecidos)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

</details>

## Por que usar

O que o modelo sabe de cor sobre a Cloudflare envelhece rápido. A skill entrega um mapa dos produtos e manda conferir a página atual antes de citar um número.

- **Um arquivo por produto** em `references/products/`, e os endpoints da API em `references/api/`.
- **Arquitetura e auditoria:** roteiros para montar um sistema inteiro na Cloudflare e para revisar código de Workers e arquivos `wrangler`.
- **A documentação ao vivo vence:** o que está salvo aqui é uma foto.

## Aviso de risco

> [!WARNING]
> Preço e limite mudam. Trate qualquer número daqui como ponto de partida e confirme na página da Cloudflare antes de decidir gasto. A skill não é afiliada nem endossada pela Cloudflare.

## Instalar com um prompt

```text
Instale a skill cloudflare-atlas seguindo o guia
https://raw.githubusercontent.com/thaleslaray/cloudflare-atlas/main/INSTALL.md
Leia o guia inteiro antes de rodar qualquer comando e me diga o que vai fazer.
```

> [!NOTE]
> Precisa do Claude Code e do `git`.

## Instalação manual

No macOS ou no Linux:

```bash
git clone https://github.com/thaleslaray/cloudflare-atlas ~/.claude/skills/cloudflare-atlas
```

No Windows (PowerShell):

```powershell
git clone https://github.com/thaleslaray/cloudflare-atlas "$env:USERPROFILE\.claude\skills\cloudflare-atlas"
```

Feche e abra o Claude Code e rode `/skills`: o `cloudflare-atlas` deve aparecer. Para atualizar: `git -C ~/.claude/skills/cloudflare-atlas pull`.

## Uso

O agente chama a atlas sozinho quando a conversa envolve Cloudflare. Você também pode pedir:

```text
/cloudflare-atlas quero montar um sistema de agendamento inteiro na Cloudflare
```

```text
Use a cloudflare-atlas para revisar o meu wrangler.jsonc
```

```text
Qual o endpoint da API para criar um bucket R2? Use a cloudflare-atlas.
```

## Como é testado

| Conferência | O que prova |
|---|---|
| `scripts/check-repo` | Caminhos citados existem, cada item do catálogo tem arquivo, nada pessoal nos arquivos |
| `scripts/check-pointers` | As referências entre arquivos de produto apontam para arquivos que existem |
| `scripts/update-check` | Compara a lista de produtos com a da Cloudflare ao vivo (usa a rede; é rodado à mão) |

Essas conferências não provam que o conteúdo sobre cada produto está certo.

## Créditos e licenças

O conteúdo foi construído a partir de materiais abertos da Cloudflare (Apache 2.0, CC BY 4.0 e MIT). Os créditos e as mudanças estão em [ATTRIBUTION.md](ATTRIBUTION.md).

## Estrutura do repositório

```text
SKILL.md             o mapa que o Claude segue
references/          um arquivo por produto, API, revisão de código e frameworks
scripts/             conferências e atualização do conteúdo
evals/               perguntas de avaliação da skill
INSTALL.md           guia que o agente segue no "Instalar com um prompt"
```

## Limites conhecidos

- O conteúdo é uma foto da data da última passada, registrada no [CHANGELOG.md](CHANGELOG.md).
- O conteúdo das referências está em inglês.
- As perguntas em `evals/` não rodam sozinhas.

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray, para o que é original. O material da Cloudflare mantém as licenças dele (veja [ATTRIBUTION.md](ATTRIBUTION.md)).
