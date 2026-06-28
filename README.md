# RUAH Society — Lista de Espera AVNS

Landing page de lista de espera para o curso **A Versão que Não é Sua (AVNS)**.

## Tecnologias

- HTML/CSS/JS puro — sem framework, sem dependências
- [Supabase](https://supabase.com) — banco de dados para captura de leads
- [Netlify](https://netlify.com) — hospedagem com deploy automático via GitHub

## Estrutura

```
/
├── index.html       # Landing page completa
├── netlify.toml     # Configuração de deploy e headers de segurança
└── .gitignore
```

## Deploy

Todo push para a branch `main` dispara um deploy automático no Netlify.

URL de produção: `https://ruah-avns-waitlist.netlify.app`

## Supabase

Os dados da lista de espera são salvos na tabela `waitlist` do projeto Supabase.
Campos: `nome`, `email`, `instagram` (opcional), `criado_em`.
