# Changelog — Premium Invites Studio

## v1.5
- Novo campo de RSVP: 0 a 20 acompanhantes adicionais (1 a 21 pessoas por confirmação).
- Painel exclusivo por URL com token aleatório e hash salvo no Supabase, sem login por e-mail para a cliente.
- Painel e exportações separados em Acompanhantes / Total de Pessoas.
- E-mail opcional por evento, com campo `v_ativo := true/false` no SQL 03; corpo do e-mail com atualização e CSV completo anexo quando habilitado.
- Secrets de envio no Supabase, sem credenciais privadas no frontend; envio em segundo plano para não atrapalhar o convidado.
- SQL 04 para link privado por cliente (rotacionar chave revoga link antigo).
- Master inclui álbum V6 para testes, preview WhatsApp via Jekyll, áudio acionado no primeiro toque e instruções para novos convites.

## v1.4.1
- RSVP com lista, controle de duplicações por navegador e correção de áudio iPhone.
