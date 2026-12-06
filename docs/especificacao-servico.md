# THE CODE MASHERS: especificação do serviço

Versão: 0.1 (rascunho para revisão)
Data: 2026-12-04
Responsáveis: Rui (produto e hospedagem), colaborador (a definir)

Este documento registra o que o serviço precisa fazer antes da implementação. Onde ainda há dúvida sobre a hospedagem, o item aparece em **Verificar** ou **Decisão em aberto**.

---

## 1. Visão geral

Loja de plugins, templates e scripts para softwares de vídeo e motion design. Roda no servidor compartilhado da Host Machine (plano de 41 GB), sem serviços externos obrigatórios na primeira fase.

Quatro tipos de usuário:

| Papel | O que faz |
|---|---|
| Visitante | Navega pela lista e pelas páginas dos plugins. Pode baixar um plugin gratuito informando e-mail. |
| Comprador | Usuário cadastrado. Baixa direto pelo painel e gerencia licenças. |
| Desenvolvedor | Usuário cadastrado que envia plugins e templates próprios, acompanha vendas e downloads. |
| Administrador | Revisa envios, gerencia usuários, pedidos, repositório e eventos de segurança. |

Um mesmo usuário pode ser comprador e desenvolvedor.

---

## 2. Infraestrutura na Host Machine

### Premissas

- Hospedagem compartilhada Linux, com acesso via painel e, se disponível, SSH.
- Aplicação em PHP, com MySQL para o banco de dados.
- Armazenamento total de 41 GB, incluindo site, banco, backups e pacotes de plugins.
- E-mail transacional pelo SMTP da própria hospedagem, ou por um serviço externo se o SMTP tiver limite baixo.

### Verificar no painel antes de implementar

| Item | Por que importa | Status |
|---|---|---|
| Versão do PHP disponível (ideal: 8.2 ou superior) | Define sintaxe, `password_hash` com Argon2id e `sodium` | Pendente |
| Extensão `sodium` (libsodium) | Criptografia e assinatura Ed25519 | Pendente |
| Extensão `openssl` | Criptografia AES-256-GCM | Pendente |
| MySQL ou MariaDB, versão e limite de tamanho do banco | Modelagem e backups | Pendente |
| Diretório fora do `public_html` | Armazenar pacotes de plugins sem acesso direto pela web | Pendente |
| Cron jobs | Limpeza de links expirados, envio de e-mails em fila, backups | Pendente |
| SMTP: limite diário de envio e se permite autenticação | Links de download por e-mail | Pendente |
| SSL grátis (Let's Encrypt) e HTTPS forçado | Obrigatório para login e downloads | Pendente |
| SSH e Git no servidor | Deploy a partir do repositório | Pendente |
| Limites de processo e memória (ex.: `memory_limit`, `max_execution_time`) | Upload de arquivos grandes | Pendente |

### Limite de armazenamento

O espaço de 41 GB precisa cobrir site, banco, pacotes e backups. Plugins costumam ter poucos MB, então o limite só pesa com muitos arquivos grandes. Regra: **pacotes ficam no servidor até 15 GB**. Acima disso, a fase 2 prevê um bucket externo (Cloudflare R2 ou Backblaze B2) só para os arquivos.

---

## 3. Estrutura de rotas

Convenção: rotas públicas em minúsculas, painéis sob prefixo próprio.

### Públicas

| Rota | Função | Acesso |
|---|---|---|
| `/` | Tela inicial: lista de plugins | Público |
| `/plugins/{slug}` | Página individual do plugin (galeria, avaliação, comentários, painel de download) | Público |
| `/plugins/{slug}/baixar` | Inicia o download: direto se logado, ou pede e-mail se visitante | Público |
| `/download/{token}` | Entrega o arquivo quando o token é válido | Token assinado |
| `/cadastro` | Criar conta | Público |
| `/entrar` | Login | Público |
| `/verificar-email/{token}` | Confirma o e-mail | Token assinado |
| `/recuperar-senha` e `/redefinir-senha/{token}` | Recuperação de senha | Público / token |
| `/termos`, `/contato` | Páginas institucionais | Público |

### Painel do usuário (comprador e desenvolvedor)

| Rota | Função |
|---|---|
| `/conta/biblioteca` | Plugins adquiridos, com status de atualização e botão de download |
| `/conta/compras` | Histórico de pedidos e comprovantes |
| `/conta/licencas` | Chaves de licença, ativações por máquina, revogação |
| `/conta/downloads` | Histórico de downloads |
| `/conta/notas-fiscais` | Notas emitidas (quando a integração fiscal estiver ativa) |
| `/conta/dados` | Dados cadastrais |
| `/conta/seguranca` | Senha, 2FA, sessões ativas |
| `/dev/enviar` | Enviar novo plugin ou template (formulário em etapas) |
| `/dev/plugins` | Meus plugins: rascunho, em revisão, publicado, rejeitado |
| `/dev/vendas` | Vendas e downloads por plugin |
| `/dev/repasses` | Saldo e repasses |
| `/dev/docs` | Documentação para desenvolvedores |

### Administração

| Rota | Função |
|---|---|
| `/admin` | Visão geral: receita, pedidos, desenvolvedores ativos, pendências, bloqueios |
| `/admin/revisao` | Fila de revisão com verificações automáticas |
| `/admin/plugins` | Todos os plugins, com publicar, despublicar e editar |
| `/admin/desenvolvedores` | Aprovação e suspensão de desenvolvedores |
| `/admin/pedidos` | Pedidos e status de pagamento |
| `/admin/reembolsos` | Solicitações e reembolsos |
| `/admin/usuarios` | Usuários, bloqueio e redefinição |
| `/admin/repositorio` | Armazenamento, chaves, rotação e integridade |
| `/admin/seguranca` | Eventos de segurança, tentativas de login e downloads bloqueados |
| `/admin/configuracoes` | Parâmetros gerais, e-mail, limites de download |

Todas as rotas de `/admin` exigem papel de administrador e 2FA obrigatório.

---

## 4. Fluxos principais

### 4.1 Cadastro

1. Usuário informa nome, e-mail e senha.
2. Sistema grava o usuário como **não verificado** e envia e-mail com link de confirmação (válido por 24 horas).
3. Ao confirmar, a conta fica ativa e o usuário entra no painel.
4. Senha: mínimo 10 caracteres, verificação contra listas de senhas vazadas quando possível. Hash com Argon2id (ou bcrypt, se o servidor não tiver Argon2id).

### 4.2 Login e sessão

- Sessão em cookie `HttpOnly`, `Secure` e `SameSite=Lax`, com expiração de 7 dias e renovação por atividade.
- 2FA por TOTP (app autenticador) é opcional para compradores e **obrigatório para administradores e desenvolvedores**.
- Após 5 tentativas falhas, bloqueio temporário de 15 minutos por conta e por IP. A tentativa aparece em `/admin/seguranca`.

### 4.3 Envio de plugin (desenvolvedor)

1. Formulário em etapas: detalhes, arquivo, mídia, preço e termos (layout já definido).
2. Upload do `.zip` ou `.aex`, até o limite configurado (ex.: 200 MB).
3. Servidor calcula SHA-256, assina o pacote com Ed25519 e guarda a assinatura.
4. Verificações automáticas: tipo de arquivo real (não só a extensão), tamanho, presença de arquivos executáveis suspeitos, comparação com hashes já conhecidos.
5. Estado vira **em revisão**. O administrador aprova, pede mudanças ou rejeita.
6. Ao aprovar, a página do plugin é gerada a partir do modelo validado (mesmo layout do plugin VarStroke).

### 4.4 Download pela tela do plugin

**Usuário logado:**
1. Clica em *Baixar*.
2. Sistema confere se a licença está ativa e se o plugin está publicado.
3. Gera um token de download (validade de 15 minutos, uso único) e registra o evento.
4. Entrega o arquivo em `/download/{token}`.

**Visitante (sem cadastro), com duplo aceite (decisão adotada):**
1. Clica em *Baixar*.
2. Informa o e-mail e resolve o captcha (Cloudflare Turnstile).
3. O sistema grava um pedido pendente, com validade de 30 minutos, e envia um e-mail com link de confirmação de uso único. A tela mostra apenas "Verifique seu e-mail", sem revelar se o endereço já existe.
4. Ao clicar no link de confirmação, o sistema marca o e-mail como verificado, cria a conta automaticamente (sem senha, com login por link) e gera o token de download.
5. O download começa na própria página. Um segundo e-mail traz o link como cópia: validade de 24 horas e até 3 usos.
6. O e-mail convida o visitante a definir uma senha, para acessar a biblioteca.
7. Limites: 5 pedidos por e-mail por dia e 10 por IP por hora.

**Plugin pago:** o fluxo de download só libera depois da confirmação do pagamento (ver 4.6). Fora de escopo da primeira fase, mas a estrutura já considera esse estado.

### 4.5 Biblioteca e licenças

- A biblioteca lista os plugins com licença ativa e a versão instalada.
- Atualizações aparecem como "nova versão disponível".
- Licença por usuário ou por máquina, conforme o plugin. Cada ativação é registrada, e o comprador pode revogar uma máquina.

### 4.6 Compra (fase 2)

- Checkout pelo Mercado Pago (Pix e cartão) ou Stripe.
- O sistema nunca recebe dados de cartão.
- Um endpoint de webhook recebe a confirmação, valida a assinatura da plataforma e só então cria a licença e libera o download.

---

## 5. Armazenamento e criptografia dos plugins

### Camadas

| Camada | Tecnologia | Objetivo |
|---|---|---|
| Local do arquivo | Diretório fora do `public_html`, sem acesso direto pela web | Impede download sem passar pelo sistema |
| Criptografia em repouso | AES-256-GCM, com uma chave por arquivo (envelope encryption) | Protege os pacotes se o servidor for comprometido |
| Chave mestra | Arquivo de configuração fora do `public_html`, com permissão 600, fora do repositório | Chave nunca vai para o Git |
| Integridade | SHA-256 do pacote original, guardado no banco | Confirma que o arquivo entregue é o aprovado |
| Assinatura | Ed25519 (libsodium) | Prova a origem do pacote e permite verificação pelo usuário |
| Links de download | Token HMAC-SHA256 com validade e número de usos | Impede compartilhamento de links longos |
| Marca d'água (opcional) | Identificador do comprador gravado no pacote | Ajuda a rastrear vazamentos |

### Gestão de chaves

- Chave mestra gerada uma vez, guardada em dois lugares: no servidor e em cofre pessoal (gerenciador de senhas) do responsável.
- Rotação anual, ou imediata em caso de suspeita. A rotação recriptografa os arquivos em lote.
- Backups do banco e dos arquivos cifrados ficam em local separado (ex.: download manual para o computador, ou bucket externo na fase 2).

### Limites reconhecidos

Nenhum sistema impede que um comprador copie um arquivo que já baixou. O esquema limita o acesso, registra quem baixou e permite reagir rápido a um vazamento.

---

## 6. Modelo de dados (resumo)

| Tabela | Campos principais |
|---|---|
| `users` | id, nome, e-mail (único), senha_hash, papel (buyer, dev, admin), verificado_em, 2fa_secret, criado_em |
| `sessions` | id, user_id, expira_em, ip, user_agent |
| `email_verifications` | id, user_id, token_hash, expira_em, usado_em |
| `plugins` | id, slug (único), nome, descricao_curta, descricao_completa, categoria, status (rascunho, em_revisao, publicado, rejeitado, despublicado), dev_id, preco, moeda, criado_em |
| `plugin_versions` | id, plugin_id, versao, arquivo_path, sha256, assinatura, tamanho, min_ae, status, criado_em |
| `plugin_media` | id, plugin_id, tipo (imagem, video), origem, provedor, id_externo, ordem |
| `comments` | id, plugin_id, user_id, nota (1–5), texto, status (publicado, oculto), criado_em |
| `orders` | id, user_id ou email_visitante, plugin_id, valor, status (pendente, pago, reembolsado), provedor, provedor_ref, criado_em |
| `licenses` | id, order_id, user_id, plugin_id, chave_hash, tipo (usuario, maquina), limite_maquinas, revogada_em |
| `license_activations` | id, license_id, identificador_maquina, criado_em, revogado_em |
| `download_tokens` | id, plugin_version_id, user_id ou email, token_hash, expira_em, usos_restantes |
| `download_logs` | id, token_id, plugin_version_id, ip, user_agent, status, criado_em |
| `audit_logs` | id, user_id, acao, alvo, ip, detalhes, criado_em (somente inserção) |

Chaves de licença e tokens são guardados como hash. O valor original só aparece uma vez, no momento da criação, ou quando o usuário revela com a senha.

---

## 7. Segurança

- HTTPS obrigatório, com HSTS.
- Cabeçalhos: `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, `Frame-Options` ou `frame-ancestors`.
- Consultas com PDO e parâmetros vinculados. Nenhuma string SQL montada com dados do usuário.
- Escape de saída em todos os campos (nomes, comentários, descrições).
- Proteção CSRF em todos os formulários e ações que alteram dados.
- Limite de requisições em login, cadastro, solicitação de download e envio de comentários.
- Upload validado por tipo real do arquivo, com tamanho máximo e pasta isolada.
- Logs de auditoria só de inserção, incluindo ações do administrador.
- Backups diários do banco, com teste de restauração mensal.
- Mensagens de erro genéricas para o usuário; detalhes só nos logs.

---

## 8. E-mail

- Remetente com domínio próprio, com registros SPF, DKIM e DMARC configurados.
- Modelos: confirmação de cadastro, redefinição de senha, link de download, notificação de revisão e compra.
- Envio em fila pelo cron, para não travar a página.
- Se o SMTP da hospedagem tiver limite baixo, usar serviço transacional (Brevo ou Amazon SES) com o mesmo código.

---

## 9. Painéis: funções previstas

As telas de referência já estão no repositório (`layouts/`). Cada função abaixo deve ter rota, dados e teste.

**Painel do usuário:** biblioteca, compras, licenças, downloads, notas fiscais, dados cadastrais, segurança (senha, 2FA, sessões), e para desenvolvedores: enviar, meus plugins, vendas, repasses, documentação.

**Painel do administrador:** visão geral com indicadores, fila de revisão, plugins, desenvolvedores, pedidos, reembolsos, usuários, repositório (espaço, chaves, integridade), eventos de segurança e configurações.

---

## 10. Fases

| Fase | Entrega | Critério de aceite |
|---|---|---|
| 0 | Verificar a hospedagem (seção 2), definir stack PHP | Lista de verificação preenchida |
| 1 | Base: cadastro, verificação de e-mail, login, sessão, 2FA, banco e migrações | Usuário cadastra, confirma e entra |
| 2 | Catálogo: tela inicial e páginas de plugin lendo do banco | Plugins publicados aparecem sem edição manual |
| 3 | Envio e revisão de plugins, com assinatura e criptografia | Pacote aprovado é entregue só por token |
| 4 | Download: logado e por e-mail para visitante | Link expira e limita usos; log registrado |
| 5 | Painéis do usuário, desenvolvedor e administrador | Todas as funções da seção 9 funcionando |
| 6 | Pagamentos (Mercado Pago ou Stripe), licença e reembolso | Pedido pago libera download; webhook validado |
| 7 | Comentários, avaliações e moderação | Comentário aparece após aprovação |

---

## 11. Decisões em aberto

1. **Pagamento:** Mercado Pago ou Stripe? Pix é prioridade para o público brasileiro.
2. **Plugins pagos no fluxo de visitante:** o visitante paga sem conta, ou a compra exige cadastro? Recomendação: exigir cadastro para compra, e manter e-mail só para gratuitos.
3. **Limite de tamanho por pacote:** 200 MB é suficiente?
4. **Papel de desenvolvedor:** qualquer usuário pode enviar, ou só após aprovação do cadastro de desenvolvedor? Recomendação: aprovação.
5. **Emissão de nota fiscal:** agora ou depois? Afeta o módulo de notas fiscais.
6. **Stack PHP:** puro, ou um micro-framework (ex.: Slim)? Recomendação: Slim, pela organização de rotas e middleware, desde que a hospedagem permita Composer.

---

## 12. Glossário

- **Token:** texto aleatório e assinado que autoriza uma ação por tempo limitado.
- **Envelope encryption:** cada arquivo recebe uma chave própria, e essa chave é protegida por uma chave mestra.
- **Webhook:** aviso enviado pelo serviço de pagamento quando o status de um pedido muda.
- **Ed25519:** algoritmo de assinatura digital, que prova a origem e a integridade de um arquivo.
