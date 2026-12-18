# Arca Forte — Landing Page

Landing page da **Arca Forte**, clínica veterinária e pet shop em Águas Lindas de Goiás: apresentação dos serviços (consultas, vacinação, atendimento preventivo), diferenciais da clínica e chamada para contato/agendamento.

**Demo:** https://matheuscarvalhofarias.github.io/arca-forte/

![Arca Forte](docs/screenshot.png)

## Stack

- HTML semântico (`index.html`)
- [Tailwind CSS 3](https://tailwindcss.com/) para a estilização
- [Vite 6](https://vite.dev/) como servidor de desenvolvimento e build
- JavaScript puro em `src/main.js`
- Fontes DM Sans, Nunito e Plus Jakarta Sans (Google Fonts)
- Imagens otimizadas em WebP em `assets/`

## Como rodar

```bash
npm install
npm run dev
```

Isso sobe o Vite com hot reload. Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

Também dá para servir a pasta direto, sem build, com o servidor estático incluso:

```bash
npm start   # node serve.js
```

Para recompilar o CSS do Tailwind manualmente:

```bash
npm run build:css
```

## Estrutura

```
index.html          # página única da landing
src/main.js         # interações da página
src/style.css       # estilos próprios
src/tailwind-input.css / tailwind.min.css
tailwind.config.js  # configuração do Tailwind
assets/             # fotos e logo (WebP + originais)
serve.js            # servidor estático simples (Node)
```
