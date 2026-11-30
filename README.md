# Áura by LN

Site do estúdio Áura by LN. Reúne o catálogo de serviços, as informações do curso e os canais de agendamento e contato.

**[Visitar o site](https://aurabyln.com.br)**

## O que o projeto mostra

- Catálogo com páginas de serviços e galeria editorial.
- Agendamento que encaminha a mensagem para o WhatsApp do estúdio.
- Interface responsiva em React e TypeScript, com Vite, GSAP e Three.js.

## Executar localmente

Use Node.js 24, a mesma versão da CI. O site é estático e a execução local dispensa credenciais privadas.

```bash
npx --yes bun@1.4.4 install --frozen-lockfile
npm run dev
```

Abra [localhost:3000](http://localhost:3000).

```bash
npm run lint
npm test
npm run build
```

O build gera `dist/`. Consulte o [guia da prévia no GitHub Pages](PAGES-PREVIEW.md) para executar sob o caminho base da publicação de homologação.
