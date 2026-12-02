<div align="center">

<img src="docs/logo.jpg" alt="Logo Poupa Pig" width="200">

# 🐷 Poupa Pig

**Uma pausa entre ver o produto e comprar o produto.**

![PHP](https://img.shields.io/badge/PHP_8-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

</div>

## Sobre o projeto

O Poupa Pig é um sistema web responsivo que ajuda o usuário a registrar decisões de compra, aplicar um período de "quarentena" antes de decidir, e visualizar o impacto financeiro dessas decisões ao longo do tempo.

## Problema que resolve

Muitas pessoas fazem compras por impulso, especialmente online, sem dar tempo pra avaliar se realmente precisam do item. Esse padrão de consumo gera gasto desnecessário e arrependimento posterior, mas falta uma ferramenta simples que force uma pausa entre "ver o produto" e "comprar o produto". Diferente de apps de finanças tradicionais (que registram gastos já feitos), o Poupa Pig intervém *antes* da compra acontecer.

## Público-alvo

Pessoas que querem controlar melhor o próprio consumo por impulso — sem perfil técnico específico. Sistema pensado para uso pessoal via navegador (desktop ou celular).

## Como funciona

Cadastre o que deu vontade de comprar, espere a quarentena e decida. Cada desistência enche o
porquinho com o dinheiro que você não gastou.

<p align="center">
  <img src="docs/readme/demo.gif" alt="Cadastro de um item, que depois é marcado como Desisti no Dashboard e enche o porquinho" width="860">
</p>

## Funcionalidades

- Cadastro e login de usuário (autenticação via banco, senha com hash)
- Itens: criar, editar e remover (nome, preço, link/imagem, categoria, prazo de quarentena)
- Categorias personalizadas por usuário
- Decisão do item: comprei ou desisti; o item sem decisão fica como "ainda pensando"
- Dashboard mensal com o porquinho da economia e o resumo das decisões
- Reviews de produtos
- Configurações: nome, senha, foto, cor principal e exclusão de conta
- Front-end responsivo

### Telas

<table>
  <tr>
    <td width="50%"><img src="docs/readme/landing.jpg" alt="Landing page"><p align="center">Landing page</p></td>
    <td width="50%"><img src="docs/readme/dashboard.jpg" alt="Dashboard com o porquinho do mês"><p align="center">Dashboard</p></td>
  </tr>
  <tr>
    <td><img src="docs/readme/novo-item.jpg" alt="Drawer de novo item sobre a lista de itens"><p align="center">Novo item</p></td>
    <td><img src="docs/readme/resumo-do-mes.jpg" alt="Resumo do mês com o porquinho mês a mês"><p align="center">Resumo do mês</p></td>
  </tr>
  <tr>
    <td><img src="docs/readme/categorias.jpg" alt="Lista de categorias com os cards de resumo"><p align="center">Categorias</p></td>
    <td><img src="docs/readme/reviews.jpg" alt="Página de reviews de um produto"><p align="center">Reviews do produto</p></td>
  </tr>
</table>

### Do seu jeito

Em **Configurações › Aparência**, cada pessoa escolhe a cor principal do sistema.

<p align="center">
  <img src="docs/readme/cores.gif" alt="Troca da cor principal em Configurações" width="720">
</p>

## A fazer

- Recuperação de senha por e-mail (as telas existem, falta o backend)
- Sair da conta (logout)

## Fora do escopo

- Extensão do prazo da quarentena
- Lembrete do motivo ao vencer a quarentena
- Ranking de categorias e evolução semanal no dashboard
- Simulador de "e se tivesse comprado tudo"
- Preço de referência via API do Mercado Livre
- Exportação do histórico em PDF/CSV

## Arquitetura

Aplicação web monolítica em **PHP puro**, sem framework. O PHP monta o HTML no servidor e cada
ação do usuário é um formulário enviado a um controller, que volta para a tela com uma
mensagem de sucesso ou de erro.

```mermaid
flowchart LR
    U([Usuário]) --> P[Página<br/>frontend/pages]
    P -- formulário POST --> C[Controller<br/>backend/controllers]
    C --> S[Service<br/>backend/services]
    S --> M[Model<br/>backend/models]
    M -- PDO --> DB[(MySQL)]
    C -- redireciona com<br/>mensagem na sessão --> P
```

| Camada     | Pasta                  | Responsabilidade                                                    |
| ---------- | ---------------------- | ------------------------------------------------------------------- |
| Página     | `frontend/pages/`      | Exige login, busca os dados e monta a tela com os componentes       |
| Componente | `frontend/components/` | Pedaços reutilizáveis da interface (tabela, drawer, modal, filtros) |
| Controller | `backend/controllers/` | Recebe o formulário, confere login e redireciona com a mensagem     |
| Service    | `backend/services/`    | Valida a entrada e aplica as regras de negócio                      |
| Model      | `backend/models/`      | Único lugar com SQL, sempre com prepared statements                 |
| Config     | `backend/config/`      | Conexão, sessão/login, códigos de erro e mensagens de sucesso       |

Mais detalhes em [Front-end](docs/FRONTEND.md), [Back-end](docs/BACKEND.md) e
[Banco de dados](docs/BANCO.md).

## Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![phpMyAdmin](https://img.shields.io/badge/phpMyAdmin-6C78AF?logo=phpmyadmin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![Trello](https://img.shields.io/badge/Trello-0052CC?logo=trello&logoColor=white)

## Requisitos

- [XAMPP](https://www.apachefriends.org/) com **Apache**, **PHP 8.0 ou superior** e **MySQL/MariaDB**
- Extensões do PHP `pdo_mysql` e `mbstring` (já vêm ativas no XAMPP)
- Navegador atualizado
- **Internet**, porque o Tailwind CSS e as fontes são carregados por CDN

## Documentação do projeto

- [Escopo do projeto (PDF)](docs/ESCOPO.pdf)
- [Requisitos e regras de negócio](docs/REQUISITOS.md)
- [Front-end](docs/FRONTEND.md)
- [Back-end](docs/BACKEND.md)
- [Banco de dados (schema, dicionário de dados e MER/DER)](docs/BANCO.md)
- Design Guide: [PDF](docs/DESIGN_GUIDE.pdf) · [Markdown](docs/DESIGN_GUIDE.md)
- Manual de Identidade Visual: [PDF](docs/IDENTIDADE_VISUAL.pdf) · [Markdown](docs/IDENTIDADE_VISUAL.md)
- [Figma](https://www.figma.com/design/m9gI8kevph97sNSiFql9Ki/poupa-pig?node-id=0-1&t=AKTjgEf1Ks2EAlQu-1)
- Cronograma e tarefas: [Trello](https://trello.com/invite/b/6a8a682f172e2057c6c1dd4c/ATTIe238042ab16ef4737719ffb31929012388465147/poupa-pig)
- [Spec (PRD, TECH e TASKS) e instruções para agentes de IA](AGENTS.md)
- [Project Exchange](docs/PROJECT_EXCHANGE.md)

### Entregas da disciplina

- [Modelagem do banco: MER, DER e dicionário de dados (PDF)](docs/MODELAGEM_BANCO.pdf)
- [Interfaces do sistema e mapa de navegação (PDF)](docs/INTERFACES.pdf)
- [Evidências do CRUD (PDF)](docs/CRUD_EVIDENCIAS.pdf)
- [Integração Front-end e Back-end (PDF)](docs/INTEGRACAO.pdf)

## Estrutura do projeto

```
poupa-pig/
├── frontend/
│   ├── index.php
│   ├── pages/
│   ├── components/
│   ├── assets/{images,icons,logos}/
│   └── uploads/{items,users}/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   └── services/
├── database/
│   ├── migrations/
│   ├── seeds/{products,demo}.sql
│   ├── queries/{dml,dql}.sql
│   ├── dump/poupa_pig.sql
│   └── database.sql
├── docs/
│   └── readme/          (imagens e GIFs deste README)
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── CODEOWNERS
├── .gitignore
├── AGENTS.md
└── README.md
```

## Como instalar

1. Clone o repositório dentro da pasta `htdocs/` do XAMPP:
   ```bash
   git clone https://github.com/senac-pis/poupa-pig
   ```
2. Inicie o **Apache** e o **MySQL** pelo painel do XAMPP
3. Importe pelo phpMyAdmin, nesta ordem:
   1. `database/database.sql` (cria o banco `projeto_integrador` e as tabelas)
   2. `database/seeds/products.sql` (produtos das reviews)
   3. Opcional: `database/seeds/demo.sql` (usuários e itens fictícios para demonstração)

## Como configurar

1. Copie `backend/config/database.example.php` para `backend/config/database.php`
2. Troque `nome_do_banco` por `projeto_integrador` e ajuste usuário e senha, se o seu MySQL
   não usar o padrão do XAMPP (`root` sem senha)

O `database.php` está no `.gitignore` e nunca deve ser versionado.

## Como executar

1. Acesse `http://localhost/poupa-pig` no navegador
2. Crie uma conta ou, se importou o `demo.sql`, entre com `demo@poupapig.test` e a senha
   `poupapig123`

## Equipe

| Integrante | Responsabilidade |
|---|---|
| Kaio | Gerenciamento do projeto e front-end |
| Levi | Back-end |
| Lucas | Banco de dados |

## Links

- Figma: [Poupa Pig](https://www.figma.com/design/m9gI8kevph97sNSiFql9Ki/poupa-pig?node-id=0-1&t=AKTjgEf1Ks2EAlQu-1)
- Trello: [Poupa Pig](https://trello.com/invite/b/6a8a682f172e2057c6c1dd4c/ATTIe238042ab16ef4737719ffb31929012388465147/poupa-pig)
- Repositório: [senac-pis/poupa-pig](https://github.com/senac-pis/poupa-pig)