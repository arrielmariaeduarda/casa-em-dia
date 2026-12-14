# Casa em dia

Planner de tarefas da casa. Site estático (GitHub Pages) com dados no Firebase (Firestore). Sem login: a família compartilha um código.

## 1. Firebase (gratuito, plano Spark)
1. Em https://console.firebase.google.com crie um projeto.
2. Engrenagem > Configurações do projeto > Seus apps > Web (</>). Registre o app e copie o objeto de configuração para `firebase-config.js`.
3. Build > Firestore Database > Criar banco (modo produção, região southamerica-east1).
4. Firestore > Regras: cole o conteúdo de `firestore.rules` e publique.

A chave em `firebase-config.js` é pública por desenho. Os dados ficam em `familias/{codigo}`; o código (24 caracteres aleatórios) é a senha da família. Quem não o conhece não acessa os dados. Quem o tiver acessa e edita tudo.

## Uso
No primeiro acesso, toque em "Criar código novo". Depois, "Copiar link da família" e envie para os familiares: o link já entra com o código.

## 2. GitHub Pages
1. Crie o repositório `casa-em-dia` e envie estes arquivos.
2. Settings > Pages > Source: branch `main`, pasta `/ (root)`.
3. O endereço será `https://SEU-USUARIO.github.io/casa-em-dia/`.

## Arquivos do app
`index.html`, `firebase-config.js`, `firestore.rules`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
Todos devem ficar na raiz do repositório. Os últimos cinco permitem instalar o app no celular.
