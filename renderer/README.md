# Interface React

O módulo `renderer` contém a interface do Gestor de Dívidas, construída com React, TypeScript e Vite.

## Configuração

Na pasta `renderer`, copie `.env.example` para `.env` e informe a URL do projeto Supabase de desenvolvimento e sua chave pública (`anon`).

```bash
cp .env.example .env
npm ci
npm run dev
```

Não use chaves `service_role` no front-end.

## Comandos

| Comando | Finalidade |
| --- | --- |
| `npm run dev` | Iniciar o Vite |
| `npm run build` | Compilar TypeScript e gerar o build |
| `npm run lint` | Verificar o código |
| `npm run preview` | Visualizar o build local |

Os recursos visuais da interface ficam em `public/branding/` e `public/images/`. Os ícones do instalador ficam em `../resources/icons/`.

Voltar ao [README principal](../README.md).
