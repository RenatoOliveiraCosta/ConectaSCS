# Conecta SCS

Sistema web acadêmico de apoio à consulta de informações e à solicitação de serviços relacionados à saúde, com interface para notícias, horários, consultas, Meu SUS e Tratamento Fora de Domicílio (TFD).

## Sobre o projeto

O Conecta SCS é um protótipo desenvolvido para facilitar o acesso da população a informações e serviços relacionados à saúde. A interface reúne áreas de notícias, horários de atendimento, consultas e informações do Meu SUS e TFD. O projeto também apresenta um comprovante digital demonstrativo para solicitações.

O sistema está em desenvolvimento e esta versão deve ser tratada como protótipo acadêmico. As funcionalidades visuais não representam, por si só, integração oficial com sistemas do SUS, unidades de saúde ou bases governamentais.

**Parceiro extensionista:** 
UBM - Centro Universitário de Barra Mansa

## Tecnologias

| Tecnologia | Versão identificada | Uso no projeto |
|---|---:|---|
| HTML | HTML5 | Estrutura das páginas |
| CSS | CSS3 | Estilização e layout responsivo |
| JavaScript | JavaScript do navegador (ES6+) | Interações da interface |
| Node.js | Versão não fixada no projeto; recomenda-se Node.js 20 LTS ou superior | Execução do servidor |
| Express | 5.2.1 | API HTTP |
| FullCalendar | 6.1.15 | Calendário carregado por CDN |
| html2pdf.js | 0.10.3 | Biblioteca incluída por CDN no HTML; não há chamada identificada nos scripts desta versão |
| intl-tel-input | 25.3.0 | Campo de telefone internacional na página de cadastro |

O front-end utiliza HTML, CSS e JavaScript sem etapa de compilação. Algumas bibliotecas são carregadas de CDNs; portanto, é necessária conexão com a internet para esses recursos externos.

## Pré-requisitos

- **Node.js 20 LTS ou superior** — [download oficial](https://nodejs.org/).
  - Conferir a instalação: `node --version`
- **npm** (instalado junto com Node.js).
  - Conferir a instalação: `npm --version`
- Navegador atualizado (Chrome, Firefox ou Edge).
- Editor de código, recomendado: [Visual Studio Code](https://code.visualstudio.com/).

## Instalação

1. Clone o repositório:

   ```bash
   git https://github.com/RenatoOliveiraCosta/ConectaSCS
   ```

2. Entre na pasta do projeto:

   ```bash
   cd ConectaSCS
   ```

   Se o nome da pasta criada pelo Git for diferente, entre nela.

3. Instale as dependências do back-end:

   ```bash
   cd backend
   npm install
   ```

4. Volte à raiz do projeto:

   ```bash
   cd ..
   ```

O front-end não possui dependências npm próprias nem processo de build nesta versão.

## Configuração

Esta versão do código não lê variáveis de ambiente e não exige arquivo `.env` para iniciar. O servidor Express utiliza a porta `3003`, definida diretamente em `backend/server.js`.

**Importante:** não adicione ao repositório arquivos com senhas, tokens, strings de conexão ou credenciais. O `.gitignore` já bloqueia arquivos `.env` e arquivos locais de credenciais. Se uma credencial tiver sido compartilhada ou publicada, revogue-a e gere outra.

Não há conexão funcional com MongoDB nesta versão do código entregue. O arquivo de configuração/credenciais do Atlas foi excluído do pacote por segurança; não configure um banco até que a integração seja implementada corretamente.

## Como executar

### 1. Iniciar a API

No terminal:

```bash
cd backend
npm start
```

Quando iniciar corretamente, o terminal deverá exibir:

```text
Servidor rodando em http://localhost:3003
```

A rota de verificação pode ser acessada em:

[http://localhost:3003/api/saude](http://localhost:3003/api/saude)

Resposta esperada:

```json
{
  "status": "OK",
  "mensagem": "Servidor de Saude SCS Online"
}
```

### 2. Abrir o front-end

Abra `frontend/index.html` em um navegador. Para desenvolvimento, também é possível abrir a pasta do projeto no Visual Studio Code e usar uma extensão de servidor estático, como Live Server.

A página de cadastro está em `frontend/cadastro.html`.

## Exemplo de uso

1. Abra a página inicial do Conecta SCS.
2. Utilize a navegação para acessar as áreas Meu SUS, Consultas, Notícias, Horários e TFD.
3. Acesse a tela de cadastro pelo ícone de usuário.
4. Na área de consultas, preencha os campos demonstrativos e utilize a ação de impressão do comprovante demonstrativo, quando disponível na interface.
5. Com a API ligada, abra `http://localhost:3003/api/saude` para verificar se o servidor está respondendo.

**Limitação desta versão:** a rota `/api/saude` é apenas um endpoint de status. As telas do front-end não estão integradas a um fluxo completo de persistência de agendamentos no back-end. Não interprete a geração de um comprovante visual como confirmação de consulta real.

## Privacidade, segurança e LGPD

O projeto faz referência à Lei Geral de Proteção de Dados Pessoais — Lei nº 13.709/2018 (LGPD). Informações de saúde são dados pessoais sensíveis. Esta versão é um protótipo acadêmico e **não deve receber dados reais de pacientes, CPF real, prontuários ou informações clínicas**.

Antes de qualquer uso real, será necessário definir, com a instituição responsável, finalidade e base legal do tratamento, transparência ao titular, minimização dos dados, controle de acesso, medidas de segurança, retenção e descarte, atendimento aos direitos dos titulares e responsabilidades dos agentes de tratamento. A presença de um link para a LGPD na interface não significa que o sistema esteja certificado ou plenamente adequado à lei.

## Testes

Não há testes automatizados implementados no projeto nesta versão. O comando `npm test` não executa uma suíte de testes válida.

### Verificação manual da API

1. Inicie o servidor com `npm start`, dentro da pasta `backend`.
2. Acesse `http://localhost:3003/api/saude` no navegador ou faça:

   ```bash
   curl http://localhost:3003/api/saude
   ```

3. Confirme que a resposta contém `status: "OK"` e a mensagem `Servidor de Saude SCS Online`.

### Verificação manual da interface

1. Abra `frontend/index.html` no navegador.
2. Confira se as imagens, estilos e menus são carregados.
3. Navegue pelas seções principais e teste os formulários demonstrativos.
4. Abra `frontend/cadastro.html` e confira a máscara de CPF e o campo de telefone.

## Estrutura do projeto

```text
ConectaSCS/
│
├── backend/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js                 # API Express na porta 3003
│
├── frontend/
│   ├── index.html               # Página principal
│   ├── cadastro.html            # Página de cadastro
│   ├── package.json             # Configuração npm do front-end
│   ├── package-lock.json
│   ├── style.css                # Estilos principais
│   │
│   ├── css/
│   │   ├── Section_Login.css
│   │   ├── Section_MeuSus.css
│   │   ├── Section_Noticias.css
│   │   ├── Section_TFD.css
│   │   ├── Section_consulta.css
│   │   ├── Section_horarios.css
│   │   ├── cadastro.css
│   │   └── mobile.css
│   │
│   └── scripts/
│       ├── cadastro.js
│       ├── login.js
│       ├── script.js
│       └── service woker.js
│
├── img/                          # Imagens e identidade visual
│   ├── 61MilExamesCirurgias.PNG
│   ├── Hospitalinteligente.PNG
│   ├── ImagemVacinaçãoCardSubindo.jpg
│   ├── LOGO SCS.png
│   ├── LoginsBanners01.PNG
│   ├── LoginsBanners02.PNG
│   ├── LutaSus.PNG
│   ├── Mascote SUS aplicando vacina.png
│   ├── MelhorasSus.PNG
│   ├── MelhorasSus2.PNG
│   ├── Outdoor1.PNG
│   ├── Outdoor2.PNG
│   ├── Outdoor3.PNG
│   ├── Outdoor4.PNG
│   ├── Outdoor5.PNG
│   ├── folderOutdorConsultas.jpg
│   ├── horariosOutdoor.png
│   ├── novaUnidadeSus.webp
│   ├── pdf icone.png
│   ├── perfil.png
│   ├── saude mental.png
│   ├── sus imagem.jpg
│   ├── user.png
│   └── vacinacao.jpg
│
├── docs/
│   ├── img/                      # Pasta de imagens da documentação
│   └── manual-tecnico-parcial.md
│
├── .gitignore
├── LICENSE
└── README.md

## Documentação complementar

- [Manual técnico parcial](docs/manual-tecnico-parcial.md)

## Equipe e licença

**Integrantes:** 

| Integrante | Papel no projeto | GitHub |
|---|---|---|
| Cauã Landim     | Desenvolvimento | A preencher         |
| kauã Duarte     | Desenvolvimento | Kaua669             |
| Matheus Braga   | Desenvolvimento | A preencher         |
| Renato Oliveira | Desenvolvimento | RenatoOliveiraCosta |

**Licença:** MIT (conforme recomendação do template da disciplina). Consulte o arquivo `LICENSE`.

Projeto desenvolvido na disciplina **Práticas Extensionistas Integradoras III — Engenharia de Software, UBM, 2026**.
