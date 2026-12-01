# Deploy no PythonAnywhere

Passo a passo para publicar o site numa conta gratuita do PythonAnywhere. Testado com Python 3.10 e 3.13.

Onde aparecer `USUARIO`, troque pelo seu usuário do PythonAnywhere.

## 1. Baixar o código

No PythonAnywhere: **Consoles → Bash**.

```bash
git clone https://github.com/Langsch/Hacknite.git
cd Hacknite
mkvirtualenv --python=python3.13 hacknite
pip install -r requirements.txt
```

O repositório precisa estar público, ou o `git clone` vai pedir usuário e um token do GitHub no lugar da senha.

## 2. Criar o `.env`

Ainda no console, dentro de `~/Hacknite`:

```bash
cp .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"
nano .env
```

Deixe o `.env` assim:

```
SECRET_KEY=<cole aqui o valor gerado pelo comando acima>
DATABASE_URL=sqlite:///hacknite.db
ADMIN_PASSWORD=<uma senha forte para a área da organização>
LOG_LEVEL=INFO
```

Para salvar no nano: `Ctrl+O`, `Enter` e `Ctrl+X`.

## 3. Criar o web app

Na aba **Web**:

1. **Add a new web app → Next → Manual configuration → Python 3.13**. Não escolha a opção "Flask", porque ela cria um projeto novo.
2. Na mesma página:
   - **Source code**: `/home/USUARIO/Hacknite`
   - **Working directory**: `/home/USUARIO/Hacknite`
   - **Virtualenv**: `hacknite`
3. Clique no link do **WSGI configuration file**, apague todo o conteúdo e deixe só:

```python
import sys

caminho = "/home/USUARIO/Hacknite"
if caminho not in sys.path:
    sys.path.insert(0, caminho)

from app import app as application
```

4. Em **Static files**, adicione: URL `/static/` e Directory `/home/USUARIO/Hacknite/static`.
5. Clique em **Reload** no topo da página e abra `https://USUARIO.pythonanywhere.com`.

Na primeira vez o banco é criado sozinho (`instance/hacknite.db`) com os dados de exemplo.

## Conferindo

- [ ] Home, Evento, Programação, Equipes, Inscrição e Contato abrem
- [ ] Fazer uma inscrição de teste e cancelar pelo código
- [ ] Entrar em `/admin` com a senha do `.env`
- [ ] O log está sendo gravado: `tail ~/Hacknite/logs/hacknite.log`

## Se der erro

- **Página "Something went wrong"**: veja o **Error log** na aba Web (o último erro fica no fim do arquivo).
- **`ModuleNotFoundError`**: o virtualenv não está configurado na aba Web ou falta `pip install -r requirements.txt` dentro dele (`workon hacknite`).
- **Site sem estilo**: confira o mapeamento de **Static files** do passo 3.

## Atualizando depois de um merge

```bash
cd ~/Hacknite
git pull
workon hacknite
pip install -r requirements.txt
```

Depois, **Reload** na aba Web. Se algum model tiver mudado, rode antes `flask --app app reset-db`. Esse comando apaga as inscrições e mensagens reais e volta para os dados de exemplo.
