# Portfólio

Site de portfólio pessoal de Andrey, em página única, com seções de apresentação, sobre, habilidades, projetos, trajetória e contato. O conteúdo está disponível em português e em inglês (com seletor de idioma) e a interface usa animações e cenas 3D.

## Seções

Os itens de navegação são `hero`, `sobre`, `skills`, `projetos`, `trajetoria` e `contato` (`src/shared/config/navigation.ts`):

- **Hero** com retrato e elementos visuais animados
- **Sobre**, **Skills** e **Trajetória** (linha do tempo)
- **Projetos** em carrossel, com cartões e modal de detalhes (dados em `src/infrastructure/repositories/data/`)
- **Contato** com links e formulário que envia mensagens pelo [EmailJS](https://www.emailjs.com/)

## Tecnologias

- [React](https://react.dev/) 18, TypeScript e [Vite](https://vite.dev/) 5
- [Tailwind CSS](https://tailwindcss.com/) 3
- [Framer Motion](https://www.framer.com/motion/) para animações
- [Three.js](https://threejs.org/) com `@react-three/fiber`, `drei` e `postprocessing` para elementos 3D
- `@emailjs/browser` (formulário de contato) e fontes `@fontsource` (Cormorant Garamond, JetBrains Mono e Manrope)
- ESLint com `typescript-eslint`

## Como executar

```bash
npm install
npm run dev
```

| Comando | Descrição |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Checagem de tipos (`tsc -b`) e build de produção |
| `npm run lint` | ESLint |
| `npm run preview` | Pré-visualização do build |

### Variáveis de ambiente

O formulário de contato precisa de credenciais do EmailJS. Copie `.env.example` para `.env` e preencha:

| Variável | Descrição |
|---|---|
| `VITE_EMAILJS_SERVICE_ID` | ID do serviço no EmailJS |
| `VITE_EMAILJS_TEMPLATE_ID` | ID do template |
| `VITE_EMAILJS_PUBLIC_KEY` | Chave pública |

Sem elas, o envio do formulário não é configurado (`isEmailjsConfigured()` retorna falso).

## Arquitetura

O código em `src/` segue uma divisão em camadas:

```text
src/
├── domain/          # Entidades (Profile, Project, Skill, TimelineEntry) e contratos de repositório
├── application/     # Casos de uso e hooks (useProfile, useProjects, useSkills, useTimeline, useContactForm)
├── infrastructure/  # Implementação dos repositórios e dados do portfólio
├── presentation/    # Páginas, layout e componentes (hero, about, skills, projects, timeline, contact, effects)
└── shared/          # Configuração, i18n (pt/en), tema, hooks e utilitários
```

Os dados vêm de arquivos locais (`*.data.ts`); não há backend próprio.
