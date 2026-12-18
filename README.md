# Auditoria de Senhas com Kali Linux, Medusa e Metasploitable 2

> Projeto prático do desafio da **DIO (Digital Innovation One)** sobre enumeração de serviços, auditoria de senhas e análise de vulnerabilidades em ambiente controlado.

> **Aviso de uso ético:** Todas as atividades foram realizadas exclusivamente em laboratório local isolado (máquinas virtuais em rede privada no VirtualBox), utilizando a VM intencionalmente vulnerável **Metasploitable 2** apenas para fins de estudo.

---

## Sumário

1. [Apresentação e Objetivo](#1-apresentação-e-objetivo)
2. [Ambiente de Laboratório](#2-ambiente-de-laboratório)
3. [Ferramentas Utilizadas](#3-ferramentas-utilizadas)
4. [Estrutura do Repositório](#4-estrutura-do-repositório)
5. [Desenvolvimento das Atividades](#5-desenvolvimento-das-atividades)
   - [5.1 Reconhecimento com Nmap](#51-reconhecimento-com-nmap)
   - [5.2 Teste FTP com Medusa](#52-teste-ftp-com-medusa)
   - [5.3 Análise da DVWA](#53-análise-da-dvwa)
   - [5.4 Enumeração SMB com enum4linux](#54-enumeração-smb-com-enum4linux)
   - [5.5 Teste SMB com Medusa](#55-teste-smb-com-medusa)
6. [Explicação dos Comandos e Parâmetros](#6-explicação-dos-comandos-e-parâmetros)
7. [Resultados Obtidos](#7-resultados-obtidos)
8. [Medidas de Segurança Recomendadas](#8-medidas-de-segurança-recomendadas)
9. [Conclusão e Aprendizados](#9-conclusão-e-aprendizados)

---

## 1. Apresentação e Objetivo

Este projeto documenta uma auditoria prática de credenciais e enumeração de serviços de rede. O objetivo é mostrar, na prática, como senhas padrão, falhas de configuração e ausência de bloqueio contra tentativas repetidas permitem o acesso indevido a serviços como **FTP**, **HTTP (DVWA)** e **SMB**, além de apresentar as medidas necessárias para corrigir esses riscos.

---

## 2. Ambiente de Laboratório

O laboratório foi executado no **Oracle VirtualBox** com duas máquinas virtuais conectadas na sub-rede `192.168.56.0/24`:

- **Atacante (Auditor):** Kali Linux (`kali-linux-2026.3-virtualbox-amd64`) — IP `192.168.56.102` (`eth0`, MAC `08:00:27:c3:fb:76`).
- **Alvo (Laboratório):** Metasploitable 2 (Linux / Samba `3.0.20-Debian` / Apache `2.2.8`) — IP `192.168.56.101` (MAC `08:00:27:86:C3:F2`).

---

## 3. Ferramentas Utilizadas

| Ferramenta | Versão | Função no projeto |
| :--- | :--- | :--- |
| **Nmap** | `7.99` | Mapeamento de portas abertas, serviços, versões e sistema operacional do alvo. |
| **Medusa** | `v2.3` | Execução de testes de força bruta por dicionário contra os módulos `ftp`, `http` e `smbnt`. |
| **enum4linux** | `v0.9.1` | Enumeração SMB/NetBIOS/RPC: workgroup, sessões nulas, usuários, compartilhamentos, política de senhas e RID cycling. |
| **ftp** | — | Verificação manual do banner e validação das credenciais encontradas no serviço FTP. |
| **smbclient** | — | Validação manual da autenticação SMB e listagem de compartilhamentos do usuário. |
| **Firefox ESR + DevTools** | — | Acesso à aplicação web DVWA e inspeção da requisição `POST` na aba *Network*. |

---

## 4. Estrutura do Repositório

```text
projeto-medusa-kali/
├── README.md                                  # Documentação principal do projeto
├── num4_output.txt                            # Cópia da saída completa do enum4linux
├── evidencias/
│   └── smb_enum4linux.txt                     # Evidência em texto da enumeração SMB
├── fotos/
│   ├── 01-reconhecimento-nmap.png             # Verificação de rede (ifconfig) e scan Nmap
│   ├── 02-banner-ftp.png                      # Conexão inicial e banner do vsFTPd 2.3.4
│   ├── 03-teste-e-validacao-ftp-medusa.png    # Ataque Medusa no FTP e login manual validado
│   ├── 04-pagina-inicial-metasploitable.png   # Página inicial web do Metasploitable 2
│   ├── 05-login-dvwa.png                      # Tela de login da DVWA com dica de senha padrão
│   ├── 06-inspecao-requisicao-dvwa.png        # Inspeção da requisição POST no DevTools
│   ├── 07-acesso-autenticado-dvwa.png         # Painel autenticado da DVWA como admin
│   ├── 08-teste-medusa-dvwa.png               # Teste com Medusa (-M http) e avisos
│   ├── 09-enum4linux-e-medusa-smb.png         # Saída do enum4linux e Medusa (-M smbnt)
│   └── 10-validacao-smb-smbclient.png         # Validação de acesso SMB com smbclient
└── wordlist/
    ├── user.txt                               # Usuários para FTP e DVWA
    ├── pass.txt                               # Senhas para FTP e DVWA
    ├── smb_user.txt                           # Usuários para SMB
    └── smb_pass.txt                           # Senhas para SMB
```

---

## 5. Desenvolvimento das Atividades

### 5.1 Reconhecimento com Nmap

Primeiro foi conferido o IP da máquina atacante com `ifconfig` (`192.168.56.102`). Em seguida, realizou-se a varredura de portas e serviços no alvo `192.168.56.101`:

```bash
ifconfig
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

O Nmap confirmou o host ativo (`0.0048s` de latência) e identificou cinco portas abertas:
- `21/tcp` (`ftp`): `vsftpd 2.3.4`
- `22/tcp` (`ssh`): `OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)`
- `80/tcp` (`http`): `Apache httpd 2.2.8 ((Ubuntu) DAV/2)`
- `139/tcp` e `445/tcp` (`netbios-ssn`): `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)`

![Reconhecimento de rede e portas com ifconfig e Nmap](fotos/01-reconhecimento-nmap.png)

---

### 5.2 Teste FTP com Medusa

Antes do teste automatizado, foi realizada uma conexão manual com o servidor FTP para verificar se o serviço estava ativo e identificar sua versão:

```bash
ftp 192.168.56.101
```

O servidor respondeu com o banner `220 (vsFTPd 2.3.4)`, confirmando que o serviço FTP estava disponível no alvo.

![Banner do serviço vsFTPd 2.3.4](fotos/02-banner-ftp.png)

Em seguida, o Medusa foi executado usando as listas [user.txt](wordlist/user.txt) (`user`, `msfadmin`, `nadmin`, `myport`, `admin`) e [pass.txt](wordlist/pass.txt) (`12345678`, `password`, `iquerty`, `msfadmin`):

```bash
medusa -h 192.168.56.101 -U user.txt -P pass.txt -M ftp -t 6
```

A ferramenta encontrou a credencial válida **`msfadmin` / `msfadmin`**, que foi validada manualmente logo depois com `ftp 192.168.56.101`, retornando `230 Login successful.`:

![Teste de força bruta FTP com Medusa e validação manual](fotos/03-teste-e-validacao-ftp-medusa.png)

---

### 5.3 Análise da DVWA

Acessando `http://192.168.56.101/index` no Firefox ESR, a página inicial do Metasploitable 2 exibe atalhos para aplicações web vulneráveis (`TWiki`, `phpMyAdmin`, `Mutillidae`, `DVWA` e `WebDAV`) e já informa a credencial padrão do sistema (`msfadmin/msfadmin`):

![Página inicial do Metasploitable 2](fotos/04-pagina-inicial-metasploitable.png)

Na tela `http://192.168.56.101/dvwa/login.php`, o próprio rodapé da **DVWA** exibe uma dica com o acesso padrão (`default username is 'admin' with password 'password'`):

![Tela de login da DVWA](fotos/05-login-dvwa.png)

Para mapear os parâmetros enviados no formulário, realizou-se uma tentativa de login inválida com a aba **Network** do DevTools aberta. A requisição `POST login.php` retornou `302` seguido de `GET login.php` (`200`) exibindo `Login failed`, com os campos `username`, `password` e `Login=Login`:

![Inspeção da requisição POST de login da DVWA no DevTools](fotos/06-inspecao-requisicao-dvwa.png)

Com a credencial padrão **`admin` / `password`**, o acesso à **DVWA v1.0.7** foi validado manualmente no navegador (`Username: admin`, `Security Level: high`, `PHPIDS: disabled`):

![Acesso autenticado na DVWA como admin](fotos/07-acesso-autenticado-dvwa.png)

Também foi executado um teste automatizado com o Medusa usando o módulo `-M http`:

```bash
medusa -h 192.168.56.101 -U user.txt -P pass.txt -M http \
-m PAGE:'dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

**Observação sobre o teste automatizado:** durante a execução, o Medusa exibiu avisos de parâmetros inválidos (`WARNING: Invalid method: PAGE.`, `WARNING: Invalid method: FORM.` e `WARNING: Invalid method: FAIL=Login failed.`) e listou múltiplas combinações com `[SUCCESS]`. Diante desses avisos, os resultados retornados pelo Medusa nessa execução não podem ser considerados autenticações confirmadas, reforçando a necessidade de validação manual — como a realizada no navegador com `admin` / `password`:

![Teste Medusa contra HTTP na DVWA com avisos de parâmetros inválidos](fotos/08-teste-medusa-dvwa.png)

---

### 5.4 Enumeração SMB com enum4linux

A enumeração completa do serviço Samba em `192.168.56.101` foi salva em [evidencias/smb_enum4linux.txt](evidencias/smb_enum4linux.txt) (e também em [num4_output.txt](num4_output.txt)). Os principais dados coletados foram:

- **Workgroup / Servidor:** `WORKGROUP` / `METASPLOITABLE` (`Samba 3.0.20-Debian`).
- **Sessão nula (Null Session):** habilitada (permite conexão com usuário `''` e senha `''`).
- **Diversas contas enumeradas:** incluindo `root`, `user`, `msfadmin`, `service`, `postgres`, `mysql`, `ftp`, `sshd`, `www-data` e `tomcat55`.
- **Compartilhamentos identificados:** `print$`, `tmp` (comentário `oh noes!`, com **`Mapping: OK` e `Listing: OK`** sem senha), `opt`, `IPC$` e `ADMIN$`.
- **Política de senhas (divergência entre consultas):** a seção `Password Info for Domain: METASPLOITABLE` do `enum4linux` apresentou comprimento mínimo de `5` caracteres, enquanto a consulta parcial obtida via `rpcclient` retornou `Minimum Password Length: 0` (não sendo possível definir um único valor como definitivo pelas evidências). Ambas as saídas apontaram complexidade desabilitada (`Password Complexity: Disabled`) e ausência de bloqueio de conta (`Account Lockout Threshold: None`).
- **RID cycling (`500-550, 1000-1050`):** revelou o SID `S-1-5-21-1042354039-2475377354-766472396`.

---

### 5.5 Teste SMB com Medusa

A partir da enumeração, foram criadas as listas [smb_user.txt](wordlist/smb_user.txt) (`user`, `msfadmin`, `nservice`) e [smb_pass.txt](wordlist/smb_pass.txt) (`password`, `n123456`, `nWelcome123`, `msfadmin`). O Medusa foi executado com o módulo `smbnt`:

```bash
medusa -h 192.168.56.101 -U smb_user.txt -P smb_pass.txt -M smbnt -t 2 -T 50
```

O Medusa encontrou a credencial válida **`msfadmin` / `msfadmin`**, reportando acesso permitido ao compartilhamento administrativo (`[SUCCESS (ADMIN$ - Access Allowed)]`):

![Enumeração enum4linux e teste SMB com Medusa](fotos/09-enum4linux-e-medusa-smb.png)

De forma complementar, a validação manual feita com o `smbclient -L` autenticou como `WORKGROUP\msfadmin` e realizou a listagem dos compartilhamentos disponíveis no servidor (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e o diretório pessoal `msfadmin` / `Home Directories`):

```bash
smbclient -L 192.168.56.101 -U msfadmin
```

![Listagem de compartilhamentos SMB com smbclient](fotos/10-validacao-smb-smbclient.png)

---

## 6. Explicação dos Comandos e Parâmetros

| Comando / Parâmetro | Explicação |
| :--- | :--- |
| `ifconfig` | Exibe as interfaces de rede locais, endereços IP e MACs. |
| `nmap -sV -p 21,22,80,445,139 <IP>` | `-sV` detecta versões dos serviços; `-p` define exatamente as portas TCP analisadas. |
| `ftp <IP>` | Abre o cliente FTP interativo para checar o banner ou validar credenciais manualmente. |
| `medusa -h <IP> -U <users> -P <passes>` | `-h` define o host alvo; `-U` aponta a lista de usuários; `-P` aponta a lista de senhas. |
| `-M ftp` / `-M http` / `-M smbnt` | Seleciona o módulo do Medusa para o protocolo alvo (`ftp`, `http` ou `smbnt`). |
| `-m <opção>` | Passa opções adicionais para o módulo selecionado (no teste com `-M http`, os parâmetros informados geraram avisos de método inválido). |
| `-t <n>` / `-T <n>` | `-t` define o número de *threads* por host (`6` no FTP/HTTP, `2` no SMB); `-T` define o máximo de hosts em paralelo (`50`). |
| `enum4linux` | Executa enumeração completa de SMB/NetBIOS/RPC (saída registrada em `evidencias/smb_enum4linux.txt`). |
| `smbclient -L <IP> -U <user>` | `-L` lista os compartilhamentos do servidor SMB; `-U` informa o usuário de autenticação. |

---

## 7. Resultados Obtidos

| Serviço / Aplicação | Porta / Endereço | Credenciais Validadas | Observação |
| :--- | :--- | :--- | :--- |
| **FTP (`vsftpd 2.3.4`)** | `21/tcp` | `msfadmin` / `msfadmin` | Encontrada pelo Medusa (`-M ftp`) e validada via `ftp` (`230 Login successful.`). |
| **DVWA (`v1.0.7`)** | `http://192.168.56.101/dvwa/login.php` | `admin` / `password` | Dica padrão exibida no login e acesso validado manualmente no navegador. O teste automatizado com Medusa (`-M http`) gerou avisos de parâmetros inválidos e resultados não confirmados. |
| **SMB (`Samba 3.0.20-Debian`)** | `139/tcp`, `445/tcp` | `msfadmin` / `msfadmin` | O Medusa (`-M smbnt`) indicou acesso permitido a `ADMIN$` (`ADMIN$ - Access Allowed`); o `smbclient -L` validou a autenticação listando os compartilhamentos do servidor. |
| **SMB (Sessão Nula)** | `139/tcp`, `445/tcp` | `''` / `''` (anônimo) | Detectada pelo `enum4linux`, expondo diversas contas enumeradas, política de senhas e o compartilhamento `tmp`. |

---

## 8. Medidas de Segurança Recomendadas

1. **Remover credenciais padrão e exigir senhas fortes:** alterar imediatamente usuários e senhas de fábrica (`msfadmin/msfadmin`, `admin/password`) e aplicar políticas com tamanho mínimo adequado e complexidade obrigatória.
2. **Habilitar bloqueio de conta e *Rate Limiting*:** configurar limite de tentativas falhas (`Account Lockout Threshold`) e ferramentas como **Fail2Ban** para bloquear ataques de força bruta.
3. **Desativar sessões nulas e restringir o SMB:** bloquear conexões anônimas (`restrict anonymous`), impedir enumeração de usuários via RPC/RID cycling e limitar compartilhamentos como `tmp` e `ADMIN$`.
4. **Substituir protocolos inseguros e atualizar serviços:** migrar de FTP em texto claro para **SFTP** ou **FTPS**, usar **HTTPS** na camada web e manter serviços (`vsftpd`, `Samba`, `OpenSSH`, `Apache`) atualizados.
5. **Proteger formulários web:** remover dicas de credenciais visíveis na interface e aplicar proteção contra força bruta (como limitação de tentativas e CAPTCHA).
6. **Segmentar a rede e configurar firewall:** restringir o acesso a portas administrativas (`22`, `139`, `445`) apenas a redes autorizadas.

---

## 9. Conclusão e Aprendizados

Este desafio permitiu praticar o ciclo completo de uma auditoria básica de credenciais: **reconhecimento (`Nmap`) → enumeração (`enum4linux` e DevTools) → testes automatizados (`Medusa`) → validação manual (`ftp`, `smbclient` e navegador) → recomendações de defesa**.

Os principais aprendizados foram:
- **Enumerar antes de atacar** (como listar usuários no SMB com `enum4linux` ou inspecionar campos `POST` no DevTools) direciona melhor as wordlists e economiza tempo.
- **Configurações inseguras** — como sessões nulas no Samba e ausência de bloqueio de tentativas — facilitam muito a coleta de informações e a quebra de credenciais fracas.
- **Validação manual é obrigatória:** no teste com `-M http` na DVWA, os avisos de parâmetros inválidos mostraram que resultados automatizados não podem ser aceitos sem confirmação manual.
