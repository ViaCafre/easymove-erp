# Guia de Deploy - EasyMove ERP

Este documento descreve como fazer o deploy do EasyMove ERP na plataforma Vercel.

## Pré-requisitos

- Conta na [Vercel](https://vercel.com) (gratuita)
- [Node.js](https://nodejs.org) instalado (v18 ou superior)
- [Git](https://git-scm.com) instalado (opcional, para deploy via GitHub)

## Método 1: Deploy via Vercel CLI (Recomendado)

### 1. Instalar Vercel CLI

```bash
npm install -g vercel
```

### 2. Fazer Login

```bash
vercel login
```

Siga as instruções para autenticar via email ou GitHub.

### 3. Deploy de Preview (Teste)

No diretório do projeto, execute:

```bash
vercel
```

A CLI irá:
- Detectar automaticamente as configurações do Vite
- Fazer upload do código
- Executar o build
- Fornecer uma URL de preview (ex: `https://easymove-erp-abc123.vercel.app`)

### 4. Deploy para Produção

Após testar o preview e confirmar que está tudo funcionando:

```bash
vercel --prod
```

Isso irá fazer o deploy para o domínio de produção.

## Método 2: Deploy via GitHub

### 1. Criar Repositório no GitHub

Se ainda não tiver, crie um repositório no GitHub e faça push do código:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/seu-usuario/easymove-erp.git
git push -u origin main
```

### 2. Importar no Vercel

1. Acesse [vercel.com/new](https://vercel.com/new)
2. Clique em "Import Git Repository"
3. Selecione seu repositório do GitHub
4. A Vercel detectará automaticamente que é um projeto Vite
5. Clique em "Deploy"

**Vantagem:** Cada push para o branch `main` fará deploy automático para produção, e cada pull request criará um preview deployment.

## Configurações Importantes

### Build Settings

As configurações já estão definidas no `vercel.json`:
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- **Install Command:** `npm install`

### Domínio Customizado (Opcional)

1. Acesse o dashboard do projeto na Vercel
2. Vá em **Settings** → **Domains**
3. Adicione seu domínio customizado
4. Configure os DNS conforme instruções da Vercel

## Comandos Úteis

### Ver logs do último deploy
```bash
vercel logs
```

### Listar todos os deployments
```bash
vercel ls
```

### Remover um deployment
```bash
vercel rm [deployment-url]
```

### Fazer rollback para deployment anterior
No dashboard da Vercel:
1. Vá em **Deployments**
2. Encontre o deployment anterior que funcionava
3. Clique nos três pontos → **Promote to Production**

## Troubleshooting

### Build falha com erro de memória
Adicione no `vercel.json`:
```json
{
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "maxLambdaSize": "50mb"
      }
    }
  ]
}
```

### Rotas retornam 404
Verifique se o `vercel.json` contém a configuração de rewrites para SPA (já incluída no arquivo).

### Assets não carregam
Verifique se o `vite.config.ts` está configurado corretamente e se o build está gerando os arquivos no diretório `dist`.

### Performance lenta
- Verifique a região configurada no `vercel.json` (atualmente `gru1` - São Paulo)
- Considere usar Edge Functions se necessário
- Otimize imagens e assets

## Monitoramento

Após o deploy, você pode monitorar:
- **Analytics:** Dashboard da Vercel mostra pageviews e performance
- **Speed Insights:** Métricas de Core Web Vitals
- **Logs:** Logs em tempo real de requisições e erros

## Recursos Adicionais

- [Documentação Vercel](https://vercel.com/docs)
- [Vite + Vercel Guide](https://vercel.com/docs/frameworks/vite)
- [Vercel CLI Reference](https://vercel.com/docs/cli)
