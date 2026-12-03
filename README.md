
# 🎓 Checklist ENEM 2027 — Plataforma Assaad

<p align="center">
  <strong>Uma plataforma interativa para organizar a preparação para o ENEM 2027.</strong>
  <br />
  Transforme o conteúdo programático em uma jornada de estudos visual, organizada e acompanhável.
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-Estrutura-orange?logo=html5&logoColor=white" />
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-Estilização-1572B6?logo=css3&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-Interatividade-F7DF1E?logo=javascript&logoColor=222" />
  <img alt="Google Drive" src="https://img.shields.io/badge/Google%20Drive-Integração-4285F4?logo=googledrive&logoColor=white" />
  <img alt="Status" src="https://img.shields.io/badge/Projeto-Em%20desenvolvimento-2ea44f" />
</p>

---

## ✨ Sobre o projeto

O **Checklist ENEM 2027 — Plataforma Assaad** é um projeto desenvolvido para facilitar a organização dos estudos e o acompanhamento da preparação para o Exame Nacional do Ensino Médio.

A proposta é reunir os conteúdos de diferentes áreas em um só lugar, permitindo que o estudante visualize os módulos, marque os tópicos concluídos e acompanhe seu progresso ao longo da preparação.

A interface foi construída para ser intuitiva, responsiva e agradável de utilizar, com identidade visual própria, ilustrações por matéria e recursos de interação.

## 🚀 Funcionalidades

- **10 áreas de estudo:** Matemática, Física, Química, Biologia, História, Geografia, Filosofia, Sociologia, Linguagens e Redação.
- **Checklist por tópico:** marque os conteúdos que já estudou.
- **Acompanhamento de progresso:** visualize a quantidade e a porcentagem de conteúdos concluídos, tanto no geral quanto por matéria.
- **Salvamento local:** as marcações ficam salvas automaticamente no navegador utilizado.
- **Busca de conteúdos:** encontre tópicos e matérias rapidamente.
- **Filtros de estudo:** visualize todos os conteúdos, apenas os pendentes ou os concluídos.
- **Módulos expansíveis:** abra ou recolha os módulos para organizar a visualização.
- **Aulas em vídeo:** acesso a links de aulas relacionados a módulos que possuem material indicado.
- **Área de Redação:** seção dedicada aos conteúdos e à organização das redações.
- **Google Drive:** integração preparada para conectar uma pasta e enviar arquivos de redação, após configurar as credenciais do Google Cloud.
- **Layout responsivo:** interface adaptável a diferentes tamanhos de tela.

## 🖥️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura e organização da página |
| CSS3 | Identidade visual, layout, responsividade e animações |
| JavaScript | Checklists, filtros, busca, progresso e interações |
| Google Identity Services | Autorização da conta Google |
| Google Picker API | Seleção da pasta do Google Drive |
| Google Drive API v3 | Envio dos arquivos de redação |

## 📚 Áreas de estudo

| Área | Conteúdos |
|---|---|
| Matemática | Aritmética, álgebra, funções, geometria, estatística e mais |
| Física | Mecânica, termologia, ondas, óptica, eletricidade e outros temas |
| Química | Atomística, ligações, estequiometria, orgânica, soluções e mais |
| Biologia | Citologia, genética, ecologia, fisiologia e outros temas |
| História | Conteúdos de História Geral e do Brasil |
| Geografia | Cartografia, geografia física, humana e atualidades geográficas |
| Filosofia | Pensadores, correntes filosóficas e ética |
| Sociologia | Sociedade, cultura, política e relações sociais |
| Linguagens | Interpretação, gêneros textuais, linguagem e literatura |
| Redação | Conteúdos de preparação e espaço para organizar redações |

## ⚙️ Como executar localmente

1. Faça o download ou clone este repositório.
2. Abra a pasta do projeto no **Visual Studio Code**.
3. Instale a extensão **Live Server**, caso ainda não tenha.
4. Abra o arquivo `index.html`.
5. Clique com o botão direito e selecione **Open with Live Server**.

> Execute por `http://localhost` ou `http://127.0.0.1` usando o Live Server. Evite abrir o arquivo diretamente por `file://`, especialmente para testar a autenticação e os recursos do Google.

## 📁 Estrutura do projeto

```text
Checklist-ENEM-2027/
├── index.html
├── style.css
├── script.js
├── config.js
└── images/
    └── subjects/
        ├── matematica.webp
        ├── fisica.webp
        ├── quimica.webp
        ├── biologia.webp
        ├── historia.webp
        ├── geografia.webp
        ├── filosofia.webp
        ├── sociologia.webp
        ├── linguagens.webp
        └── redacao.webp
```

## ☁️ Configuração opcional do Google Drive

A área de envio de redações depende de uma configuração própria no Google Cloud. O formulário e o fluxo de integração estão implementados no projeto, mas o envio só funcionará depois que as credenciais e as APIs forem configuradas corretamente.

1. Crie ou selecione um projeto no [Google Cloud Console](https://console.cloud.google.com/).
2. Ative a **Google Drive API** e a **Google Picker API**.
3. Configure a tela de consentimento OAuth e adicione sua conta como usuário de teste, se o aplicativo estiver em modo de teste.
4. Crie um ID do cliente OAuth 2.0 do tipo **Aplicativo da Web**.
5. Cadastre as origens JavaScript autorizadas, incluindo a origem utilizada pelo Live Server e, se publicar o site, o domínio HTTPS.
6. Crie uma chave de API e aplique restrições de API e de origem HTTP.
7. Preencha o arquivo `config.js` com o Client ID, a chave de API e o número do projeto correspondentes.
8. Na plataforma, acesse **Redação → Minhas redações**, conecte a pasta do Drive e selecione o arquivo para enviar.

**Atenção à segurança:** não inclua `client_secret`, senhas ou chaves privadas no código do navegador. As credenciais usadas no frontend são identificadores públicos e devem ter as restrições adequadas no Google Cloud. Evite publicar no GitHub um `config.js` preenchido com suas credenciais; mantenha uma cópia local e disponibilize apenas um arquivo de exemplo sem valores reais.

O fluxo atual aceita arquivos PDF, DOC, DOCX, JPG, PNG e WEBP, com limite de **5 MB por arquivo**. O envio é iniciado somente quando o usuário solicita a ação na interface.

## 💾 Como o progresso é salvo

As marcações do checklist são armazenadas no `localStorage` do navegador. Isso permite que o progresso permaneça disponível no mesmo navegador e dispositivo. Como o armazenamento é local, ele não sincroniza automaticamente entre computadores ou navegadores diferentes.

## 🎯 Objetivo

Este projeto também representa a aplicação prática de conhecimentos em desenvolvimento front-end, organização de interfaces, JavaScript e integração com serviços externos. Foi pensado para unir uma necessidade real de estudo a uma experiência digital simples e funcional.

## 👨‍💻 Desenvolvido por

**Matheus Allan**  
Desenvolvedor Front-End em formação | Estudante de Análise e Desenvolvimento de Sistemas e Engenharia de Software.

- GitHub: [@theuz-allan](https://github.com/theuz-allan)
- LinkedIn: [Matheus Allan](https://www.linkedin.com/in/matheusallan/)

---

<p align="center">
  Feito para transformar planejamento em constância. 💚
  <br />
  <strong>Checklist ENEM 2027 — Plataforma Assaad</strong>
</p>


## 💚 Uma homenagem e um propósito pessoal

Sou um admirador do trabalho do **Pedro Assaad** e da Plataforma Assaad. Este projeto nasceu da minha admiração pela plataforma e, principalmente, da minha necessidade de ter uma ferramenta que me ajudasse a organizar e acompanhar meus próprios estudos para o ENEM 2027.

Quero deixar claro que **não tenho a intenção de copiar, substituir ou me apropriar do trabalho de ninguém**. Minha proposta é desenvolver uma plataforma do meu jeito, com minhas próprias ideias, funcionalidades e identidade visual, utilizando como inspiração a experiência que admiro.

Também quero levar o nome do Pedro Assaad à frente neste projeto, como uma forma de reconhecimento e admiração pelo trabalho que me inspirou. Faço isso por iniciativa própria, sem pedir nada em troca, sem cobrar qualquer pessoa e sem intenção de obter vantagens sobre o trabalho de terceiros.

Meu objetivo é utilizar essa ferramenta na minha própria preparação e, se ela puder ajudar outras pessoas que não têm condições de pagar por plataformas ou recursos de estudo, ficarei muito feliz.

Acredito que o conhecimento deve ser acessível e que a tecnologia pode ajudar a transformar a educação.

**Este é um projeto independente, pessoal e sem fins lucrativos, desenvolvido com respeito, admiração e o propósito de compartilhar oportunidades de aprendizado.**

> Não quero tirar o mérito de ninguém. Quero aprender, desenvolver algo com minhas próprias mãos e, de alguma forma, contribuir para que mais pessoas tenham acesso a uma preparação organizada para o ENEM.

## 💚 Inspiração, reconhecimento e propósito

A inspiração inicial para este projeto veio do próprio **cronograma gratuito do ENEM 2027**, publicado e disponibilizado publicamente pela equipe da **Plataforma Assaad**:

📄 [Acessar o cronograma gratuito ENEM 2027 — Plataforma Assaad](https://lp.plataformaassaad.com.br/checklist-enem-2027/checklist-enem-2027.pdf)

**Este é um projeto pessoal, independente e sem fins lucrativos, inspirado em um material gratuito disponibilizado publicamente pela Plataforma Assaad. Não possui vínculo oficial, parceria ou endosso da Plataforma Assaad ou de Pedro Assaad.**

> A inspiração veio de um cronograma gratuito. A vontade de transformar essa ideia em uma ferramenta digital veio de mim.

