# Plataforma corporativa de agentes de IA

Apresentação pública e sanitizada de uma plataforma full stack multiempresa para criação, configuração, execução e acompanhamento de agentes de Inteligência Artificial.

> O código-fonte permanece em repositório privado. Este repositório apresenta a arquitetura, as capacidades implementadas, as decisões técnicas e os limites do projeto sem expor credenciais, configurações internas ou dados de terceiros.

## Visão geral

A plataforma foi concebida para transformar recursos de IA generativa em uma aplicação administrável por organizações. Ela reúne configuração de agentes, execução de conversas, ferramentas, recuperação documental, gestão de usuários e acompanhamento de consumo em uma interface única.

O projeto foi desenvolvido entre março e junho de 2025, com implementação full stack de Antonio Luiz Migliato.

## Capacidades implementadas

- Criação, edição e execução de agentes de IA
- Configuração de instruções, modelos e formatos estruturados de saída
- Handoffs entre agentes
- Uso de agentes especializados como ferramentas de outros agentes
- Function calling com registro de funções disponíveis
- Pesquisa na web configurável por agente
- Pesquisa em arquivos com vector stores
- Upload e gestão de documentos associados aos agentes
- Sessões de conversa e histórico de mensagens
- Gestão de empresas e usuários
- Gestão segregada de credenciais por empresa e ambiente
- Registro de tokens de entrada e saída, modelo utilizado e custo estimado
- Visualização de uso e geração de dados para gráficos

## Arquitetura

```mermaid
flowchart LR
    U[Usuários e administradores] --> F[Next.js e React]
    F --> A[API FastAPI]
    A --> P[(PostgreSQL)]
    A --> S[AWS Secrets Manager]
    A --> O[OpenAI Agents SDK]
    O --> H[Handoffs]
    O --> T[Function tools]
    O --> W[Web search]
    O --> V[File search e vector stores]
    A --> M[Registro de sessões, tokens e custos]
```

## Tecnologias

### Front-end

- Next.js 14
- React 18
- NextAuth
- Tailwind CSS
- Recharts
- Framer Motion

### Back-end

- Python
- FastAPI
- OpenAI Agents SDK
- SQLAlchemy
- Alembic
- Pydantic

### Dados e infraestrutura

- PostgreSQL
- Vector stores e recuperação de arquivos
- AWS Secrets Manager
- Docker Compose

## Governança e segurança

A implementação inclui mecanismos voltados à administração e ao controle do uso da IA:

- associação de usuários e agentes a empresas;
- credenciais armazenadas fora do banco da aplicação;
- nomes de segredos separados por empresa e ambiente;
- autenticação e gestão de usuários;
- rastreamento de sessões e interações;
- acompanhamento de consumo de tokens e custos;
- configuração explícita das ferramentas disponíveis para cada agente.

Esses mecanismos representam decisões de arquitetura implementadas no projeto. Eles não equivalem, isoladamente, a uma certificação de segurança ou a uma auditoria independente.

## Fluxo de configuração e execução

1. O administrador cadastra a empresa e os usuários.
2. As credenciais dos provedores são armazenadas no gerenciador de segredos.
3. Um agente é configurado com instruções, modelo, ferramentas e relacionamentos com outros agentes.
4. A aplicação monta dinamicamente o agente por meio do OpenAI Agents SDK.
5. O usuário executa o agente pela interface de conversação.
6. A plataforma registra a sessão, as mensagens e o consumo de tokens.
7. Os dados de uso podem ser consultados em painéis administrativos.

## Minha contribuição

- Concepção do produto e da arquitetura
- Modelagem de empresas, usuários, agentes, sessões e consumo
- Desenvolvimento do back-end em Python e FastAPI
- Desenvolvimento do front-end em Next.js e React
- Integração com o OpenAI Agents SDK
- Implementação de ferramentas, handoffs e agentes como ferramentas
- Implementação da gestão de credenciais, vector stores e acompanhamento de custos

## Estado e limitações

- O repositório público é uma apresentação do projeto, não uma distribuição do código-fonte.
- Não há demonstração pública hospedada neste momento.
- O projeto comprova implementação técnica, mas não representa, por si só, adoção em escala corporativa.
- Os mecanismos de segurança descritos não substituem revisão técnica, testes de segurança e controles operacionais adequados antes de uma implantação produtiva.

## Objetivo deste repositório

Apresentar evidências verificáveis de capacidade prática em IA generativa, sistemas agênticos, desenvolvimento full stack, integração de ferramentas, governança técnica e transformação de conceitos de IA em uma aplicação utilizável.
