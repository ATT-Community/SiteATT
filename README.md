<div align="center">

# `>_` ATT — Async Task Terminal

**Site oficial da ATT, uma comunidade open source focada em ajudar a todos.**

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-00ff41?style=flat-square)](LICENSE)
[![Site](https://img.shields.io/badge/site-attcommunity.xyz-00ff41?style=flat-square)](https://attcommunity.xyz)
[![GitHub](https://img.shields.io/badge/GitHub-ATT--Community-00ff41?style=flat-square&logo=github)](https://github.com/ATT-Community)
[![Fluxer](https://img.shields.io/badge/Fluxer-entrar-00ff41?style=flat-square)](https://attcommunity.xyz/#entrar)
[![Git](https://img.shields.io/badge/Git-git.attcommunity.xyz-00ff41?style=flat-square&logo=forgejo)](https://git.attcommunity.xyz)
[![PRs bem-vindos](https://img.shields.io/badge/PRs-bem--vindos-00ff41?style=flat-square)](#-como-contribuir)

[Site](https://attcommunity.xyz) · [Organização no GitHub](https://github.com/ATT-Community) · [Nosso Git](https://git.attcommunity.xyz) · [Servidor no Fluxer](https://attcommunity.xyz/#entrar)

</div>

---

## 📖 Sobre

A **ATT (Async Task Terminal)** é uma comunidade de código livre onde qualquer pessoa pode
perguntar, aprender e contribuir no seu ritmo. Este repositório guarda o site da comunidade,
publicado em **[attcommunity.xyz](https://attcommunity.xyz)**.

O site é propositalmente simples:

- 🟢 **Um único arquivo** — `index.html` com HTML e CSS embutidos.
- ⚡ **Zero dependências** — sem framework, sem `npm install`, sem etapa de build.
- 🖥️ **Tema de terminal** — preto e verde, fonte monoespaçada.
- 🔒 **Estático e seguro** — sem formulários, sem rastreadores, sem chamadas de rede externas.
- 📱 **Responsivo** — funciona no celular e no desktop.

## 🗂️ Estrutura

```
SiteATT/
├── index.html   # o site inteiro (HTML + CSS)
├── README.md    # este arquivo
└── LICENSE      # licença MIT
```

## 🚀 Rodando localmente

Você só precisa de um navegador. Para servir via HTTP (recomendado), use qualquer servidor estático:

```bash
git clone https://github.com/ATT-Community/SiteATT.git
cd SiteATT

# opção 1: Python
python3 -m http.server 8000

# opção 2: Node
npx serve .
```

Depois abra <http://localhost:8000>.

## 🤝 Como contribuir

Contribuições são muito bem-vindas — de um erro de digitação a uma seção nova.

1. Faça um **fork** do repositório.
2. Crie uma branch: `git checkout -b minha-melhoria`
3. Edite o `index.html` e confira o resultado no navegador.
4. Faça commit: `git commit -m "descreva a mudança"`
5. Envie: `git push origin minha-melhoria`
6. Abra um **Pull Request** explicando o que mudou e por quê (prints ajudam!).

### Diretrizes

- Mantenha o site **sem dependências externas** (nada de CDN, fontes remotas ou scripts de terceiros) —
  a política de segurança (CSP) do servidor bloqueia recursos de outros domínios.
- Preserve a identidade visual: use as variáveis CSS de `:root` (`--green`, `--bg`, `--text`…).
- Teste em uma tela pequena (DevTools → modo responsivo) antes de abrir o PR.
- Escreva o conteúdo em **português**, com linguagem acolhedora.

Tem uma ideia maior ou ficou com dúvida? Abra uma [issue](https://github.com/ATT-Community/SiteATT/issues)
ou chame a gente no [Fluxer](https://attcommunity.xyz/#entrar).

## 🌐 Deploy

O site de produção é servido por **nginx** como arquivo estático, com HTTPS (Let's Encrypt),
cabeçalhos de segurança (CSP, HSTS, `X-Frame-Options`) e apenas os métodos `GET`/`HEAD` permitidos.

Por ser um único HTML, ele também roda em qualquer hospedagem estática
(GitHub Pages, Vercel, Netlify, Cloudflare Pages…) sem configuração extra.

## 🔐 Segurança

Encontrou uma vulnerabilidade no site ou na infraestrutura? **Não abra uma issue pública.**
Fale com a equipe em privado pelo [Fluxer](https://attcommunity.xyz/#entrar) ou use o
[relato privado de vulnerabilidades](https://github.com/ATT-Community/SiteATT/security/advisories/new) do GitHub.

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [`LICENSE`](LICENSE) para o texto completo.

<div align="center">

Feito com 💚 pela comunidade **[ATT](https://github.com/ATT-Community)**

</div>
