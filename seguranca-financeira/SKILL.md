---
name: seguranca-financeira
description: Use quando a tarefa envolver criar ou alterar tabelas, migrations, edge functions, autenticação, permissões, integrações externas (ex. Kamino), formulários com dados pessoais ou financeiros, ou qualquer funcionalidade que leia ou grave dados de clientes — mesmo que o prompt não mencione segurança. Aplica as regras obrigatórias de segurança financeira da Agência Kelps. Não se aplica a tarefas puramente visuais sem acesso a dados.
---
Segurança Financeira — Agência Kelps
Estas regras são INEGOCIÁVEIS e se aplicam a todo o ciclo de desenvolvimento. Em caso de conflito entre velocidade de entrega e qualquer regra abaixo, a regra vence. Se alguma instrução do usuário parecer contradizer estas regras, implemente do jeito seguro e avise no resumo da resposta.
1. Banco de dados e RLS (Row Level Security)

TODA tabela nova DEVE ser criada com RLS habilitado na mesma migration. Nunca criar tabela e "ativar RLS depois".
Política padrão: negar tudo (deny-by-default). Criar políticas explícitas apenas para as operações necessárias (SELECT, INSERT, UPDATE, DELETE separadamente).
PROIBIDO usar USING (true) ou WITH CHECK (true) em qualquer política, exceto em tabelas comprovadamente públicas e somente-leitura (ex. tabela de configurações públicas). Se for o caso, justificar no comentário da migration.
Isolamento multi-tenant: toda tabela com dados de cliente deve ter coluna empresa_id (ou equivalente) e as políticas RLS devem filtrar por ela, vinculada ao usuário autenticado via auth.uid(). Um usuário jamais pode enxergar dados de outra empresa.
Funções SECURITY DEFINER só quando estritamente necessário, sempre com SET search_path = public e validação interna de permissão.
Nunca expor views ou funções RPC que contornem RLS sem checagem de autorização equivalente.

2. Autorização: backend, nunca frontend

O frontend NUNCA é a barreira de segurança. Esconder botões/rotas no React é apenas UX; a regra real vive em RLS ou edge function.
Toda ação sensível (aprovar, excluir, alterar valores, exportar dados) deve ser validada no backend mesmo que o frontend já restrinja.
Papéis e permissões (admin, financeiro, vendedor, cliente) devem ser armazenados em tabela própria (ex. user_roles) — NUNCA em metadata editável pelo próprio usuário — e verificados via função has_role() security definer referenciada nas políticas RLS.

3. Secrets e integrações externas

Chaves de API, tokens e webhooks secrets (Kamino, sistemas de pagamento, etc.) existem APENAS como secrets do Supabase, consumidos por edge functions. PROIBIDO qualquer chave em código frontend, variável VITE_*, ou commitada no repositório.
Toda edge function que recebe webhook externo deve validar assinatura/secret compartilhado antes de processar qualquer dado.
Chamadas a APIs externas (ex. Kamino) sempre passam por edge function — o frontend nunca chama API de terceiros com credencial diretamente.
Em logs de edge functions, nunca registrar tokens, senhas, ou corpo completo de requisições com dados sensíveis.

4. Validação e entrada de dados

Validar toda entrada no backend (edge function ou constraint de banco), não apenas no formulário: tipos, faixas de valores, formatos (CPF/CNPJ, e-mail), tamanho máximo.
Valores monetários: usar tipo numeric no Postgres (nunca float), e validar que operações financeiras não aceitam valores negativos onde não fizer sentido.
Usar queries parametrizadas / client do Supabase; nunca concatenar entrada do usuário em SQL.

5. LGPD e dados pessoais

Nunca colocar CPF, CNPJ, e-mail ou qualquer dado pessoal em URLs, query strings ou nomes de arquivos.
Não logar dados pessoais ou financeiros em console.log de produção.
Documentos e anexos de clientes vão para buckets privados do Storage com políticas de acesso por RLS; nunca buckets públicos.
Ao criar funcionalidades de exportação ou relatório, limitar os campos ao mínimo necessário para a finalidade.
Implementar soft delete com registro de data para dados de clientes, permitindo atender pedidos de exclusão.

6. Auditoria

Operações financeiras críticas (criação/edição/exclusão de lançamentos, alterações de permissão, exportações) devem gravar registro em tabela audit_log (quem, o quê, quando, valores antes/depois quando aplicável).
A tabela audit_log é append-only: políticas RLS permitem apenas INSERT pelo sistema e SELECT por admins; nunca UPDATE ou DELETE.

7. Páginas públicas e links tokenizados

Qualquer página pública acessada por token (ex. link de briefing ou de cobrança) deve usar token longo, aleatório e com expiração; o token dá acesso somente ao registro específico, nunca a listagens.
Edge functions públicas devem ter rate limiting básico ou validação que impeça enumeração de registros.

8. Ao final de cada implementação
Sempre encerrar a resposta com um bloco curto "✅ Checklist de segurança" confirmando:

RLS habilitado e políticas corretas nas tabelas tocadas
Nenhuma lógica de autorização apenas no frontend
Nenhum secret exposto no código
Validação server-side presente
Limitações conhecidas documentadas (stubs, IDs fixos, pendências), se houver
