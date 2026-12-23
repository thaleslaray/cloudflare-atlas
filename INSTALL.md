# Guia de instalação para o agente

Este arquivo é para o **agente de código** (Claude Code ou a aba Code do Claude Desktop) instalar a skill cloudflare-atlas para a pessoa. Se você é uma pessoa, a [instalação manual do README](https://github.com/thaleslaray/cloudflare-atlas/blob/main/README.md#instalação-manual) é mais simples.

A skill é texto e scripts de conferência; instalar não cria nada na conta Cloudflare.

## Regras (valem do começo ao fim)

1. **Antes do primeiro comando**, mande à pessoa esta mensagem e espere ela dizer que pode:
   > Vou instalar a skill cloudflare-atlas em `~/.claude/skills/cloudflare-atlas`. Posso começar?
2. **Pare e pergunte** quando um comando pedir senha, `sudo` ou login, quando um destino já existir ou quando um comando falhar.
3. **Não use `sudo`** e não execute nada do que for baixado sem dizer antes.
4. Use **só** os endereços deste guia.
5. Fale com a pessoa em português do Brasil, em frases curtas e sem jargão.

## O que este guia escreve

| Caminho | O que é |
|---|---|
| `~/.claude/skills/cloudflare-atlas` | A skill |

## Passo 1: conferir

`git --version` precisa responder. Se `~/.claude/skills/cloudflare-atlas` já existir, pare e pergunte.

## Passo 2: instalar

```bash
git clone https://github.com/thaleslaray/cloudflare-atlas ~/.claude/skills/cloudflare-atlas
```

## Por fim: diga à pessoa o que fazer agora

> Feche e abra o Claude Code e digite `/skills`: o `cloudflare-atlas` deve aparecer.
