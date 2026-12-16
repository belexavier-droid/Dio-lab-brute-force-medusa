# 🔐 Desafio de Projeto DIO: Simulando Ataques de Brute Force com Medusa e Kali Linux

Este repositório documenta os conceitos, comandos e análises de segurança referentes ao laboratório prático do bootcamp **Santander Cibersegurança (DIO)**. O foco é compreender o funcionamento de ataques de força bruta em diferentes protocolos (FTP, Web/HTTP e SMB) e propor medidas de mitigação.

> ⚠️ **Aviso Legal:** Todo o conteúdo, comandos e listas presentes neste repositório têm finalidade exclusivamente educacional, baseados em ambientes controlados de laboratório (Kali Linux, Metasploitable 2 e DVWA).

---

## 🏗️ Arquitetura do Ambiente de Laboratório (Teoria e Topologia)
Em um cenário completo de virtualização, o laboratório é estruturado da seguinte forma:
* **Hypervisor:** Oracle VirtualBox configurado em rede interna (*Host-Only Adapter*) para isolar o tráfego malicioso da internet.
* **Máquina Atacante:** Kali Linux com a ferramenta **Medusa** e *wordlists* customizadas.
* **Alvos Vulneráveis:** **Metasploitable 2** (serviços FTP e SMB) e **DVWA** (*Damn Vulnerable Web Application* para testes em formulários web).

---

## ⚙️ Cenários de Ataque Simulados

### 1. Força Bruta no Serviço FTP
O protocolo FTP (*File Transfer Protocol*) transmite credenciais em texto claro e, sem políticas de bloqueio, permite múltiplas tentativas automatizadas.

* **Preparação das wordlists (`users.txt` e `passwords.txt`):**
```bash
echo -e "msfadmin\nuser\nadmin\nftp" > users.txt
echo -e "123456\nadmin\nmsfadmin\npassword" > passwords.txt
```

* **Comando Medusa para FTP:**
```bash
medusa -h <IP_METASPLOITABLE> -U users.txt -P passwords.txt -M ftp -t 4
```
* **Explicação:** Testa pares de usuário (`-U`) e senha (`-P`) contra o módulo `ftp` (`-M`) usando 4 *threads* simultâneas (`-t 4`).

---

### 2. Automação de Tentativas em Formulário Web (DVWA)
Aplicações web sem proteção contra automação (como CAPTCHA ou limite de requisições) são suscetíveis a ataques via requisições HTTP POST/GET.

* **Comando Medusa para formulário HTTP:**
```bash
medusa -h <IP_ALVO> -u admin -P passwords.txt -M http -m DIR:/dvwa/login.php -m FORM-DATA:"post?username=^USER^&password=^PASS^&Login=Login" -m DENY-SIGNAL:"Login failed"
```
* **Explicação:** O módulo `http` envia requisições ao formulário especificado em `DIR`, substituindo `^USER^` e `^PASS^` pelos itens da *wordlist*, identificando falhas pela mensagem `"Login failed"`.

---

### 3. Password Spraying em SMB com Enumeração de Usuários
Diferente da força bruta tradicional (muitas senhas para um usuário), o **Password Spraying** testa uma única senha comum contra vários usuários para evitar o bloqueio de contas (*account lockout*).

* **Enumeração prévia de usuários (exemplo com `enum4linux`):**
```bash
enum4linux -U <IP_METASPLOITABLE>
```

* **Comando Medusa para Password Spraying em SMB:**
```bash
medusa -h <IP_METASPLOITABLE> -U users.txt -p "123456" -M smbnt
```
* **Explicação:** Utiliza `-p` (minúsculo) para testar uma senha única contra toda a lista de usuários enumerados (`-U users.txt`) no módulo `smbnt`.

---

## 🛡️ Medidas de Mitigação e Prevenção

| Vetor de Ataque | Contramedida Recomendada |
| :--- | :--- |
| **Geral (Todos os serviços)** | Implementar **Autenticação Multifator (MFA)** e políticas de senhas fortes e longas. |
| **FTP** | Substituir o FTP tradicional por **SFTP** (via SSH) e desabilitar acessos anônimos. |
| **Formulários Web (DVWA)** | Implementar **Rate Limiting** (limite de requisições por minuto), **CAPTCHA** após falhas e uso de **WAF** (*Web Application Firewall*). |
| **SMB e Serviços de Rede** | Configurar bloqueio temporário por tentativas falhas (*Account Lockout*), segmentação de rede e monitoramento de logs (SIEM / Fail2Ban). |

---

## 🧠 Reflexão e Aprendizados
A realização deste estudo permitiu compreender que ataques de força bruta exploram tanto senhas previsíveis quanto a ausência de controles de taxa de requisição nos serviços expostos. Me
