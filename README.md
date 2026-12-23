# Bíblia Sagrada Online

Site estático de leitura da Bíblia Sagrada na versão **NVI**, com o Antigo e o Novo Testamento. O projeto foi pensado para oferecer uma experiência de leitura leve, acessível e sem distrações publicitárias, com foco especial no público jovem.

![Apresentação Bíblia Sagrada](imgs/readme1.png)


## Sobre o projeto

- **Objetivo:** facilitar o acesso contínuo e gratuito aos textos bíblicos.
- **Experiência:** interface intuitiva, responsiva e adaptável a celulares, tablets e computadores.
- **Público-alvo:** aberto a todas as idades, com direção visual e experiência voltadas especialmente a jovens de 15 a 25 anos.

O projeto teve início em **27/09/2023** e foi lançado em **janeiro de 2024**.

## Funcionalidades

- **Leitura completa:** todos os 66 livros da Bíblia em NVI, com navegação por capítulos.
- **Versículo aleatório na página inicial:** exibe uma referência inspiradora e permite sortear outra.
- **Busca de versículos:** pesquisa por palavra ou trecho diretamente na API.
- **Menu de navegação:** seleção de livros e capítulos separados por Antigo e Novo Testamento.
- **Navegação entre capítulos:** botões para avançar e voltar capítulos, com controle nos limites de cada livro.
- **Modo escuro:** alternância entre tema claro e escuro, com preferência salva no `localStorage`.
- **Estimativa de tempo de leitura:** calculada com base na quantidade de palavras do capítulo.
- **Carregamento com skeleton:** feedback visual enquanto os dados da API são carregados.
- **Compartilhamento de texto selecionado:** integração com o Sharect para compartilhar trechos em redes sociais, WhatsApp e X/Twitter.
- **Páginas de conteúdo:** seções de como ler a Bíblia, dicas de livros, sobre o projeto e contato.
- **Layout responsivo:** adaptação a diferentes tamanhos de tela.

![Homepage Bíblia Sagrada](imgs/readme2.png)

## Tecnologias

- **HTML5, CSS3 e JavaScript puro** — sem etapa de build ou frameworks.
- **API ABíbliaDigital:** `https://abibliadigital.api.br/api`
- **Sharect:** compartilhamento de texto selecionado.
- **Font Awesome:** ícones.
- **Google Analytics:** acompanhamento de acesso.

A especificação OpenAPI da API utilizada está disponível em `docs/abíbliadigital-a-restful-api-for-bible.json`.

### Endpoints utilizados

| Uso | Endpoint |
| --- | --- |
| Lista de livros | `GET /books` |
| Dados de um livro | `GET /books/{abreviação}` |
| Capítulo completo | `GET /verses/nvi/{abreviação}/{capítulo}` |
| Versículo aleatório | `GET /verses/nvi/{abreviação}/{capítulo}/{número}` |
| Busca por palavra | `POST /verses/search` |

A API permite requisições sem autenticação com limite de 20 requisições por hora por IP. O projeto envia um token de usuário nas requisições; para uso próprio, recomenda-se gerar um novo usuário/token na documentação da API.

## Estrutura do projeto

```text
.
├── index.html          # Página inicial com versículo aleatório
├── testamento.html     # Página de leitura de capítulos
├── como-ler.html       # Guia de leitura da Bíblia
├── dicas.html          # Dicas de livros
├── sobre.html          # Sobre o projeto
├── contato.html        # Formulário de contato
├── styles.css          # Estilos globais e modo escuro
├── script.js           # Menus, modo escuro, livros/capítulos e busca
├── content.js          # Carregamento de capítulos, tempo de leitura e navegação
├── random.js           # Seleção e carregamento do versículo aleatório
├── contact.js          # Envio do formulário de contato
├── createUser.js       # Script auxiliar para criação de usuário na API
├── imgs/               # Imagens, ícones e logos
├── docs/               # Especificação OpenAPI da API
└── CNAME               # Configuração de domínio do GitHub Pages
```

## Como executar localmente

O site não possui dependências nem etapa de build. Basta servir os arquivos com um servidor HTTP local:

```bash
# Clone o repositório
git clone <url-do-repositório>
cd Bible

# Inicie um servidor local (Python 3)
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000` no navegador.

> Evite abrir os arquivos diretamente com `file://`, pois as requisições à API e alguns recursos podem ser bloqueados pelo navegador.

## Deploy

O projeto foi desenvolvido para hospedagem no **GitHub Pages**. Basta publicar o conteúdo da branch principal diretamente da raiz do repositório, sem necessidade de compilação. O arquivo `CNAME` pode ser mantido ou removido conforme o domínio utilizado.

## Créditos

- Conteúdo bíblico fornecido pela [ABíbliaDigital](https://abibliadigital.api.br/pt).
