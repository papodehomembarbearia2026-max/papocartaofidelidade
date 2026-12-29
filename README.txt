PAPO DE HOMEM BARBEARIA — CARTÃO DE INDICAÇÃO

O que este projeto faz
- Painel administrativo com login Firebase.
- Cadastro de nome e WhatsApp.
- Gera código aleatório curto para o link individual (?c=CODIGO).
- Guarda os dados no Firestore.
- Cliente consulta o cartão sem login.
- Administrador adiciona até 5 indicações e pode remover uma indicação lançada por engano.
- Atualização em tempo real: o cartão do cliente e o painel refletem a alteração imediatamente, sem recarregar a página.
- Ao chegar a 5, o cartão mostra o prêmio de 1 mês de cortes grátis.

IMPORTANTE
Este projeto ainda não está publicado e não funcionará até você criar/configurar o projeto Firebase. O domínio também ainda não existe. O link temporário será o endereço fornecido pela hospedagem + ?c=CODIGO.

CONFIGURAÇÃO RÁPIDA
1. Entre em https://console.firebase.google.com/ e crie um projeto.
2. No projeto, adicione um aplicativo Web (ícone </>) e copie a configuração firebaseConfig.
3. No Authentication > Sign-in method, habilite Email/Password.
4. Em Authentication > Users, adicione o e-mail e a senha do administrador. Abra o usuário e copie o UID.
5. Em Firestore Database, crie o banco de dados.
6. Abra index.html e substitua os valores COLE_SUA_API_KEY, SEU_PROJETO e COLE_SEU_APP_ID pela configuração copiada.
7. Abra Firestore > Rules e cole o conteúdo de firestore.rules, substituindo COLE_AQUI_O_UID_DO_ADMIN pelo UID do administrador. Publique as regras.
8. Hospede index.html em Firebase Hosting ou outro host estático com HTTPS. O Firebase Hosting pode fornecer um endereço gratuito *.web.app.

TESTE
- Abra o endereço publicado sem parâmetros: aparece o login administrativo.
- Entre com o usuário criado no Firebase.
- Cadastre nome e WhatsApp, gere o cartão e copie o link.
- Abra o link em outro celular/navegador para conferir o cartão.
- No painel, clique em +1 indicação para validar cada indicação.

OBSERVAÇÕES DE SEGURANÇA E OPERAÇÃO
- O WhatsApp fica na coleção privada clients e não é exibido na página pública do cartão.
- O código aleatório de 9 caracteres é usado no link em vez do telefone, para não expor o número do cliente.
- O cartão público pode ser visualizado por qualquer pessoa que tenha o link. Não coloque informações sensíveis nele.
- A regra do Firestore restringe alterações aos dados do UID administrador configurado. Não compartilhe a senha administrativa.
- O código não registra automaticamente quem foi indicado. A equipe confirma a indicação e clica em +1 indicação.
- Antes de divulgar, teste criação, leitura e atualização com dois navegadores.
