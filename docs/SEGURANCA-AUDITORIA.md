# Auditoria inicial de segurança — Bio sem Mistério

**Data da revisão:** 15/12/2026  
**Branch:** `portfolio/revisao-bio-sem-misterio`  
**Escopo:** leitura do código-fonte disponível no GitHub. Não houve acesso administrativo ao projeto Supabase nem execução de testes contra o banco.

## 1. Resultado resumido

A revisão identificou pontos de autorização no front-end que precisam ser reforçados por políticas no Supabase. Uma checagem feita em JavaScript melhora a experiência de navegação, mas não substitui autorização no banco de dados e no Storage.

### Alteração aplicada nesta revisão

- **`dashboard.html`:** removido o acesso alternativo baseado apenas em um endereço de e-mail fixo. Agora o dashboard exige um registro em `perfis` com `aprovado = true` e `tipo_usuario = 'professora'`.

A alteração foi feita somente nesta branch. A branch `main` e o site publicado não foram modificados por esta revisão.

## 2. Pontos identificados

| ID | Área | Observação | Prioridade |
|---|---|---|---|
| SEC-01 | Dashboard | Existia uma exceção que liberava o painel por comparação de e-mail no navegador, sem validar o papel no banco. A exceção foi removida nesta branch. | Alta |
| SEC-02 | Painel técnico | `dashboard-tecnico.html` autoriza a interface comparando o e-mail autenticado com um valor fixo no JavaScript. Isso não constitui autorização forte no servidor. | Alta |
| SEC-03 | Banco / RLS | O repositório consultado não contém uma migration ou arquivo completo com as políticas RLS das tabelas. Não é possível afirmar que as regras estejam corretas sem inspecionar o Supabase. | Crítica |
| SEC-04 | Storage | O código usa os buckets `fotos-alunos`, `materiais-aulas` e `entregas-atividades`. As permissões de leitura, gravação, atualização e exclusão precisam ser verificadas no Storage. | Crítica |
| SEC-05 | Cadastro | O trigger cria o perfil com `aprovado = false`, mas não define explicitamente `tipo_usuario`. É necessário conferir o valor padrão e a estrutura real da tabela `perfis`. | Alta |
| SEC-06 | Aprovação | O painel da professora atualiza `perfis.aprovado`. A política RLS deve garantir que somente a professora autorizada possa fazer essa alteração. | Crítica |
| SEC-07 | Entregas | A área do estudante permite inserir e apagar a própria resposta. A RLS deve restringir essas operações ao dono do registro e impedir acesso às respostas de outros estudantes. | Crítica |
| SEC-08 | Avaliações | A professora registra `nota_final` e `comentario_professora`. A RLS deve impedir que estudantes alterem notas ou comentários. | Crítica |
| SEC-09 | Dados do dashboard | Os indicadores consultam contagens de perfis, solicitações, atividades e aulas. O banco deve limitar essas consultas ao papel autorizado. | Alta |
| SEC-10 | Arquivos públicos | Algumas páginas usam URLs públicas do Storage para materiais e fotos. Confirmar que esses buckets não armazenem documentos ou entregas privadas. | Alta |

## 3. Recomendações para o Supabase

Antes de publicar a revisão, conferir no projeto correto:

1. Confirmar que RLS está habilitada em todas as tabelas expostas pela API.
2. Conferir políticas de SELECT, INSERT, UPDATE e DELETE para cada tabela.
3. Garantir que estudante só leia e altere os próprios registros, dentro das operações permitidas.
4. Garantir que somente professora aprovada possa aprovar matrículas, administrar aulas e atividades e registrar notas.
5. Impedir que estudante altere `tipo_usuario`, `aprovado`, notas ou comentários da professora.
6. Conferir as políticas dos buckets de Storage, incluindo restrições por pasta/UID quando aplicável.
7. Confirmar se materiais são realmente públicos; entregas e arquivos pessoais devem permanecer privados.
8. Conferir o valor padrão de `tipo_usuario` na tabela `perfis` e o trigger de criação de perfil.
9. Confirmar que nenhuma chave `service_role`, senha de banco ou segredo esteja no repositório ou no HTML.

## 4. Observações sobre chaves do Supabase

A chave publicável (ou antiga chave anon) pode aparecer no front-end por ser destinada ao uso público. Isso só é seguro quando RLS e políticas de Storage estão corretamente configuradas.

Nunca colocar no HTML, JavaScript público ou repositório uma chave `service_role`, senha de banco ou outro segredo administrativo.

## 5. Plano de validação de segurança

| Teste | Ação | Resultado esperado | Status |
|---|---|---|---|
| SEC-T01 | Abrir dashboard com estudante aprovado | Acesso negado | Pendente |
| SEC-T02 | Abrir dashboard com professora aprovada | Acesso permitido | Pendente |
| SEC-T03 | Consultar perfil de outro usuário como estudante | Banco nega acesso não autorizado | Pendente |
| SEC-T04 | Alterar o próprio papel para professora | Banco nega a alteração | Pendente |
| SEC-T05 | Aprovar matrícula como estudante | Banco nega a alteração | Pendente |
| SEC-T06 | Consultar entrega de outro estudante | Banco nega acesso | Pendente |
| SEC-T07 | Alterar nota como estudante | Banco nega a alteração | Pendente |
| SEC-T08 | Ler arquivo privado de outra pessoa | Storage nega acesso | Pendente |
| SEC-T09 | Enviar arquivo fora da pasta permitida | Storage nega o envio | Pendente |
| SEC-T10 | Acessar painel técnico com conta não autorizada | Acesso negado por regra validada no servidor | Pendente |

## 6. Limitações desta auditoria

- A análise foi feita por leitura de arquivos do repositório.
- Não foi possível consultar diretamente o SQL Editor, a configuração de Auth, as políticas RLS ou as políticas dos buckets do Supabase.
- Nenhum teste de invasão ou teste de permissão via API foi executado.
- Portanto, os itens críticos permanecem pendentes até que sejam conferidos no projeto Supabase.

## 7. Próximo passo

A próxima etapa é revisar a configuração real do Supabase: estrutura de `perfis`, valor padrão de `tipo_usuario`, RLS das tabelas e políticas dos buckets. Só depois dessa conferência devem ser preparados scripts SQL específicos. Não executar políticas genéricas ou migrations sem conferir o esquema atual.

