# 🔐 Auditoria de Senhas e Testes de Autenticação com Kali Linux e Medusa

## 📌 Sobre o projeto

Este projeto consiste na implementação de um laboratório prático de segurança da informação, utilizando **Kali Linux, Medusa, Metasploitable 2 e DVWA (Damn Vulnerable Web Application)** para simular ataques de força bruta (*Brute Force*) e *Password Spraying* contra diferentes mecanismos de autenticação.

O laboratório foi desenvolvido com o objetivo de compreender como credenciais fracas, senhas previsíveis e configurações inadequadas de autenticação podem comprometer a segurança de sistemas e serviços.

Durante os testes, foram explorados três cenários:

- **FTP:** auditoria de credenciais utilizando ataques de força bruta.
- **SMB:** testes de autenticação utilizando o módulo `smbnt`, com diferentes usuários e senhas.
- **HTTP:** automação de tentativas de autenticação em um formulário web do DVWA.

Além da execução dos testes, foram criadas wordlists próprias, analisadas as respostas dos serviços e documentados os resultados encontrados.

Todos os procedimentos foram realizados em um ambiente virtualizado e isolado, utilizando máquinas intencionalmente vulneráveis.

---

## 🎯 Objetivos

- Configurar um laboratório de testes de segurança utilizando máquinas virtuais.
- Compreender o funcionamento da ferramenta Medusa.
- Realizar testes de força bruta contra serviços FTP.
- Explorar mecanismos de autenticação SMB utilizando o módulo `smbnt`.
- Simular tentativas automatizadas de autenticação em aplicações web.
- Criar e utilizar wordlists personalizadas.
- Compreender as diferenças entre Brute Force e Password Spraying.
- Identificar credenciais fracas e padrões de autenticação inseguros.
- Analisar os resultados das tentativas de autenticação.
- Estudar medidas de prevenção e mitigação contra ataques de força bruta.

## 🖥️ 1. Ambiente de laboratório

O ambiente foi configurado utilizando o Oracle VirtualBox, com máquinas virtuais destinadas à execução dos testes e à disponibilização dos serviços vulneráveis.

### Tecnologias e ferramentas

| Tecnologia | Utilização |
|---|---|
| Kali Linux | Sistema operacional utilizado para os testes |
| Metasploitable 2 | Máquina virtual vulnerável |
| DVWA | Aplicação web vulnerável |
| Oracle VirtualBox | Virtualização do ambiente |
| Medusa | Automação de testes de autenticação |
| Nmap | Reconhecimento de hosts e serviços |

### Configuração da rede

Foi utilizada uma rede virtual isolada do tipo Host-Only, permitindo a comunicação entre as máquinas virtuais.

**Informações identificadas durante os testes:**

- Máquina atacante: Kali Linux.
- Máquina alvo: Metasploitable 2 / ambiente DVWA.
- Endereço IP do alvo: `192.168.56.101`.
- Rede: Host-Only.

O endereço IP `192.168.56.101` foi utilizado como destino nos três cenários documentados.

### Funcionamento do laboratório

```text
             LABORATÓRIO ISOLADO
                  HOST-ONLY
                      |
          +-----------+-----------+
          |                       |
     KALI LINUX              MÁQUINA ALVO
     192.168.56.x            192.168.56.101
          |                       |
       MEDUSA             +--------+--------+
          |               |        |        |
          +-------------> FTP     SMB     HTTP
                          |        |        |
                       Metasploitable 2 / DVWA
```

## 🛠️ 2. Ferramenta principal: Medusa

O Medusa é uma ferramenta de auditoria de senhas que permite realizar testes automatizados de autenticação contra diferentes serviços de rede.

A ferramenta trabalha com módulos específicos para cada protocolo, possibilitando testar combinações de usuários e senhas em serviços como FTP, SMB e HTTP.

### Parâmetros utilizados

| Parâmetro | Função |
|---|---|
| `-h` | Define o endereço IP do alvo |
| `-U` | Informa o arquivo contendo os usuários |
| `-P` | Informa o arquivo contendo as senhas |
| `-M` | Seleciona o módulo do serviço |
| `-m` | Define parâmetros específicos do módulo |
| `-t` | Define o número de tarefas paralelas por host |
| `-T` | Define o número máximo de tarefas simultâneas |

### Interpretação das respostas

Durante a execução, o Medusa apresenta diferentes mensagens:

- `ACCOUNT CHECK`: indica uma tentativa de autenticação em andamento.
- `ACCOUNT FOUND`: indica que a ferramenta identificou uma combinação que considera válida.
- `SUCCESS`: indica que a resposta recebida foi interpretada como autenticação bem-sucedida.

É importante considerar que a identificação de sucesso depende do comportamento e das respostas do serviço testado. Por isso, os resultados devem ser confirmados sempre que possível por meio de uma autenticação manual.

---

## 📂 3. Criação e organização das Wordlists

Foram criadas quatro wordlists para os testes, utilizando credenciais padrão do Metasploitable 2 e combinações comuns de usuários e senhas.

A intenção foi simular um cenário no qual um atacante utiliza informações previsíveis para tentar obter acesso a serviços que não possuem políticas adequadas de autenticação.

### 3.1. Wordlists utilizadas no FTP

**Arquivo: `users.txt`**

Contém os seguintes usuários:

```text
user
msfadmin
admin
root
```

**Arquivo: `pass.txt`**

Contém as seguintes senhas:

```text
123456
password
qwerty
msfadmin
```

Foram utilizadas quatro opções de usuários e quatro opções de senhas, totalizando 16 combinações possíveis.

### 3.2. Wordlists utilizadas no SMB

**Arquivo: `smb_users2.txt`**

```text
user
msfadmin
service
```

**Arquivo: `senhas_spray.txt`**

```text
password
123456
Welcome123
msfadmin
```

Nesse cenário, foram utilizados três usuários e quatro senhas, totalizando 12 combinações possíveis.

### 3.3. Credenciais consideradas

As listas foram construídas com base em credenciais padrão do ambiente Metasploitable 2 e combinações frequentemente utilizadas em sistemas com senhas fracas.

Entre os exemplos utilizados estão:

| Usuários | Senhas |
|---|---|
| msfadmin | msfadmin |
| user | 123456 |
| admin | password |
| root | qwerty |
| service | Welcome123 |

As combinações foram utilizadas exclusivamente para os testes controlados do laboratório.

---

## ⚔️ 4. Execução dos testes

### 4.1. Cenário 1 — Ataque de força bruta em FTP

<badge color="success">Credencial identificada</badge>

**Objetivo:** testar a resistência do serviço FTP contra tentativas automatizadas de autenticação, utilizando diferentes combinações de usuários e senhas.

**Alvo:** Metasploitable 2.

**Módulo utilizado:** `ftp`.

**Wordlists:**
- `users.txt`
- `pass.txt`

#### Comando executado

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

#### Explicação do comando

- `-h 192.168.56.101`: define o endereço IP da máquina alvo.
- `-U users.txt`: utiliza a lista de usuários.
- `-P pass.txt`: utiliza a lista de senhas.
- `-M ftp`: seleciona o módulo de autenticação FTP.
- `-t 6`: define até seis tarefas paralelas por host.

#### Resultado obtido

Durante a execução, o Medusa realizou tentativas de autenticação utilizando as combinações presentes nas duas wordlists.

A ferramenta identificou a seguinte credencial:

```text
Host: 192.168.56.101
Service: FTP
User: msfadmin
Password: msfadmin
Status: SUCCESS
```

As demais combinações testadas não foram identificadas como válidas na saída apresentada.

#### Análise

O resultado demonstra como a utilização de uma senha padrão pode comprometer um serviço FTP.

Mesmo utilizando uma lista pequena de credenciais, foi possível identificar uma combinação válida para o serviço.

Isso evidencia a importância de substituir senhas padrão durante a instalação e configuração de serviços.

---

### 4.2. Cenário 2 — Password Spraying em SMB

<badge color="success">Credencial identificada</badge>

**Objetivo:** testar a autenticação do serviço SMB utilizando uma lista de usuários e um conjunto de senhas comuns.

**Alvo:** Metasploitable 2.

**Módulo utilizado:** `smbnt`.

**Wordlists:**
- `smb_users2.txt`
- `senhas_spray.txt`

#### Comando executado

```bash
medusa -h 192.168.56.101 -U smb_users2.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

#### Explicação do comando

- `-h 192.168.56.101`: define o endereço IP do alvo.
- `-U smb_users2.txt`: carrega a lista de usuários.
- `-P senhas_spray.txt`: carrega a lista de senhas.
- `-M smbnt`: seleciona o módulo de autenticação SMB/NTLM.
- `-t 2`: define duas tarefas paralelas por host.
- `-T 50`: define o limite global de tarefas simultâneas.

#### Funcionamento do teste

Foram utilizados três usuários:

- `user`
- `msfadmin`
- `service`

E quatro senhas:

- `password`
- `123456`
- `Welcome123`
- `msfadmin`

O Medusa realizou 12 verificações de combinações de usuários e senhas.

#### Resultado obtido

A ferramenta identificou uma combinação válida:

```text
Host: 192.168.56.101
Service: SMB
User: msfadmin
Password: msfadmin
Status: SUCCESS
```

A saída apresentou a seguinte identificação:

```text
ACCOUNT FOUND:
User: msfadmin
Password: msfadmin
[ SUCCESS (ADMIN$ - Access Allowed) ]
```

#### Análise

O resultado demonstra que o serviço SMB permitia autenticação utilizando uma credencial padrão.

Um detalhe relevante é a identificação de `ADMIN$ - Access Allowed`, indicando que a autenticação identificada possuía acesso ao compartilhamento administrativo correspondente.

Esse cenário demonstra os riscos associados à utilização de credenciais previsíveis em serviços de compartilhamento de arquivos e administração de redes.

O Password Spraying é especialmente relevante porque permite testar senhas comuns contra diferentes contas, evitando concentrar todas as tentativas em apenas um usuário.

---

### 4.3. Cenário 3 — Testes automatizados de autenticação HTTP (DVWA)

<badge color="warning">Resultado requer validação adicional</badge>

**Objetivo:** automatizar tentativas de autenticação em um formulário web, utilizando diferentes combinações de usuários e senhas.

**Alvo:** DVWA.

**Módulo utilizado:** `http`.

**Wordlists:**
- `users.txt`
- `pass.txt`

#### Comando executado

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed'
```

#### Explicação dos parâmetros

- `-h`: define o endereço IP do alvo.
- `-U`: informa a lista de usuários.
- `-P`: informa a lista de senhas.
- `-M http`: seleciona o módulo HTTP.
- `PAGE`: informa o caminho da página de autenticação.
- `FORM`: define os parâmetros enviados pelo formulário.
- `^USER^`: representa o usuário atual da wordlist.
- `^PASS^`: representa a senha atual da wordlist.
- `FAIL`: define a mensagem utilizada para identificar uma tentativa de autenticação inválida.

O formulário utilizado corresponde à página de login do DVWA.

#### Resultado obtido

Foram utilizadas quatro opções de usuários e quatro opções de senhas, totalizando 16 combinações.

Durante a execução, o Medusa classificou todas as combinações como `ACCOUNT FOUND` e apresentou o status `SUCCESS`.

Entre as combinações identificadas pela ferramenta estavam:

| Usuário | Senha | Resposta do Medusa |
|---|---|---|
| user | password | SUCCESS |
| user | 123456 | SUCCESS |
| user | msfadmin | SUCCESS |
| user | qwerty | SUCCESS |
| msfadmin | password | SUCCESS |
| msfadmin | 123456 | SUCCESS |
| msfadmin | msfadmin | SUCCESS |
| msfadmin | qwerty | SUCCESS |
| admin | password | SUCCESS |
| admin | 123456 | SUCCESS |
| admin | msfadmin | SUCCESS |
| admin | qwerty | SUCCESS |
| root | password | SUCCESS |
| root | 123456 | SUCCESS |
| root | msfadmin | SUCCESS |
| root | qwerty | SUCCESS |

#### Análise e observação técnica

Diferentemente dos testes FTP e SMB, o resultado HTTP exige uma validação adicional.

O Medusa classificou todas as 16 combinações como bem-sucedidas. Entretanto, isso não significa necessariamente que todas as credenciais foram aceitas pelo DVWA.

A identificação de falhas no módulo HTTP depende da correspondência entre a resposta recebida e o parâmetro `FAIL` configurado no comando.

Caso a mensagem de erro definida não corresponda à resposta real da aplicação, a ferramenta pode interpretar tentativas inválidas como sucessos.

Por esse motivo, o resultado deve ser considerado uma identificação preliminar do Medusa, e não uma confirmação de 16 acessos válidos.

Para uma conclusão definitiva, é necessário verificar a resposta real do DVWA, ajustar o critério de identificação de falhas e testar manualmente as credenciais sinalizadas.

---

## 📊 5. Resumo dos resultados

A tabela abaixo reúne os resultados observados nas três execuções.

| Serviço | Combinações testadas | Resultado |
|---|---:|---|
| FTP | 16 | 1 credencial identificada |
| SMB | 12 | 1 credencial identificada |
| HTTP | 16 | 16 sinalizadas como SUCCESS, sem validação independente |

### Credenciais identificadas

Nos cenários FTP e SMB, a mesma combinação foi encontrada:

| Serviço | Usuário | Senha |
|---|---|---|
| FTP | msfadmin | msfadmin |
| SMB | msfadmin | msfadmin |

A repetição da mesma credencial nos dois serviços demonstra o risco de reutilização de senhas entre diferentes mecanismos de autenticação.

No cenário HTTP, embora a ferramenta tenha sinalizado todas as combinações, não foi possível confirmar individualmente os acessos com base apenas na captura apresentada.

## 🛡️ 6. Medidas de prevenção e mitigação

Os cenários executados demonstram a importância de implementar mecanismos de proteção contra tentativas automatizadas de autenticação.

### 6.1. Políticas de senhas

- Evitar senhas padrão de instalação.
- Utilizar senhas longas e exclusivas.
- Evitar combinações previsíveis, como `123456` e `password`.
- Não reutilizar a mesma senha em diferentes serviços.
- Implementar políticas de alteração de credenciais comprometidas.

### 6.2. Proteção contra Brute Force e Password Spraying

- Implementar limitação de tentativas de autenticação (*Rate Limiting*).
- Aplicar bloqueios temporários após tentativas suspeitas.
- Monitorar tentativas distribuídas entre diferentes contas.
- Implementar mecanismos de detecção de Password Spraying.
- Registrar tentativas de autenticação bem-sucedidas e malsucedidas.

### 6.3. Segurança em aplicações web

- Implementar autenticação multifator (MFA).
- Utilizar HTTPS.
- Adotar mecanismos de proteção contra automação abusiva.
- Implementar proteção adequada contra tentativas repetitivas de login.
- Evitar mensagens de erro que revelem a existência de usuários.
- Monitorar logs de autenticação.

### 6.4. Segurança em serviços de rede

- Desabilitar serviços desnecessários.
- Restringir o acesso aos serviços FTP e SMB.
- Preferir protocolos seguros, como SFTP em substituição ao FTP tradicional.
- Aplicar políticas adequadas de controle de acesso.
- Restringir compartilhamentos administrativos.
- Manter os serviços atualizados.

---

## 📚 7. Aprendizados e conhecimentos desenvolvidos

O desenvolvimento deste laboratório permitiu trabalhar conceitos práticos de segurança ofensiva, autenticação e análise de serviços de rede.

Entre os principais conhecimentos desenvolvidos estão:

**Segurança ofensiva**
- Execução de testes controlados de força bruta.
- Utilização de Password Spraying.
- Identificação de credenciais fracas.
- Exploração de mecanismos de autenticação.

**Redes e serviços**
- Identificação de serviços FTP, SMB e HTTP.
- Compreensão do funcionamento da autenticação SMB/NTLM.
- Análise de respostas de serviços de rede.
- Comunicação entre máquinas virtuais.

**Ferramentas**
- Utilização do Kali Linux.
- Configuração e utilização do Medusa.
- Criação e organização de wordlists.
- Utilização de módulos específicos para diferentes protocolos.

**Análise de segurança**
- Interpretação dos resultados de ferramentas de auditoria.
- Identificação de possíveis falsos positivos.
- Importância da validação manual de credenciais.
- Aplicação de medidas de mitigação.

## 📸 8. Evidências das execuções

As capturas de tela das execuções podem ser organizadas em uma pasta específica do repositório:

```text
images/
├── ftp/
│   └── execucao-ftp.png
├── smb/
│   └── execucao-smb.png
└── http/
    └── execucao-http.png
```

As evidências documentam:
- Execução dos comandos no Kali Linux.
- Wordlists utilizadas em cada cenário.
- Respostas apresentadas pelo Medusa.
- Credenciais identificadas nos testes FTP e SMB.
- Resultado preliminar do teste HTTP.

## ⚠️ 9. Aviso legal

Este projeto possui finalidade exclusivamente educacional e foi desenvolvido em um ambiente de laboratório controlado.

As técnicas demonstradas devem ser utilizadas somente em sistemas próprios ou em ambientes nos quais exista autorização expressa para a realização de testes de segurança.

A execução de testes de força bruta e tentativas de autenticação contra sistemas de terceiros sem autorização pode configurar atividade ilegal.

## 👨‍💻 10. Autor

Projeto desenvolvido como parte de um desafio prático de estudos em **Cibersegurança**, com foco em segurança ofensiva, auditoria de autenticação e fundamentos de testes de invasão.

**Tecnologias utilizadas:**

`Kali Linux` · `Medusa` · `Metasploitable 2` · `DVWA` · `VirtualBox` · `Nmap`
