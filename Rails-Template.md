   # Rails Template Wiki
   Bem-vindo à documentação oficial do Rails Template. Este Wiki serve como fonte central de documentação para desenvolvedores.

   ## Navegação Rápida
   - [Guia de Início Rápido](./quick-start)
   - [Arquitetura](./architecture)
   - [Guia de Desenvolvimento](./development-guide)
   - [Troubleshooting](./troubleshooting)

   # Arquitetura do Projeto

   ## Stack Principal
   - Ruby on Rails (Backend/Full-stack)
   - Inertia.js (Ponte Rails-React)
   - React (Frontend)
   - Vite (Build Tool)
   - PostgreSQL (Database)

   ## Diagrama de Arquitetura
   [Inserir diagrama mostrando o fluxo: Rails -> Inertia -> React]

   ## Fluxo de Dados
   1. Request HTTP chega ao Rails
   2. Controller processa e prepara dados
   3. Inertia.js renderiza componente React
   4. React atualiza a UI

   # Padrões e Convenções

   ## Ruby/Rails
   - Seguimos o Ruby Style Guide
   - Usamos RuboCop para linting
   - Convenções de nome: snake_case

   ## React
   - Componentes funcionais com hooks
   - Styled com Tailwind
   - Padrão de organização:
     ```jsx
     /components
       /ui          # Componentes base
       /layouts     # Layouts reutilizáveis
       /features    # Componentes específicos
     ```

   ## Variants do Tailwind
   - Como criar novas variants
   - Boas práticas de cores
   - Sistema de design tokens

   # Guia de Desenvolvimento

   ## Setup do Ambiente
   - Instalação detalhada
   - Configuração do IDE
   - Extensions recomendadas

   ## Workflows Comuns
   1. Criando novo recurso
   2. Adicionando nova rota
   3. Implementando autenticação
   4. Trabalhando com temas

   ## Debugging
   - Rails debugging
   - React DevTools
   - Vite HMR

   # Biblioteca de Componentes

   ## UI Base
   - Buttons
   - Forms
   - Cards
   - Modals

   ## Layouts
   - Dashboard
   - Auth Pages
   - Landing Pages

   ## Temas
   - Light/Dark
   - Customização
   - Variants

   # API e Integração

   ## Inertia.js
   - Conceitos básicos
   - Shared data
   - Form handling
   - File uploads

   ## Controllers
   - Padrões de resposta
   - Handling errors
   - Autenticação

   # Deploy e CI/CD

   ## Ambientes
   - Development
   - Staging
   - Production

   ## Pipeline
   - GitHub Actions
   - Testes automatizados
   - Deploy automático

   # Troubleshooting

   ## Problemas Comuns
   1. Vite não compilando
   2. Inertia não renderizando
   3. Variants não aplicando
   4. HMR não funcionando

   ## Performance
   - Otimização de assets
   - Caching
   - N+1 queries
