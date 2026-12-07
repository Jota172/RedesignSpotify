# Spotify — redesign com CDs

Conceito de redesign da tela inicial do Spotify: mantém o layout padrão do app e traz
o estilo dos CDs do site de filmes da A24 (a24.raviklaassens.com) — capas com o disco
saindo da capinha, disco girando no painel "Tocando agora" e no player.

Projeto acadêmico, sem fins comerciais. As capas são recortes de um print do app.

## Estrutura

```
index.html   página inteira (HTML, CSS e JS juntos)
covers/      capas usadas na tela
```

Não precisa de build: é um site estático.

## Interações

- Clique num card de "Suas músicas estão com saudade" para tirar o CD da capa (clique de novo para guardar).
- Passe o mouse num card para o CD deslizar um pouco.
- O botão de play/pause no player liga e desliga o giro dos discos.

## Publicar no Render

1. Suba esta pasta para um repositório no GitHub.
2. No Render: **New → Static Site** → conecte o repositório.
3. Preencha:
   - **Build Command:** deixe em branco
   - **Publish Directory:** `.` (ou o nome da pasta, se o site estiver dentro de uma subpasta do repositório)
4. **Create Static Site**. O link fica no formato `https://<nome>.onrender.com`.
