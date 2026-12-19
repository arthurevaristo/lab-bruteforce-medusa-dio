# Laboratório Prático: Ataques de Força Bruta e Password Spraying com Kali Linux e Medusa

Documentação de um laboratório controlado desenvolvido durante o bootcamp de Cibersegurança da DIO para simular ataques de força bruta e *password spraying* contra serviços comuns (**FTP**, **formulário Web/DVWA** e **SMB**), validar os acessos obtidos, registrar dificuldades reais de configuração e propor medidas práticas de defesa.

> **Aviso legal e ético:** Todos os testes foram executados exclusivamente em ambiente virtual isolado (rede *Host-Only*), utilizando máquinas próprias de estudo (**Kali Linux** e **Metasploitable 2**). Nunca execute essas técnicas contra sistemas ou redes sem autorização formal por escrito.

---

## Ambiente do Laboratório

| Componente | Configuração |
| :--- | :--- |
| **Virtualizador** | Oracle VirtualBox |
| **Rede** | Placa exclusiva de hospedeiro (*Host-Only* — faixa `192.168.56.0/24`) |
| **Máquina atacante** | Kali Linux (`arthur@kali-vm`) |
| **Máquina alvo** | Metasploitable 2 (`192.168.56.102`) |
| **Ferramentas** | `nmap`, `medusa` (v2.3_rc1), `smbclient`, `enum4linux`, DevTools do navegador |

### Estrutura do Repositório

```text
lab-bruteforce-medusa-dio/
├── Imagens/
│   ├── 01-nmap-scan.png
│   ├── 02-medusa-ftp.png
│   ├── 03-dvwa-devtools.png
│   ├── 04-medusa-http-erro.png
│   ├── 05-medusa-smb.png
│   └── 06-smbclient-validacao.png
├── Wordlist/
│   ├── users.txt
│   ├── pass.txt
│   └── senhas_spray.txt
└── README.md
```

---

## 1. Reconhecimento e Varredura de Portas (Nmap)

Após isolar as duas VMs na mesma rede *Host-Only*, foi feita uma varredura de portas e versões no alvo `192.168.56.102`:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

Serviços identificados abertos:

- **21/tcp (`ftp`):** `vsftpd 2.3.4`
- **22/tcp (`ssh`):** `OpenSSH 4.7p1 Debian 8ubuntu1`
- **80/tcp (`http`):** `Apache httpd 2.2.8`
- **139/tcp e 445/tcp (`netbios-ssn`):** `Samba smbd 3.X - 4.X` (`WORKGROUP`)

![Varredura Nmap no Metasploitable 2](Imagens/01-nmap-scan.png)

---

## 2. Cenário 1 — Força Bruta em FTP

Foram criadas duas wordlists simples (`users.txt` com `user`, `msfadmin`, `admin`, `root` e `pass.txt` com `123456`, `password`, `qwerty`, `msfadmin`) e executado o ataque multithread com 6 threads contra a porta 21:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

- **Resultado:** `ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]`
- **Validação:** Login realizado com sucesso no serviço FTP usando a credencial descoberta.

![Força bruta em FTP com Medusa](Imagens/02-medusa-ftp.png)

---

## 3. Cenário 2 — Automação em Formulário Web (DVWA)

Antes de configurar a ferramenta, a requisição de login em `http://192.168.56.102/dvwa/login.php` foi inspecionada pela aba **Network** do DevTools do navegador. No envio `POST`, os parâmetros enviados ao backend foram `username`, `password` e `Login=Login`.

![Inspeção do POST no DevTools do DVWA](Imagens/03-dvwa-devtools.png)

Na tentativa inicial usando o módulo `-M http`:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

### Aprendizado de *troubleshooting*

- **Falsos positivos com `-M http`:** A versão do Medusa (`v2.3_rc1`) retornou `WARNING: Invalid method:` para `PAGE`, `FORM` e `FAIL`, marcando praticamente todas as combinações como `[SUCCESS]`. Isso ocorre porque o módulo `http` trata autenticação no nível do protocolo (como *HTTP Basic Auth*), enquanto formulários HTML exigem o módulo `web-form` (verificável via `medusa -M web-form -q`).
- **Contas de sistema vs. aplicação:** A credencial `msfadmin:msfadmin` pertence ao sistema operacional Linux (FTP/SSH/SMB), enquanto o DVWA utiliza banco de dados próprio com a credencial padrão `admin:password`.

![Erro de parâmetros e falsos positivos no módulo http](Imagens/04-medusa-http-erro.png)

---

## 4. Cenário 3 — Enumeração SMB e Password Spraying

A partir dos serviços Samba nas portas 139/445, o foco foi enumerar informações com `enum4linux` e testar uma lista curta de senhas comuns (`senhas_spray.txt`: `password`, `123456`, `welcome123`, `msfadmin`) contra os usuários alvo (`users.txt`: `user`, `msfadmin`, `service`).

Quanto maior a precisão na lista de usuários, menor o ruído gerado nos logs e maior a chance de sucesso sem disparar alertas de segurança.

```bash
enum4linux -a 192.168.56.102 > enum4_output.txt
medusa -h 192.168.56.102 -U users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

- **Resultado:** `ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`

> **Nota técnica:** No comando acima com `-P`, o Medusa testou todas as 4 senhas em um usuário antes de avançar para o próximo. Em uma operação real de *password spraying* contra políticas rígidas de bloqueio de conta (*lockout*), o ideal é passar uma única senha por rodada com `-p` e aguardar entre rodadas (além de omitir `-T 50`, que controla hosts paralelos).

![Execução do Medusa no serviço SMB](Imagens/05-medusa-smb.png)

### Validação manual do acesso SMB

Para confirmar se a credencial encontrada era válida, foi feita a conexão direta com `smbclient`:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A senha `msfadmin` foi aceita e listou os compartilhamentos `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`, além de expor que o alvo utiliza **Samba 3.0.20-Debian** e ainda aceita o protocolo legado **SMB1**.

![Validação do acesso SMB via smbclient](Imagens/06-smbclient-validacao.png)

---

## Desafios Encontrados no Laboratório

- **Isolamento de rede no VirtualBox:** As duas VMs permaneceram inicialmente presas no IP `10.0.2.15` (NAT padrão) mesmo após alterar para *Host-Only*; a comunicação só normalizou após renovar as interfaces/reiniciar as VMs com o servidor DHCP da rede *Host-Only* ativo.
- **Importação do Metasploitable 2:** O arquivo distribuído já é um disco virtual pronto (`.vmdk`), e não uma `.iso`, exigindo criação da VM usando disco rígido virtual existente.
- **Teclado sem barra invertida (`\`) e pipe (`|`):** No ambiente utilizado, os comandos foram adaptados para linha única, redirecionamento direto com `>` em vez de `| tee`, e criação de wordlists com `cat > arquivo.txt`.

---

## Medidas de Mitigação e Defesa

- **Desativar serviços desnecessários:** Fechar e desabilitar FTP e compartilhamentos SMB ociosos reduz diretamente a superfície de ataque.
- **Substituir protocolos inseguros e legados:** Trocar FTP (texto claro) por **SFTP/SSH** e desabilitar **SMB1** em favor de SMB2/SMB3 com assinatura obrigatória.
- **Atualizar softwares vulneráveis:** Manter pacotes e daemons corrigidos — tanto o `vsftpd 2.3.4` quanto o `Samba 3.0.20-Debian` possuem falhas públicas críticas além das senhas fracas.
- **Políticas de senha fortes e MFA:** Eliminar credenciais padrão (`msfadmin:msfadmin`, `admin:password`), exigir senhas longas/únicas e ativar **autenticação multifator (MFA)** em qualquer serviço exposto ou administrativo.
- **Monitoramento e bloqueio automático:** Configurar *rate limiting*, políticas de bloqueio temporário de conta e ferramentas como **Fail2Ban** ou alertas no SIEM para detectar rajadas de tentativas falhas de login.
- **Restringir sessões nulas em SMB:** Impedir enumeração anônima de usuários e compartilhamentos em servidores de arquivos.

---

## Conclusão

A principal lição deste laboratório é simples: **não é preciso ser um hacker de filme criando malwares sofisticados para comprometer um sistema**. Muitas invasões reais começam apenas com enumeração básica, paciência para testar senhas comuns e serviços mal configurados ou desatualizados. Por isso, o básico bem feito — **senhas fortes, autenticação multifator (MFA), serviços atualizados e redução de portas expostas** — continua sendo a barreira mais eficiente na prática.

---

**Autor:** Arthur Evaristo — [GitHub](https://github.com/arthurevaristo)
