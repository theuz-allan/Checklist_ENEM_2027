CHECKLIST ENEM 2027 — VERSÃO VISUAL + REDAÇÃO NO GOOGLE DRIVE

ESTRUTURA
- index.html: estrutura da página e bibliotecas do Google.
- style.css: layout, tipografia arredondada, responsividade e animações.
- script.js: matérias, progresso, aulas e integração de upload.
- config.js: credenciais públicas do projeto Google Cloud (você preenche).
- images/subjects/: ilustrações individuais das 10 matérias.

ABRIR NO VS CODE
1. Extraia o ZIP.
2. Abra a pasta Checklist_ENEM_2027_VSCode no VS Code.
3. Instale a extensão Live Server (se ainda não tiver).
4. Clique com o botão direito em index.html e escolha Open with Live Server.
   Não use file://; o login Google precisa de uma origem http:// ou https:// autorizada.

ATIVAR O ENVIO AUTOMÁTICO PARA O GOOGLE DRIVE
O formulário está pronto, mas o Google exige credenciais OAuth/API do proprietário da conta. O upload NÃO funciona até você completar esta configuração. Não coloque senha nem client_secret no site.

1. Abra https://console.cloud.google.com/ e crie um projeto.
2. Em APIs e serviços > Biblioteca, ative Google Drive API e Google Picker API.
3. Em APIs e serviços > Credenciais, crie uma chave de API. Restrinja-a à Google Picker API (e Drive API, se necessário) e à origem do seu site. A documentação recomenda adicionar também https://docs.google.com/* às restrições de site usadas pelo Picker.
4. Em Google Auth Platform, configure a tela de consentimento OAuth. Para uso pessoal em modo de teste, adicione sua conta Google como usuário de teste.
5. Crie um ID do cliente OAuth 2.0 do tipo Aplicativo da Web. Em Origens JavaScript autorizadas, adicione a origem local que o Live Server mostrar (ex.: http://127.0.0.1:5500 ou http://localhost:5500). Quando publicar, adicione também a origem HTTPS do seu domínio.
6. Copie o ID do cliente, a chave de API e o número do projeto Google Cloud.
7. Abra config.js e substitua os três valores COLE_... pelos seus dados. DEFAULT_DRIVE_FOLDER_ID já contém a pasta que você enviou.
8. Salve e atualize o site. Entre na aba Redação > Minhas redações > Conectar pasta do Drive. Faça login e selecione no seletor Google a pasta cujo link foi enviado; a seleção fica salva neste navegador.
9. Selecione um PDF, DOC, DOCX ou imagem (até 5 MB) e clique em Enviar para o Drive. O site mostra o link do arquivo quando o Drive confirmar o envio.

IMPORTANTE SOBRE SEGURANÇA E PRIVACIDADE
- O fluxo usa OAuth do Google e o escopo drive.file (acesso limitado a arquivos/pastas escolhidos pelo usuário).
- O token de acesso fica apenas na memória da página e não é salvo no localStorage.
- Client ID e chave de API são identificadores públicos; nunca coloque client_secret, senha ou chave privada no JavaScript.
- A API Key deve ser restringida por origem e por API no Google Cloud.
- O botão só envia quando você solicita explicitamente. Não existe envio oculto/automático em segundo plano.
- Upload direto é feito pela Drive API v3; multipart é usado para arquivos pequenos. O limite desta versão é 5 MB por arquivo.

PASTA DO DRIVE INFORMADA
https://drive.google.com/drive/folders/1D4tX2g2TkKJKlZrhyH7DrUJud-ez0teu?usp=sharing

DOCUMENTAÇÃO OFICIAL
- Configuração do Google Picker: https://developers.google.com/workspace/drive/picker/guides/web-picker?hl=pt-br
- Modelo de token OAuth: https://developers.google.com/identity/oauth2/web/guides/use-token-model?hl=pt-br
- Upload pela Drive API: https://developers.google.com/workspace/drive/api/guides/manage-uploads?hl=pt-br

PROGRESSO
As marcações continuam usando a mesma chave localStorage da versão anterior: assaad-enem-2027-progress-v1. No mesmo navegador, as marcações antigas devem permanecer.
