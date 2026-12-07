# Gestor de Dívidas

Aplicativo desktop desenvolvido para o Comercial Fagundes, voltado ao controle de vendas a prazo. Permite cadastrar clientes, registrar vendas e pagamentos e consultar o extrato de cada cliente.

**Tecnologias:** Electron, React, TypeScript, Vite e Supabase.

## Funcionalidades

- Acesso de operadores com sessão autenticada.
- Painel de acompanhamento e cadastro de clientes.
- Registro de movimentações e consulta do saldo e do extrato.
- Lixeira e administração de operadores, com rotas restritas por perfil.

## Executar localmente

Instale Node.js e npm. Na raiz do projeto:

```bash
npm ci
npm --prefix renderer ci
```

Configure o Supabase conforme o [guia do front-end](renderer/README.md), usando um ambiente de desenvolvimento. Em macOS ou Linux, execute:

```bash
npm run dev
```

O script de desenvolvimento do Electron utiliza comandos de shell Unix. No Windows, use um ambiente de shell compatível ou adapte a execução local.

## Verificações e empacotamento

```bash
npm run check
npm run dist:win
```

Também existem scripts para empacotar o aplicativo para macOS e Linux. Consulte [package.json](package.json) para os comandos e as configurações de cada plataforma.

## Organização

- [`electron/`](electron): processo principal e comunicação com a interface.
- [`renderer/`](renderer): interface React, rotas e acesso ao Supabase.
- [`resources/`](resources): recursos de empacotamento.

Desenvolvido por Gabriel França.
