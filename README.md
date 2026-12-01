# HackNite 2026

Site do hackathon HackNite 2026 (UFF), feito em Flask. Trabalho 2 da disciplina Introdução ao Web Avançado (2026-2), que transforma o site estático do Trabalho 1 em uma aplicação com banco de dados.

**Aplicação no ar:** _a preencher (link do PythonAnywhere)_

## Grupo

**Nome do grupo:** _a preencher_

| Integrante | GitHub | Parte |
|---|---|---|
| Rafael Langsch | `Langsch` | Infraestrutura (estrutura do projeto, layout base, configuração, log, área da organização), revisão final, guia do usuário e deploy |
| Ananias Neto | `Ananiasneto` | Inscrições |
| João Vitor | `jvsb19` | Equipes |
| Victor Cruz | `VictorCCruz1` | Programação |
| João Victor de Oliveira Costa | `CreatorJota` | Contato |

Descrição de cada parte em [`docs/tarefas/`](docs/tarefas/).

## Organização da aplicação

```
Hacknite/
├── app.py              cria o app Flask, configura o log, registra os blueprints e trata erros 404/500
├── config.py           lê as configurações do arquivo .env (python-dotenv)
├── extensions.py       instâncias do SQLAlchemy (db) e do CSRFProtect
├── seed.py             dados de exemplo inseridos quando o banco está vazio
├── requirements.txt
├── .env.example        modelo do .env (o .env de verdade não vai para o git)
│
├── models/             tabelas (SQLAlchemy)
│   ├── equipe.py           Trilha e Equipe
│   ├── participante.py     Participante
│   ├── atividade.py        Atividade (programação)
│   └── mensagem.py         Mensagem (contato)
│
├── forms/              formulários (Flask-WTF)
│   ├── inscricao.py        InscricaoForm
│   ├── equipe.py           EquipeForm
│   ├── atividade.py        AtividadeForm
│   ├── contato.py          ContatoForm
│   └── admin.py            LoginForm
│
├── rotas/              um blueprint por área do site
│   ├── principal.py        Home e página do evento
│   ├── inscricoes.py       inscrição, consulta e cancelamento
│   ├── equipes.py          lista, detalhe e criação de equipes
│   ├── programacao.py      programação pública e edição pela organização
│   ├── contato.py          formulário de contato e leitura das mensagens
│   └── admin.py            login da organização e decorator admin_requerido
│
├── templates/          páginas (Jinja2)
│   ├── base.html           layout com navbar e rodapé
│   ├── _macros.html        macros campo(), breadcrumb() e botao_post()
│   ├── index.html, evento.html, erro.html
│   ├── admin/              login e painel da organização
│   └── inscricoes/, equipes/, programacao/, contato/
│
├── static/             CSS e JavaScript
├── trabalho1/          site estático entregue no Trabalho 1 (referência)
└── docs/               enunciado, tarefas, guia de contribuição e deploy
```

Arquivos gerados ao rodar (fora do git): `instance/hacknite.db` (banco SQLite) e `logs/hacknite.log` (log).

## Como executar

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python app.py                     # http://127.0.0.1:5000
```

Para apagar e recriar o banco com os dados de exemplo: `flask --app app reset-db`.

A publicação no PythonAnywhere está descrita em [`docs/deploy.md`](docs/deploy.md).

## Guia do usuário

O site tem duas áreas: a parte pública, para quem quer participar do hackathon, e a área da organização, protegida por senha.

### Conhecendo o evento

- **Home**: apresenta o HackNite, mostra quantos inscritos, equipes e trilhas existem no momento e lista as trilhas de desafio.
- **Evento → Sobre o evento**: descreve as trilhas, as regras, os patrocinadores e a premiação. Cada trilha tem um link para ver as equipes dela.
- **Evento → Programação**: cronograma do hackathon separado por dia (sexta e sábado), com horário, atividade e local.

### Criando uma equipe

1. Acesse **Evento → Equipes** e clique em **Criar equipe**.
2. Informe o nome da equipe, escolha a trilha e, se quiser, descreva a ideia.
3. Clique em **Criar equipe**. Você é levado direto para a inscrição com a equipe já selecionada.

Não é possível criar duas equipes com o mesmo nome. Cada equipe aceita até 5 integrantes.

### Encontrando uma equipe

Em **Evento → Equipes** aparecem todas as equipes, com a trilha e o número de vagas. Os botões no topo filtram por trilha. Em **Ver equipe** aparecem a descrição e os integrantes (só o primeiro nome e o curso). Se ainda houver vaga, o botão **Entrar nesta equipe** abre a inscrição com a equipe escolhida.

### Fazendo a inscrição

1. Clique em **Inscreva-se** (no topo de qualquer página) ou em **Inscrição**.
2. Preencha nome, e-mail, curso, instituição e nível de experiência.
3. Escolha uma equipe ou deixe **Ainda não tenho equipe**. Equipes completas não aceitam novas inscrições.
4. Marque **Li e aceito as regras do evento** e clique em **Confirmar inscrição**.

Se algum campo estiver errado, a mensagem aparece embaixo dele. Cada e-mail só pode ser inscrito uma vez.

Depois de confirmar, aparece a página **Sua inscrição** com um **código de 10 caracteres**. Guarde esse código (ou o link da página): ele é a única forma de consultar ou cancelar a inscrição.

### Consultando ou cancelando a inscrição

1. Em **Inscrição**, use o quadro **Já se inscreveu?**, digite o código e clique em **Consultar inscrição**.
2. Na página da inscrição, **Cancelar inscrição** apaga os dados depois de pedir confirmação.

Para trocar de equipe ou corrigir algum dado, cancele e faça a inscrição de novo.

### Falando com a organização

1. Acesse **Contato**.
2. Preencha nome, e-mail, assunto e a mensagem (de 10 a 1000 caracteres).
3. Clique em **Enviar mensagem**. A resposta chega pelo e-mail informado.

O link **Quero patrocinar**, na página do evento, já abre o contato com o assunto "Quero patrocinar".

### Área da organização

1. Clique em **Organização**, no rodapé, e entre com a senha definida no `.env` (`ADMIN_PASSWORD`).
2. No painel há duas opções:
   - **Programação**: lista as atividades. **Nova atividade** cadastra uma atividade (dia, horário, título, local e descrição opcional), **Editar** altera e **Remover** apaga, sempre com confirmação. As mudanças aparecem na hora na página pública de programação.
   - **Mensagens**: mostra as mensagens do contato, com as não lidas primeiro e o selo **Nova**. **Marcar como lida** e **Marcar como não lida** organizam a caixa, **Remover** apaga e o e-mail do remetente é um link para responder.
3. Para sair, use **Sair** no painel.

Sem login, qualquer endereço da área da organização leva para a tela de senha.
