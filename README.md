# Bio sem Mistério

Plataforma educacional de apoio ao ensino de Ciências e Biologia, com área pública e ambientes de acesso para estudante e professora.

> Projeto de portfólio em desenvolvimento. Algumas funcionalidades ainda precisam de validação integrada com o Supabase antes de serem consideradas prontas para uso real.

## Demonstração e repositório

- Site: https://fabi-pires.github.io/fabiele/
- Repositório: https://github.com/fabi-pires/fabiele
- Painel da professora: `admin.html`
- Área do estudante: `aluno.html`

## Objetivo

Organizar aulas, materiais de apoio e atividades em um ambiente digital simples, responsivo e acessível, facilitando o acesso dos estudantes aos conteúdos e o gerenciamento pedagógico pela professora.

## Tecnologias

- HTML5 para estrutura das páginas.
- CSS3 para identidade visual e responsividade.
- JavaScript para interações e regras da interface.
- Supabase Auth para autenticação.
- Supabase Database (PostgreSQL) para dados.
- Supabase Storage para arquivos.
- Git e GitHub para versionamento.
- GitHub Pages e GitHub Actions para publicação.

## Funcionalidades presentes no projeto

- Páginas públicas de apresentação e contato.
- Login e cadastro com Supabase Auth.
- Área do estudante com perfil, materiais, atividades, calendário e notas.
- Painel da professora para gerenciamento de conteúdo.
- Envio de respostas e anexos de atividades.
- Armazenamento de materiais e arquivos no Supabase Storage.
- Painel técnico de diagnóstico.

A disponibilidade efetiva de cada recurso depende da configuração do projeto Supabase, das políticas de segurança (RLS), dos buckets e dos dados cadastrados.

## Estrutura relevante

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Página inicial |
| `login.html` | Autenticação |
| `admin.html` | Painel da professora |
| `aluno.html` | Área do estudante |
| `atividades.html` | Consulta e envio de atividades |
| `material.html` | Materiais de apoio |
| `notas.html` | Consulta de notas registradas |
| `calendario.html` | Calendário |
| `dashboard.html` | Dashboard de gestão |
| `dashboard-tecnico.html` | Diagnóstico técnico |
| `supabase-cadastro.sql` | Trigger de criação de perfil |

## Modelo de dados identificado

As tabelas utilizadas ou mencionadas no projeto incluem:

- `perfis`: dados e papel do usuário, incluindo aprovação.
- `aulas`: aulas cadastradas.
- `atividades_escolares`: atividades publicadas.
- `respostas_atividades`: respostas, arquivos, status, nota e comentário.
- `eventos_escolares`: eventos do calendário, quando integrado.
- `solicitar_acesso`: solicitações de acesso.

Os nomes e colunas efetivamente existentes devem ser conferidos no banco antes de executar alterações SQL. Consulte `docs/REQUISITOS-E-ARQUITETURA.md`.

## Executar localmente

1. Faça o download ou clone do repositório.
2. Abra a pasta no Visual Studio Code.
3. Use uma extensão de servidor local, como Live Server, para abrir as páginas.
4. Configure as credenciais públicas do projeto Supabase nas páginas que usam o cliente Supabase.
5. Confirme no Supabase Auth, Database e Storage que as políticas e permissões correspondem aos recursos habilitados.

Não coloque chaves secretas, senha de banco ou chave `service_role` no código do navegador. A chave publicável/anon pode ser usada no front-end somente com RLS corretamente configurado.

## Testes

O roteiro de testes manuais está em [docs/PLANO-DE-TESTES.md](docs/PLANO-DE-TESTES.md). Os testes que dependem de contas, dados e políticas reais do Supabase precisam ser executados no ambiente configurado. Não declare uma funcionalidade como aprovada apenas porque a página abriu.

## Segurança e privacidade

- Ative e revise RLS em todas as tabelas acessadas pelo navegador.
- Restrinja consultas e alterações de cada estudante aos próprios registros.
- Restrinja operações administrativas ao papel de professora validado no banco.
- Revise políticas de leitura e escrita dos buckets do Storage.
- Não use dados pessoais reais de estudantes nas capturas de portfólio.
- Não compartilhe tokens, senhas ou chaves secretas.

## Estado conhecido / próximos ajustes

- A página de notas foi ajustada nesta revisão para consultar notas reais em `respostas_atividades`, sem exibir notas demonstrativas fixas. A consulta ainda precisa ser validada no Supabase conectado.
- A página de mensagens utiliza armazenamento local do navegador; portanto, não representa comunicação sincronizada entre estudante e professora.
- O calendário contém eventos de demonstração e precisa ser conectado aos eventos reais ou identificado claramente como protótipo.
- A autorização do painel técnico e um atalho de suporte no dashboard precisam de revisão para não depender de e-mail fixo no JavaScript.
- A consistência dos valores de papel (`aluno`, `professora`) deve ser mantida no banco e em todas as páginas.
- As políticas RLS e Storage devem ser documentadas e testadas.
- A função de correção automática por IA deve permanecer fora do fluxo do produto enquanto essa funcionalidade não for retomada e validada.

## Créditos e autoria

Projeto desenvolvido como iniciativa de aprendizagem e portfólio. Ao apresentar o trabalho, descreva com transparência as tecnologias, decisões, implementações, ferramentas de apoio e testes que foram efetivamente realizados.
