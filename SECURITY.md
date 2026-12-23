# Segurança

## Como avisar de uma falha

**Não abra issue pública.** Use o botão **Report a vulnerability**, na aba [Security](https://github.com/thaleslaray/cloudflare-atlas/security) deste repositório. A mensagem chega só para o mantenedor.

Diga o que acontece, como reproduzir e qual commit você usa. **Nunca mande senha, chave ou dado de outra pessoa.**

## O que conta como falha

- Um script da skill rodar comando, apagar arquivo ou mandar dado para fora a partir do conteúdo de uma página baixada.
- Uma instrução escondida em arquivo de referência que mande o agente agir sem você pedir.

## O que não conta

- Informação desatualizada sobre um produto da Cloudflare: isso é erro comum, abra uma issue.
- Falha nos produtos da Cloudflare: avise a própria Cloudflare.

## Versões cobertas

Só a `main` mais recente.
