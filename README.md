# JCN — Certificados (GitHub Pages)

Aplicativo web (uma página) para gerar certificado de qualidade, peritagem e análise técnica de válvulas, com bases de ferramentas e materiais, lote, rascunhos e (opcional) backup no Google Drive.

## Publicar no GitHub Pages (passo a passo)
1. Crie uma conta em https://github.com e clique em **New repository**. Nome sugerido: `jcn`. Marque **Public** (GitHub Pages grátis exige repositório público) e crie.
2. Na página do repositório: **Add file > Upload files**. Arraste TODOS os arquivos desta pasta (index.html, config.js, sw.js, manifest.webmanifest, os 5 arquivos .png, 404.html, robots.txt, README.md) e clique **Commit changes**.
   - O arquivo `.nojekyll` é opcional; se não aparecer no seu seletor de arquivos, ignore.
3. Vá em **Settings > Pages**. Em **Build and deployment > Source**, escolha **Deploy from a branch**; em Branch, `main` e pasta `/ (root)`; clique **Save**.
4. Espere 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/jcn/` (aparece no topo da página Settings > Pages).
5. Abra o endereço no celular: já funciona sem Google (botão "Continuar sem Google"). Para o ícone na tela inicial: menu do navegador > **Adicionar à tela inicial / Instalar app**.

## Ligar o Google Drive (opcional)
1. https://console.cloud.google.com (conta qualidade.jcn@gmail.com): crie o projeto "JCN" e ative a **Google Drive API**.
2. **Tela de permissão OAuth**: tipo Externo, nome "JCN", e-mail de suporte; em **Usuários de teste** adicione qualidade.jcn@gmail.com; escopos `drive.file` e `userinfo.email`.
3. **Credenciais > Criar credenciais > ID do cliente OAuth > Aplicativo da Web**. Em **Origens JavaScript autorizadas** coloque só o domínio, **sem o /jcn**: `https://SEU-USUARIO.github.io`. Copie o ID gerado.
4. No GitHub, abra `config.js`, clique no lápis (editar), cole o ID em `const GCLIENT='...';` e faça **Commit changes**.
5. Recarregue o app: "Entrar com Google". Os PDFs vão para a pasta "JCN Certificados" do Drive e o backup `BACKUP_JCN.json` é atualizado sozinho.

## Atualizar o app depois
Envie os arquivos novos (Add file > Upload files, com o mesmo nome; o GitHub substitui). Se o celular continuar mostrando a versão antiga, feche e abra o app duas vezes.

## Avisos
- O endereço do GitHub Pages é público: qualquer pessoa com o link abre a tela do app, mas não vê seus dados (ficam no aparelho de cada um e no Drive da conta autorizada). O ID do cliente Google não é segredo.
- Não coloque senhas nem chaves secretas neste repositório.
- Dados do navegador: use "Exportar backup" (aba PDF) de vez em quando.
