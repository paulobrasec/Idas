# Tod (PWA)

Controle pessoal das idas presenciais ao trabalho: registrar o dia, calendário,
meta mensal, exportar/importar CSV. Os dados ficam só no aparelho
(`localStorage` do navegador) — nada é enviado para servidor nenhum.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `Tod`).
   - No plano gratuito, o GitHub Pages exige repositório **público**.
     Isso expõe só o código do app — seus registros ficam no seu iPhone,
     não vão para o repositório.
2. Envie **o conteúdo desta pasta** para a raiz do repositório
   (`index.html`, `manifest.json`, `sw.js` e os ícones na raiz, sem pasta no meio).
   Pelo site: "Add file" → "Upload files" → arraste os arquivos → "Commit changes".
3. No repositório: **Settings → Pages → Build and deployment**:
   Source = "Deploy from a branch", Branch = `main`, pasta = `/ (root)`. Salve.
4. Aguarde 1–2 minutos. O endereço fica:
   `https://SEU-USUARIO.github.io/Tod/`

## Instalar no iPhone

1. Abra o endereço acima no **Safari** (precisa ser o Safari).
2. Toque em **Compartilhar** → **Adicionar à Tela de Início** → **Adicionar**.
3. Pronto: abre como app, em tela cheia e funciona offline.

## Backup

De vez em quando, em **Calendário → Salvar arquivo CSV** (ou "Copiar dados"),
guarde uma cópia. Para restaurar, cole as linhas em
**Ajustes → Importar idas**. Se você apagar os dados do Safari ou trocar de
aparelho, é esse CSV que traz tudo de volta.

## Atualizar o app depois

Edite os arquivos, suba de novo para o repositório e, se mudar o `index.html`,
troque a versão do cache no topo do `sw.js` (`idas-ao-trabalho-v1` → `-v2`)
para o iPhone baixar a versão nova.

## Backup automático (GitHub)

Cada pessoa tem seu próprio repositório **privado** de backup na mesma conta
(ex.: `Tod-backup` e `Tod-backup-2`), com um `backup.json` dentro. O app
envia o backup sozinho a cada mudança e mostra o status em
**Ajustes → Dados → Backup automático**.

Para configurar, para cada pessoa:

1. Crie o repositório privado de backup (pode nascer vazio ou com README).
2. No GitHub: foto do perfil → **Settings → Developer settings →
   Personal access tokens → Fine-grained tokens → Generate new token**.
   - Repository access: **Only select repositories** → só o repo de backup
     daquela pessoa.
   - Permissions → Repository permissions → **Contents: Read and write**.
     Nada além disso.
   - Expiration: o maior prazo que fizer sentido (o app avisa antes de expirar).
3. No iPhone da pessoa, em **Ajustes → Dados → Backup automático**, preencha
   usuário, repositório e cole o token. Toque em **Salvar e testar**.

Um token para cada repositório: o token no aparelho de uma pessoa não acessa
o backup da outra. Para restaurar num aparelho novo, configure o mesmo
repositório/token e toque em **Restaurar**.
