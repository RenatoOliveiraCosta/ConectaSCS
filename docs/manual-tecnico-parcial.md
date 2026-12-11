# Manual Técnico Parcial — Conecta SCS

**Versão:** 1.0  
**Data:** 10/12/2026  
**Repositório:** [Conecta SCS — GitHub](https://github.com/RenatoOliveiraCosta/ConectaSCS)

---

## 1. Público-alvo e tarefas

Este manual se destina a uma pessoa desenvolvedora que assumirá a manutenção do Conecta SCS ou dará continuidade ao projeto em uma próxima etapa acadêmica.

Ao final da leitura, essa pessoa deverá conseguir:

- Identificar os componentes da interface, da API e os limites de integração existentes (resolvido na seção 2).
- Localizar e compreender a rota HTTP implementada no back-end, incluindo sua resposta atual (resolvido na seção 3).

## 2. Arquitetura básica

###  Visão geral

O Conecta SCS possui uma interface web construída com HTML, CSS e JavaScript, localizada na pasta `frontend/`, e um servidor HTTP independente desenvolvido em Node.js com Express, localizado na pasta `backend/`.

O sistema possui caráter demonstrativo e acadêmico. As operações apresentadas na interface, incluindo formulários e geração de comprovantes, não representam solicitações reais ao SUS, agendamentos efetivos ou registros persistentes em uma unidade de saúde.

O servidor disponibiliza a rota `GET /api/saude` na porta `3003`.

Nesta versão, o front-end não realiza chamadas à API e o back-end não possui integração funcional com banco de dados. A interface contém funcionalidades demonstrativas executadas diretamente no navegador.

### Componentes e responsabilidades

| Componente | Responsabilidade | Tecnologia e versão identificada | Pasta no repositório |
|---|---|---|---|
| Interface principal | Exibir as seções de notícias, consultas, horários, Meu SUS e TFD. | HTML5, CSS3 e JavaScript | `frontend/` |
| Tela de cadastro | Exibir formulário e aplicar máscaras e campo internacional de telefone. | HTML5, CSS3, JavaScript e intl-tel-input 25.3.0 | `frontend/cadastro.html`, `frontend/scripts/cadastro.js` |
| Scripts da interface | Controlar navegação, formulários e geração de comprovante demonstrativo. | JavaScript | `frontend/scripts/login.js`, `frontend/scripts/script.js` |
| Arquivo reservado para Service Worker | Estrutura destinada ao desenvolvimento futuro de funcionalidades relacionadas a Service Workers. | JavaScript (sem implementação atual) | frontend/scripts/service woker.js |
| API HTTP | Disponibilizar endpoint de status do servidor. | Node.js (versão não fixada) e Express 5.2.1 | `backend/server.js` |
| Recursos visuais | Fornecer imagens, logotipo e materiais visuais. | PNG, JPG e WebP | `img/` |
| Bibliotecas externas | Disponibilizar calendário, geração de PDF e telefone internacional. | FullCalendar 6.1.15, html2pdf.js 0.10.3 e intl-tel-input 25.3.0 | Carregadas por CDN no HTML |

Diagrama de componentes
```mermaid
flowchart TB
    U[Pessoa usuária] --> B[Navegador]
    B --> FE[Front-end<br/>HTML + CSS + JavaScript<br/>frontend/]
    API[API independente<br/>Node.js + Express 5.2.1<br/>GET /api/saude<br/>porta 3003<br/>backend/]
    DB[(Banco de dados<br/>não conectado)]
    FE -. sem integração HTTP nesta versão .-> API
    API -. sem persistência .-> DB
```

###  Decisões técnicas

- **Separação entre interface e servidor:** o front-end e o back-end ficam em pastas próprias, facilitando a manutenção independente de cada parte.
- **Express para a API:** o Express foi utilizado para disponibilizar uma rota HTTP simples de verificação do servidor.
- **Bibliotecas externas por CDN:** FullCalendar, html2pdf.js e intl-tel-input são carregadas diretamente nos documentos HTML, evitando uma etapa de compilação do front-end. Isso exige conexão com a internet para carregar esses recursos.

## 3. Referência da API

### Visão geral

Esta seção documenta a rota implementada no arquivo `backend/server.js`.

| Informação | Descrição |
|---|---|
| Endereço base local | `http://localhost:3003` |
| Autenticação | Não implementada nesta versão |
| Formato de resposta | JSON |
| Persistência | A rota não consulta nem grava dados em banco |
| Escopo | Endpoint de status do servidor; não realiza agendamento de consultas |

**Observação sobre o código-fonte:**

O arquivo `backend/server.js` declara uma lista denominada `usuarios`, mantida como parte da estrutura de desenvolvimento do projeto.

Atualmente, essa estrutura não está vinculada a nenhuma rota da API e não realiza armazenamento persistente de dados. Sua implementação poderá ser ampliada em etapas futuras, conforme a evolução dos requisitos.

###  GET `/api/saude`

Verifica se o servidor Express está ativo e retorna uma mensagem de status.

**Método HTTP:** `GET`

**Endpoint:** `/api/saude`

**Parâmetros:** não há parâmetros de rota, query string ou corpo obrigatórios.

#### Exemplo de requisição HTTP

```http
GET /api/saude HTTP/1.1
Host: localhost:3003
Accept: application/json
```

#### Exemplo pelo terminal

```bash
curl http://localhost:3003/api/saude
```

#### Resposta de sucesso

**Código HTTP:** `200 OK`

**Formato:** JSON

```json
{
  "status": "OK",
  "mensagem": "Servidor de Saude SCS Online"
}
```

###  Erros possíveis

| Código ou mensagem | Causa provável | Como resolver |
|---|---|---|
| `ECONNREFUSED` | Servidor não iniciado ou porta incorreta. | Entrar em `backend/`, executar `npm start` e conferir a porta 3003. |
| `Cannot GET /api/saude` | Caminho ou método HTTP incorreto, ou servidor diferente em execução. | Usar `GET /api/saude` e conferir o arquivo `backend/server.js`. |
| `EADDRINUSE` | Outro processo já está usando a porta 3003. | Encerrar o processo que ocupa a porta ou alterar a porta no servidor e atualizar esta documentação. |

| Estrutura de dados e persistência | Documentação opcional para uma futura evolução do projeto, caso seja definida a implementação de armazenamento persistente. |

## 4. Demonstração de uso

Esta seção apresenta o funcionamento da interface do Conecta SCS por meio de capturas de tela das principais páginas e funcionalidades demonstrativas.

### 4.1 Página Noticias
![Noticias Ao Vivo](docs/img/manual/Pagina_Noticias.png)

### 4.2 Consultas 
![Página de Consulta](docs/img/manual/Pagina_Consultas.png)

### 4.3 Formulários da consulta
![Demonstração Formulário](docs/img/manual/Pagina-Consultas1.1.png)
![Demonstração Formulário](docs/img/manual/Pagina-Consultas1.2.png)

### 4.4 Horários
![Página de Horários](docs/img/manual/Pagina-Horarios.png)
![Calendario da repartição](docs/img/manual/Pagina-Horarios1.1.png)

### 4.5 TFD 
Ainda em fase de desenvolvimento!
Processo de autorização.

### 4.6 Meu SUS
![Pagina Documentos Pessoais](docs/img/manual/Pagina-MeuSus.png)

As imagens devem representar a versão efetivamente desenvolvida do sistema.

## 5. Próximas seções previstas

As seguintes seções serão adicionadas conforme o desenvolvimento e a evolução do projeto.

| Seção prevista | Quando será incluída |
|---|---|
| Estrutura do banco de dados | Quando o modelo de dados e a integração com o banco forem implementados e validados. |
| Regras de negócio | Na próxima etapa, após formalização dos requisitos e implementação das validações. |
| Implantação no servidor | Na etapa de publicação e hospedagem. |
| Solução de problemas e guia de manutenção | Na próxima entrega, após registrar procedimentos reais de manutenção e erros encontrados. |

---

## 6. Observação de escopo

Este manual descreve somente o código presente nesta versão do repositório.

Funcionalidades visuais, telas demonstrativas ou ideias de integração futura não são apresentadas como recursos já implementados.

O documento poderá ser atualizado conforme novas funcionalidades, integrações e melhorias forem desenvolvidas no Conecta SCS.

---

**Projeto:** Conecta SCS  
**Repositório:** [github.com/RenatoOliveiraCosta/ConectaSCS](https://github.com/RenatoOliveiraCosta/ConectaSCS)
