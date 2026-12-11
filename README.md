# Site Pessoal / Cartão de Visita – Trabalho 3 (T3)

Site pessoal feito com HTML e CSS puro, publicado no GitHub Pages.

## 1. Personalizar
Em `index.html`, troque:
- `SEU-USUARIO` pelo seu usuário do GitHub
- `seuemail@exemplo.com` pelo seu e-mail

## 2. Publicar no GitHub Pages
1. No GitHub, crie um repositório **público** chamado exatamente `SEU-USUARIO.github.io`.
2. Envie os arquivos desta pasta (pelo site, em "Add file > Upload files", ou pelo terminal):
   ```bash
   git init
   git add .
   git commit -m "Site pessoal"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/SEU-USUARIO.github.io.git
   git push -u origin main
   ```
3. Em **Settings > Pages**, confira se a fonte é a branch `main`, pasta `/ (root)`.
4. Após alguns minutos o site estará em **https://SEU-USUARIO.github.io**. Esse é o link a entregar.
