## PetDev

Este projeto é um aplicativo Next.js chamado **PetDev**, que foi inicializado com [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app). O objetivo do PetDev é fornecer uma plataforma interativa para amantes de animais, apresentando informações e serviços relacionados a pets.

## Estrutura do Projeto

O projeto possui a seguinte estrutura:

- **`src/app`**: Contém os componentes principais da aplicação.
  - **`_components`**: Componentes reutilizáveis, incluindo:
    - `about.tsx`: Seção sobre o projeto.
    - `footer.tsx`: Rodapé da página.
    - `hero.tsx`: Seção principal de destaque.
    - `services.tsx`: Serviços oferecidos.
    - `testimonials.tsx`: Depoimentos de usuários.
- **`public`**: Imagens e outros recursos estáticos.
- **`lib`**: Funções utilitárias e bibliotecas auxiliares.

## Começando

Primeiro, execute o servidor de desenvolvimento:

```bash
npm run dev
# ou
yarn dev
# ou
pnpm dev
# ou
bun dev
```

Abra [http://localhost:3000](http://localhost:3000) no seu navegador para ver o resultado.
