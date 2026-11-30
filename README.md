# Só Filhotes 🐾

Site e painel administrativo da **Só Filhotes**, loja de filhotes há 29 anos no Shopping Santa Úrsula, em Ribeirão Preto. O projeto foi feito como trabalho do semestre.

🌐 **Site no ar:** https://sofilhotes.vercel.app/

---

## ⚡ Resumo rápido (leia primeiro)

**O que o site faz**

- Mostra os filhotes da loja, com foto, raça, idade, preço, vacinas e documentação.
- O cliente pode filtrar, buscar e marcar favoritos.
- Quando o cliente se interessa, ele deixa **nome e telefone**. O contato fica salvo para a equipe e o **WhatsApp da loja abre com a mensagem pronta**.
- A equipe entra no **painel** (com login) para cadastrar filhotes, enviar fotos, mudar o status (Disponível / Reservado / Vendido) e responder os interessados.

**As páginas**

| Página | Para que serve | Código da página |
|---|---|---|
| `index.html` | Início: apresentação da loja e 3 filhotes em destaque | `js/paginas/inicio.js` |
| `filhotes.html` | Catálogo completo com busca, filtros e favoritos | `js/paginas/filhotes.js` |
| `filhote.html?id=3` | Página de um filhote (o número muda para cada filhote) | `js/paginas/filhote.js` |
| `sobre.html` | Sobre a loja: diferenciais e como funciona | — |
| `contato.html` | WhatsApp, horário e formulário de contato | `js/paginas/contato.js` |
| `admin.html` | Painel da equipe (login, estoque e interessados) | `js/admin.js` |

**Como os dados andam**

```
páginas (site e painel)  →  js/api.js  →  Supabase (banco de dados, login e fotos)
```

Todas as páginas pedem os dados ao arquivo `js/api.js`, que conversa com o **Supabase**. O resto do código não sabe de onde os dados vêm.

---

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Front-end | HTML, CSS e JavaScript puro (sem framework e sem build) |
| Banco de dados | Supabase (PostgreSQL), tabelas `filhotes` e `interessados` |
| Login da equipe | Supabase Auth (e-mail e senha) |
| Fotos dos filhotes | Supabase Storage, bucket `fotos-filhotes` |
| Hospedagem | Vercel, publicando a branch `main` do GitHub |

---

## Como rodar

Não precisa instalar nada.

1. Baixe ou clone o repositório.
2. Abra o arquivo **`index.html`** no navegador (dá dois cliques nele).
   - Se preferir, use a extensão **Live Server** do VS Code.
3. Para entrar no painel, clique em **"Acesso administrativo"** no rodapé ou abra **`admin.html`**.

> Mesmo rodando no seu computador, o site usa o **mesmo banco do Supabase** do site no ar. Tudo o que for cadastrado ou apagado no painel aparece também em https://sofilhotes.vercel.app/.

**Acesso ao painel**

O painel usa as contas cadastradas no Supabase. Para criar uma conta para alguém da equipe: **Supabase → Authentication → Users → Add user**, informando e-mail e senha.

---

## Funcionalidades

### Site
- Menu com a página atual marcada; em celular vira um menu que abre e fecha
- Catálogo com busca, filtro por raça e sexo, e favoritos (guardados no navegador de cada visitante)
- Página própria para cada filhote, com "Outros filhotes" no final
- Idade calculada pela data de nascimento; preço em reais (ou "Consultar", se não tiver preço)
- Formulário de interesse que registra o contato e abre o WhatsApp da loja: **(16) 99166-7491**
- Acessibilidade: contraste adequado, navegação por teclado, janelas fecham com `Esc`

### Painel
- Login e botão Sair
- Visão geral com totais, gráfico do estoque e interessados recentes
- Estoque: cadastrar, editar, excluir e mudar status
- Nome do filhote é opcional: sem nome, o site e o painel mostram "Filhote de" + raça
- Foto do filhote: **enviar o arquivo do computador** (vai para o Supabase Storage) ou colar um link
- Campo de preço com máscara de moeda: os números entram pelos centavos (`350000` vira `3.500,00`); colar `3.499,90` ou `3500` também funciona; em branco, aparece "Consultar"
- Interessados: **Responder no WhatsApp** e **Marcar como atendido**

---

## Estrutura de pastas

```
├── index.html          → início
├── filhotes.html       → catálogo
├── filhote.html        → página de um filhote (filhote.html?id=1)
├── sobre.html          → sobre a loja
├── contato.html        → contato
├── admin.html          → painel da equipe
├── css/
│   ├── base.css        → cores, fontes, botões, formulários (todas as páginas)
│   ├── site.css        → estilos do site
│   └── admin.css       → estilos do painel
├── js/
│   ├── config.js       → endereço e chave pública do Supabase
│   ├── api.js          → TODA a comunicação com o Supabase
│   ├── comum.js        → funções usadas no site e no painel (preço, idade, WhatsApp, janelas…)
│   ├── site.js         → partes do site usadas em todas as páginas (card, favoritos, formulário, menu)
│   ├── admin.js        → painel
│   └── paginas/        → o código específico de cada página do site
└── assets/
    ├── logo.png, favicon.png
    ├── sem-foto.svg            → imagem de "Foto em breve"
    └── logo-so-filhotes.png    → logo original em alta resolução
```

> O cabeçalho e o rodapé se repetem em todas as páginas `.html`. Se mudar um link do menu, mude em todas.

Todas as páginas carregam os scripts nesta ordem: `js/config.js` → SDK do Supabase (CDN) → `js/api.js` → `js/comum.js` → o script da página.

---

## Divisão do trabalho

| Parte | Responsável |
|---|---|
| Front-end (site e painel) | Lorenzo ([@loorenzofe](https://github.com/loorenzofe)) |
| Back-end (API e banco de dados) | Arthur ([@ArthurBis](https://github.com/ArthurBis)) |

---

## Back-end (Supabase)

### Configuração

Os dados de conexão ficam em **`js/config.js`**:

```js
const SUPABASE_URL = 'https://xxxx.supabase.co';
const SUPABASE_ANON_KEY = '...';
```

Os dois valores ficam em **Supabase → Project Settings → API**. A chave `anon` é **pública por design**: quem protege os dados são as políticas de segurança (RLS) das tabelas, não o segredo dessa chave. Por isso o arquivo pode ficar no GitHub.

### Funções do `js/api.js`

O site e o painel só chamam estas funções do objeto `Api`:

| Função | O que faz no Supabase | Precisa de login? |
|---|---|---|
| `listarFilhotes()` | lê a tabela `filhotes` | não |
| `salvarFilhote(filhote)` | insere (sem `id`) ou atualiza (com `id`) em `filhotes` | sim |
| `excluirFilhote(id)` | apaga de `filhotes` | sim |
| `enviarFoto(arquivo)` | envia a imagem para o bucket `fotos-filhotes` e devolve o link público | sim |
| `registrarInteresse({ nome, telefone, filhoteId, mensagem })` | insere em `interessados` | não |
| `listarInteressados()` | lê a tabela `interessados` | sim |
| `marcarAtendido(id, atendido)` | atualiza `atendido` em `interessados` | sim |
| `entrar(email, senha)` / `sair()` / `sessaoAtual()` | login e logout pelo Supabase Auth | — |

### Regras de acesso (RLS)

As políticas configuradas no Supabase precisam garantir que:

- **visitante (sem login)** pode **ler** `filhotes` e **inserir** em `interessados`, mas **não pode ler** `interessados` (os telefones dos clientes ficam protegidos);
- **equipe logada** pode ler, inserir, alterar e apagar nas duas tabelas e enviar arquivos para o bucket `fotos-filhotes`;
- o bucket `fotos-filhotes` é **público para leitura**, para as fotos aparecerem no site.

### Erros

`js/api.js` traduz os erros do Supabase para mensagens em português. Senha errada, sessão vencida ou falta de permissão voltam com status **401**, e o painel volta para a tela de login.

---

## Formato dos dados

### Filhote (tabela `filhotes`)

```json
{
  "id": 1,
  "nome": "Thor",
  "raca": "Spitz Alemão",
  "sexo": "Macho",
  "nascimento": "2026-01-20",
  "preco": 3500,
  "status": "Disponível",
  "porte": "Pequeno",
  "pelagem": "Laranja",
  "foto": "https://xxxx.supabase.co/storage/v1/object/public/fotos-filhotes/thor.jpg",
  "descricao": "Carinhoso, equilibrado e muito sociável.",
  "saude": {
    "vacinas": ["V8/V10", "Antirrábica"],
    "vermifugado": true,
    "microchip": true,
    "pedigree": true
  }
}
```

| Campo | Tipo | Observação |
|---|---|---|
| `id` | número | gerado pelo banco |
| `nome` | texto | opcional; vazio → o site mostra "Filhote de" + raça (ex.: "Filhote de Chihuahua") |
| `sexo` | texto | `"Macho"` ou `"Fêmea"` |
| `nascimento` | data | `AAAA-MM-DD` (a idade é calculada no front) |
| `preco` | número ou `null` | em reais, pode ter centavos (`3499.9`); `null` = "Consultar" |
| `status` | texto | `"Disponível"`, `"Reservado"` ou `"Vendido"` |
| `porte` | texto | `"Pequeno"`, `"Médio"` ou `"Grande"` |
| `foto` | texto | link da imagem; pode ser vazio |
| `saude` | JSON | `vacinas` é uma lista; opções do front: `V8/V10`, `Antirrábica`, `Gripe canina`, `Giárdia` |

### Interessado (tabela `interessados`)

No banco as colunas usam `snake_case`. O `js/api.js` converte para o formato usado no front:

| Coluna no banco | No front | Observação |
|---|---|---|
| `id` | `id` | gerado pelo banco |
| `nome` | `nome` | |
| `telefone` | `telefone` | ex.: `(16) 98811-2233` |
| `filhote_id` | `filhoteId` | pode ser `null` (contato geral) |
| `filhote_nome` | `filhoteNome` | preenchido pelo `api.js` ao registrar; pode ser `null` |
| `mensagem` | `mensagem` | |
| `criado_em` | `criadoEm` | data e hora, preenchida pelo banco |
| `atendido` | `atendido` | `false` ao registrar |

---

## Publicação (Vercel)

O site está publicado na **Vercel**, ligada a este repositório do GitHub. Cada `push` na branch `main` atualiza https://sofilhotes.vercel.app/ automaticamente. Não há etapa de build: a Vercel serve os arquivos como estão.
