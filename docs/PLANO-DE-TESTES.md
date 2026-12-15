# Plano de testes — Bio sem Mistério

**Status:** roteiro preparado; execução integrada ainda pendente.  
**Ambiente:** GitHub Pages + Supabase (Auth, Database e Storage).  
**Objetivo:** validar os fluxos principais sem utilizar dados reais de estudantes.

## Preparação

- [ ] Usar contas de teste separadas: uma professora e um estudante.
- [ ] Confirmar que o estudante está aprovado e tem papel `aluno`.
- [ ] Confirmar que a professora está aprovada e tem papel `professora`.
- [ ] Criar registros fictícios de aula, atividade e resposta.
- [ ] Usar arquivos de teste sem dados pessoais.
- [ ] Confirmar que RLS está habilitado nas tabelas e buckets envolvidos.
- [ ] Registrar navegador, data, resultado e evidência de cada teste.

## Casos de teste

| ID | Área | Procedimento | Resultado esperado | Status |
|---|---|---|---|---|
| AUTH-01 | Login | Entrar com estudante válido | Acesso autenticado e encaminhamento correto | Pendente |
| AUTH-02 | Login | Informar senha incorreta | Mensagem de erro sem revelar dados sensíveis | Pendente |
| AUTH-03 | Login | Abrir área do estudante sem sessão | Redirecionamento para login | Pendente |
| AUTH-04 | Saída | Clicar em Sair no painel do estudante | Sessão local encerrada e retorno ao login | Pendente |
| AUTH-05 | Papéis | Estudante tentar abrir painel da professora | Acesso negado | Pendente |
| AUTH-06 | Papéis | Conta não aprovada tentar acessar área protegida | Acesso negado | Pendente |
| AULA-01 | Aulas | Professora cadastrar uma aula de teste | Aula salva e exibida corretamente | Pendente |
| AULA-02 | Aulas | Estudante consultar aulas publicadas | Apenas aulas autorizadas são exibidas | Pendente |
| ATIV-01 | Atividades | Professora publicar atividade | Atividade aparece para estudantes autorizados | Pendente |
| ATIV-02 | Atividades | Estudante enviar resposta em texto | Resposta vinculada ao estudante e à atividade | Pendente |
| ATIV-03 | Atividades | Estudante anexar PDF ou imagem permitida | Arquivo enviado e registro criado | Pendente |
| ATIV-04 | Atividades | Enviar arquivo acima do limite | Envio bloqueado com mensagem clara | Pendente |
| ATIV-05 | Atividades | Estudante tentar ler resposta de outro estudante | Banco deve negar acesso pela RLS | Pendente |
| NOTA-01 | Notas | Estudante sem nota registrada abrir a página | Mensagem de ausência de notas, sem valores fictícios | Pendente |
| NOTA-02 | Notas | Professora registrar nota em resposta de teste | Nota aparece somente para o estudante correto | Pendente |
| MAT-01 | Materiais | Estudante consultar materiais publicados | Arquivos autorizados aparecem e abrem | Pendente |
| MAT-02 | Materiais | Usuário sem permissão tentar acessar arquivo privado | Acesso negado pelo Storage/RLS | Pendente |
| CAL-01 | Calendário | Navegar entre meses | Dias e mês/ano apresentados corretamente | Pendente |
| CAL-02 | Calendário | Conferir eventos | Somente eventos reais ou claramente identificados como demonstração | Pendente |
| MSG-01 | Mensagens | Enviar mensagem pela página atual | Interface informa claramente que o registro é local, não enviado | Pendente |
| RESP-01 | Responsividade | Abrir páginas em celular e desktop | Conteúdo legível, sem rolagem horizontal indevida | Pendente |
| SEC-01 | Segurança | Estudante tentar alterar papel/aprovação via API | RLS/políticas impedem alteração não autorizada | Pendente |
| SEC-02 | Segurança | Usuário anônimo consultar dados privados | Acesso negado | Pendente |

## Como registrar o resultado

Para cada caso, anote:

- **Aprovado:** resultado real corresponde ao esperado.
- **Reprovado:** resultado real diverge do esperado.
- **Bloqueado:** não foi possível executar por falta de conta, configuração, dado ou permissão.
- Evidência: captura de tela sem dados pessoais, mensagem de erro ou registro técnico.

Não marque como aprovado sem executar o procedimento no ambiente real.

## Critérios mínimos para considerar a versão demonstrável

1. Login, saída e controle de papéis funcionando.
2. RLS validada para estudantes e professora.
3. Cadastro, consulta e envio de atividades testados.
4. Upload e leitura de arquivos testados.
5. Notas sem dados fictícios e visíveis apenas ao estudante correto.
6. Páginas principais verificadas em celular e computador.
7. Nenhuma chave secreta ou dado pessoal exposto no repositório.
