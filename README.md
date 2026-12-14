# TATI FIT — PWA

Aplicativo pessoal de agenda, fichas A/B/C, histórico e backup local.

## Arquivos
- `index.html`: interface e lógica do aplicativo.
- `sw.js`: cache offline e atualização por versão.
- `manifest.webmanifest`: configuração instalável.
- `icon-192.png` e `icon-512.png`: ícones.

## Publicação no GitHub Pages
1. Crie um repositório chamado `tati-fit` no GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Abra Settings → Pages.
4. Em Build and deployment, escolha Deploy from a branch.
5. Selecione `main` e `/ (root)` e salve.
6. Aguarde a publicação e abra o endereço HTTPS indicado pelo GitHub Pages.
7. No celular, abra o endereço no navegador e escolha Adicionar à tela inicial/Instalar.

## Dados
Os registros ficam no IndexedDB do navegador/dispositivo. Faça backups JSON regularmente. Não limpe os dados do site sem exportar backup antes. A importação mescla registros por ID e ignora IDs já existentes.

## Atualizações
Ao publicar nova versão, incremente `VERSION` em `sw.js` e também a constante `VERSION` no `index.html`. O botão de verificação consulta o Service Worker. A ativação da nova versão é feita pelo navegador e a aplicação recarrega quando o novo worker assume o controle.

## Observações de validação
- Vídeos são links de busca do YouTube, não vídeos incorporados nem curadoria clínica.
- A rotina e as séries são uma base editável; valide execução e volume com o profissional que acompanha seus treinos.
- Testar instalação, modo offline e restauração em Android/iOS após a publicação HTTPS.
