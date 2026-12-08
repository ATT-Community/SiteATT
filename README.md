# ATT - Async Task Terminal

Site estático da comunidade ATT (código livre, tema preto e verde).

Não há dependências nem build: é um único arquivo `index.html`.

## Testar localmente

```bash
cd /home/alll/Projects/ATTsite
python3 -m http.server 8000
```

Depois abra http://localhost:8000.

## Deploy na Vercel

Opção 1 — pelo painel:

1. Suba esta pasta para um repositório no GitHub.
2. Em vercel.com, clique em **Add New > Project** e importe o repositório.
3. Em **Framework Preset**, escolha **Other**. Não há comando de build nem pasta de saída.
4. Clique em **Deploy**.

Opção 2 — pela CLI:

```bash
npm i -g vercel
cd /home/alll/Projects/ATTsite
vercel
```

Para publicar em produção depois: `vercel --prod`.
