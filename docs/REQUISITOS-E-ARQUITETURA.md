# Requisitos e arquitetura — Bio sem Mistério

## 1. Visão geral

O Bio sem Mistério é uma aplicação web educacional destinada a apoiar a organização de conteúdos de Ciências e Biologia. O sistema possui páginas públicas e áreas autenticadas para estudante e professora.

## 2. Atores

- **Visitante:** navega pelas páginas públicas e consulta informações institucionais.
- **Estudante:** acessa conteúdos liberados, materiais, atividades, calendário, perfil e notas próprias.
- **Professora:** administra aulas, materiais, atividades e acompanha entregas.
- **Suporte técnico:** realiza diagnósticos operacionais, quando autorizado. A autorização deste perfil ainda precisa ser padronizada e validada no banco.

## 3. Requisitos funcionais (RF)

| Código | Requisito |
|---|---|
| RF-01 | O sistema deve permitir que visitantes consultem as páginas públicas. |
| RF-02 | O sistema deve permitir autenticação por e-mail e senha. |
| RF-03 | O sistema deve permitir cadastro de conta e criação de perfil associado. |
| RF-04 | O sistema deve permitir que a professora aprove ou negue solicitações de acesso. |
| RF-05 | O sistema deve restringir áreas e operações conforme o papel do usuário. |
| RF-06 | A professora deve poder cadastrar e gerenciar aulas. |
| RF-07 | A professora deve poder cadastrar e publicar atividades. |
| RF-08 | O estudante deve poder consultar atividades publicadas. |
| RF-09 | O estudante deve poder enviar resposta em texto e/ou arquivo permitido. |
| RF-10 | A professora deve poder consultar entregas e registrar nota e comentário. |
| RF-11 | O estudante deve poder consultar somente suas próprias notas e comentários publicados. |
| RF-12 | O sistema deve permitir disponibilizar materiais de apoio. |
| RF-13 | O estudante deve poder consultar materiais para os quais tenha permissão. |
| RF-14 | O sistema deve apresentar calendário e eventos escolares. |
| RF-15 | O estudante deve poder consultar e atualizar informações permitidas do próprio perfil. |
| RF-16 | O sistema deve permitir encerrar a sessão autenticada. |
| RF-17 | O painel técnico deve apresentar diagnósticos sem expor segredos ou dados pessoais. |

## 4. Requisitos não funcionais (RNF)

| Código | Requisito |
|---|---|
| RNF-01 | A interface deve se adaptar a celulares, tablets e computadores. |
| RNF-02 | As páginas devem apresentar textos legíveis, navegação clara e contraste adequado. |
| RNF-03 | O acesso a áreas privadas deve exigir autenticação válida. |
| RNF-04 | A autorização deve ser aplicada no banco por políticas RLS, não apenas por verificações visuais no navegador. |
| RNF-05 | Senhas e chaves secretas não devem ser armazenadas no código-fonte público. |
| RNF-06 | Os arquivos devem respeitar tipos e limites de tamanho definidos pelo sistema. |
| RNF-07 | Mensagens de erro devem orientar o usuário sem revelar informações sensíveis. |
| RNF-08 | O sistema deve evitar apresentar dados fictícios como se fossem dados reais. |
| RNF-09 | O código e as alterações devem ser versionados no Git. |
| RNF-10 | As páginas principais devem funcionar nos navegadores modernos compatíveis com os recursos utilizados. |
| RNF-11 | Dados pessoais de estudantes devem ser protegidos e não utilizados em demonstrações públicas. |
| RNF-12 | O sistema deve permitir manutenção por meio de documentação de estrutura, configuração e testes. |

## 5. Arquitetura atual

A arquitetura identificada é de front-end estático:

1. O navegador carrega páginas HTML, CSS e JavaScript hospedadas no GitHub Pages.
2. O JavaScript utiliza a biblioteca cliente do Supabase.
3. O Supabase Auth gerencia autenticação e sessão.
4. O PostgreSQL armazena perfis, aulas, atividades, respostas e outros registros.
5. O Supabase Storage armazena materiais e arquivos enviados.
6. As políticas RLS e as políticas do Storage devem controlar o acesso aos dados e arquivos.

O navegador não deve conter credenciais administrativas. A chave publicável/anon não substitui políticas RLS.

## 6. Entidades principais identificadas

| Entidade | Finalidade |
|---|---|
| `perfis` | Perfil, nome, papel e aprovação do usuário |
| `aulas` | Conteúdos de aula |
| `atividades_escolares` | Atividades e prazos |
| `respostas_atividades` | Entregas, arquivos, notas e comentários |
| `eventos_escolares` | Eventos e compromissos |
| `solicitar_acesso` | Solicitações de cadastro/acesso |

A lista é uma visão de documentação baseada nos arquivos consultados. Confirme no Supabase o esquema definitivo, os relacionamentos e as políticas antes de executar migrations ou alterações.

## 7. Regras de autorização esperadas

- Visitantes não acessam dados privados.
- Estudantes consultam apenas os próprios dados e conteúdos publicados.
- Estudantes não alteram papel, aprovação ou notas.
- Professora aprovada pode administrar os recursos pedagógicos previstos.
- A autorização deve ser reforçada por RLS no banco e políticas no Storage.
- Não confiar somente em esconder botões ou redirecionar páginas no JavaScript.

## 8. Limitações conhecidas nesta revisão

- A página de mensagens utiliza `localStorage`; não há sincronização entre dispositivos ou usuários.
- O calendário possui eventos de exemplo; ainda precisa ser conectado ao conjunto real de eventos.
- A autorização do painel técnico e o acesso de suporte no dashboard precisam ser revistos para remover dependência de e-mail fixo no front-end.
- A página de notas foi modificada para consultar notas reais em `respostas_atividades`; a consulta precisa ser validada com o banco conectado.
- As políticas RLS e Storage precisam de revisão e evidência de testes.
- A padronização dos papéis de usuário precisa ser confirmada em todas as páginas.

## 9. Diagramas

### Diagrama de casos de uso (visão simplificada)

```mermaid
flowchart LR
  V[Visitante] --> P1((Consultar páginas públicas))
  E[Estudante] --> P2((Entrar no sistema))
  E --> P3((Consultar aulas e materiais))
  E --> P4((Enviar atividade))
  E --> P5((Consultar notas próprias))
  E --> P6((Consultar calendário))
  PR[Professora] --> P2
  PR --> P7((Gerenciar aulas))
  PR --> P8((Publicar atividades))
  PR --> P9((Corrigir entregas))
  PR --> P10((Gerenciar materiais))
  ST[Suporte técnico] --> P11((Consultar diagnósticos))
```

### Diagrama de relacionamento conceitual

```mermaid
erDiagram
  PERFIS ||--o{ RESPOSTAS_ATIVIDADES : envia
  ATIVIDADES_ESCOLARES ||--o{ RESPOSTAS_ATIVIDADES : recebe
  PERFIS {
    uuid id
    string nome
    string tipo_usuario
    boolean aprovado
  }
  ATIVIDADES_ESCOLARES {
    uuid id
    string titulo
    string descricao
    date prazo
    boolean publicada
    string materia
  }
  RESPOSTAS_ATIVIDADES {
    uuid id
    uuid atividade_id
    uuid aluno_id
    string resposta_texto
    string arquivo_url
    string status
    numeric nota_final
    string comentario_professora
  }
```

Os diagramas são conceituais e devem ser ajustados caso o esquema real do banco tenha nomes, tipos ou relacionamentos diferentes.
