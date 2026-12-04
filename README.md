# Assistente de Estudos

Um servidor local do Model Context Protocol (MCP) que transforma documentos de ementas em uma base de conhecimento pesquisável para estudos. O servidor lê documentos armazenados em `files/ementas`, extrai seu conteúdo textual e utiliza o Genkit com o Ollama Cloud para gerar resumos e informações estruturadas.

## Arquitetura

Este repositório é um monorepositório pnpm. O pacote `mcp` contém o servidor Express e MCP, enquanto `files/ementas` é o único diretório de documentos disponibilizado às ferramentas.

O servidor é executado em `127.0.0.1` e disponibiliza:

- `GET /health`: verifica a integridade do processo sem expor informações sensíveis ou detalhes do provedor.
- `/mcp`: endpoint MCP Stateless Streamable HTTP.
- `list_ementas`: lista os arquivos suportados, incluindo metadados e resumos armazenados em cache.
- `get_ementa`: retorna o texto extraído e os detalhes estruturados da ementa.

Os formatos suportados são PDF, DOCX, Markdown e texto simples. Links simbólicos, caminhos inválidos e extensões não suportadas são rejeitados.

## Requisitos

- Node.js 20 ou superior.
- pnpm 10 (o Corepack pode fornecer a versão especificada).
- Uma chave de API do Ollama Cloud.

## Configuração

Instale as dependências a partir da raiz do repositório:

```sh
corepack pnpm install
```

Copie o arquivo `mcp/.env.example` para `.env` na raiz do repositório ou para `mcp/.env` e, em seguida, informe a chave de API:

```dotenv
OLLAMA_API_KEY=sua-chave
```

O modelo padrão é `gpt-oss:120b`. As configurações opcionais são:

```dotenv
OLLAMA_MODEL=gpt-oss:120b
OLLAMA_BASE_URL=https://ollama.com
OLLAMA_TIMEOUT_MS=60000
MCP_PORT=3000
```

Os arquivos de ambiente são ignorados pelo Git. Nunca faça commit de uma chave de API.

A aplicação resolve explicitamente os dois locais, independentemente do diretório a partir do qual o pnpm inicia o pacote. As variáveis de ambiente do sistema têm prioridade. Quando os dois arquivos definem a mesma variável, `mcp/.env` tem prioridade sobre o `.env` da raiz.

Coloque os arquivos de ementas diretamente em `files/ementas` e inicie o servidor de desenvolvimento:

```sh
corepack pnpm dev
```

O endpoint MCP estará disponível em:

`http://127.0.0.1:3000/mcp`

## Conectar ao Codex

Com o servidor em execução, registre sua URL no cliente Codex local:

```sh
codex mcp add studyAssistant --url http://127.0.0.1:3000/mcp
```

Configuração equivalente do Codex:

```toml
[mcp_servers.studyAssistant]
url = "http://127.0.0.1:3000/mcp"
```

Este endpoint localhost foi desenvolvido para um cliente Codex local. Ele não é disponibilizado para clientes remotos do ChatGPT.

## Comandos

Execute os comandos a seguir na raiz do repositório:

```sh
corepack pnpm dev       # Observa alterações e executa o servidor TypeScript
corepack pnpm build     # Compila o JavaScript para produção
corepack pnpm start     # Executa o servidor compilado
corepack pnpm typecheck # Verifica os tipos estritos do TypeScript
corepack pnpm lint      # Executa o ESLint
corepack pnpm test      # Executa a suíte de testes Vitest
```

Os comandos `dev` e `build` não executam a suíte de testes. A compilação de produção também exclui `src/__tests__`, impedindo que arquivos de teste, dados de exemplo e mocks sejam carregados pelo servidor ou incluídos no diretório `dist`.

As análises geradas são armazenadas em `.cache/ementas.json`. As entradas do cache são invalidadas quando o tamanho ou a data de modificação de um documento é alterado. Um resultado válido em cache continua disponível mesmo quando o Ollama Cloud está temporariamente indisponível.

## Segurança e tratamento de falhas

A chave de API é carregada a partir do ambiente e enviada exclusivamente no cabeçalho de autorização do Ollama. Ela não é incluída nas respostas de saúde, nas respostas MCP ou nos registros da aplicação.

As requisições ao serviço em nuvem possuem um tempo limite e tentativas adicionais para falhas transitórias `429`, `500` e `502`.

Uma falha em um arquivo é isolada durante a execução de `list_ementas`. Já `get_ementa` retorna um erro de ferramenta MCP quando ocorre uma falha.
