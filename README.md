# RoboTennis (Mobile Landscape)

Este pacote está pronto para publicação no **GitHub Pages** (ou Netlify/Vercel).

## Estrutura
- `index.html` (jogo)
- `.nojekyll` (evita que o Pages ignore pastas com nome iniciando por `_`)

Pastas locais referenciadas pelo HTML:
- (nenhuma pasta local referenciada; assets embutidos ou via CDN)

> Se você adicionar sons/imagens próprios, crie pastas como `./sounds/`, `./images/` e referencie com **caminhos relativos**.

## Publicar no GitHub Pages
1. Crie um repositório público no GitHub, ex.: `robo-tennis`.
2. Faça upload destes arquivos (coloque `index.html` na **raiz** do repositório).
3. Vá em **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main` (ou `master`) e **/root**
4. Abra a URL gerada: `https://SEU_USUARIO.github.io/robo-tennis/`

## Alternativas de deploy
- **Netlify**: arraste a pasta para o painel. Gera URL instantânea com HTTPS.
- **Vercel** (CLI):
  ```bash
  vercel
  vercel --prod
  ```

## iPhone (Safari)
- Use em **modo paisagem**. Há **joystick** no lado esquerdo e **botões de golpe** no lado direito.
- O jogo bloqueia zoom/scroll acidentais e pede para girar o aparelho se estiver em retrato.

Bom jogo! 🎾
