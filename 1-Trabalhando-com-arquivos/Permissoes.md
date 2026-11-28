# Usuários, Grupos e Privilégios (`passwd`, `su`, `useradd`, `userdel`, `chsh`)

Comandos voltados para a visualização de grupos do sistema, gerenciamento de senhas, criação/remoção de contas e troca de sessão de usuário no terminal (testados em distribuição **Ubuntu**).

## Consulta de Grupos e Troca de Sessão (`cat`, `passwd`, `su`)

### `cat /etc/group`

O comando `cat` (*Concatenate*) lê e exibe todo o conteúdo de um arquivo diretamente no terminal. Ao apontar para `/etc/group`, ele lista todos os **grupos de usuários** cadastrados no sistema, mostrando o nome do grupo, o ID numérico (GID) e os usuários que pertencem a cada um.

```bash
cat /etc/group
```

### `sudo passwd root`

Permite definir ou alterar a senha do superusuário (`root`), executando o comando `passwd` com privilégios elevados (`sudo`).

* **Contexto no Ubuntu:** Por padrão, distribuições baseadas em Ubuntu vêm com a conta `root` desabilitada/bloqueada por questões de segurança, incentivando o uso do `sudo` no dia a dia. Ao rodar `sudo passwd root` e cadastrar uma senha, você ativa o login direto como `root`.

```bash
sudo passwd root
```

### `su testeserver`

O comando `su` (*Switch User*) permite trocar o usuário ativo na sessão atual do terminal — neste exemplo, alternando para o usuário `testeserver`.

* **Dica:** Se você estiver logado como `root`, a troca para um usuário comum como `testeserver` ocorre sem pedir senha. Caso contrário, será solicitada a senha do usuário de destino. Para voltar ao usuário anterior, basta digitar `exit`.

```bash
su testeserver
```

---

## Criação, Edição e Remoção de Usuários (`useradd`, `chsh`, `userdel`)

> **Nota sobre privilégios:** Os comandos abaixo exigem permissões de administrador (rodar como `root` ou prefixados com `sudo`).

### `useradd pedro`

Cria uma nova conta de usuário chamada `pedro` com as configurações mínimas padrão do sistema.

* **Atenção no Ubuntu/Debian:** Diferente do comando interativo `adduser`, o `useradd` puro **não cria** automaticamente o diretório pessoal (`/home/pedro`), não define uma senha e geralmente atribui o shell básico `/bin/sh` em vez do `/bin/bash`.

```bash
useradd pedro
```

### `useradd pedro -m -c "Pedro Nascimento"`

Cria o usuário `pedro` adicionando opções importantes:
* **`-m`** (*create home*): Cria automaticamente o diretório pessoal do usuário em `/home/pedro`.
* **`-c "Pedro Nascimento"`** (*comment*): Adiciona uma descrição ou o nome completo do usuário no campo de comentários do arquivo `/etc/passwd`.

```bash
useradd pedro -m -c "Pedro Nascimento"
```

### `useradd pedro -m -c "Pedro Nascimento" -s /bin/bash`

Cria o usuário `pedro` de forma completa em um único comando, unindo a criação da pasta pessoal (`-m`), o nome completo (`-c`) e definindo explicitamente o **Bash** (`-s /bin/bash`) como interpretador de comandos padrão.

```bash
useradd pedro -m -c "Pedro Nascimento" -s /bin/bash
```

### `chsh -s /bin/bash pedro`

O comando `chsh` (*Change Shell*) altera o interpretador de comandos (*shell*) padrão de um usuário já existente — neste caso, mudando o shell do usuário `pedro` para `/bin/bash` (`-s` / *shell*).

```bash
chsh -s /bin/bash pedro
```

### `userdel -f pedro`

Remove a conta do usuário `pedro` do sistema (*User Delete*). A opção **`-f`** (*force*) força a remoção da conta mesmo que o usuário ainda esteja logado no sistema, mas **mantém** o diretório pessoal (`/home/pedro`) e os arquivos dele intactos.

```bash
userdel -f pedro
```

### `userdel -r -f pedro`

Remove completamente a conta do usuário `pedro` de forma forçada (`-f`) e **recursiva** (`-r` / *remove*), apagando também o seu diretório pessoal (`/home/pedro`) e a caixa de e-mails local.

```bash
userdel -r -f pedro
```