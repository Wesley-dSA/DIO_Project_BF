# Simulação de Ataques Brute Force com Kali Linux e Medusa (DIO)

## Descrição do Projeto

Este projeto foi desenvolvido como parte de um desafio prático de cibersegurança, com o objetivo de compreender e simular ataques de força bruta em diferentes serviços de rede, utilizando o **Kali Linux** e a ferramenta **Medusa**.

Os testes foram direcionados a ambientes vulneráveis e controlados, contemplando serviços FTP, autenticação em formulário web por meio do DVWA e autenticação SMB, além de uma etapa de enumeração de usuários.

A atividade permitiu exercitar conceitos de reconhecimento de rede, identificação de serviços, construção de wordlists, automação de tentativas de autenticação e análise de medidas de segurança.

> ⚠️ **Aviso:** Todo o conteúdo deste projeto é destinado a fins educacionais e testes em ambientes próprios ou com autorização explícita. Não execute ataques contra sistemas de terceiros.

## Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta em serviços FTP, Web e SMB.
- Utilizar o Kali Linux e a ferramenta Medusa para auditoria de autenticação.
- Realizar reconhecimento de rede e identificação de serviços ativos.
- Criar e utilizar wordlists simples para simulações.
- Realizar enumeração de usuários em serviços SMB.
- Documentar os procedimentos técnicos e analisar possíveis medidas de mitigação.
- Utilizar o GitHub como portfólio para compartilhar documentação e evidências técnicas.

## Ambiente Utilizado

- **Kali Linux:** sistema utilizado para executar as ferramentas de reconhecimento e auditoria.
- **Metasploitable 2:** máquina virtual vulnerável utilizada como alvo de testes.
- **DVWA (Damn Vulnerable Web Application):** aplicação web vulnerável utilizada para simular tentativas de autenticação.
- **VirtualBox:** ferramenta de virtualização para execução das máquinas.
- **Medusa:** ferramenta utilizada para automatizar tentativas de autenticação.
- **Nmap:** ferramenta utilizada para descoberta de hosts e identificação de serviços.
- **Enum4linux:** ferramenta utilizada para coletar informações de sistemas Windows e serviços SMB.

### Configuração de Rede

O desafio propõe a utilização de duas máquinas virtuais, Kali Linux e Metasploitable 2, configuradas em uma rede isolada do VirtualBox, como Host-Only.

Essa configuração permite que as máquinas se comuniquem em um ambiente de laboratório, reduzindo o risco de interação indevida com redes externas. Porém, no desafio optei por uma rede NAT para conectar ambas MVs em uma só rede.

## Etapas do Projeto

### 1. Reconhecimento de Rede

A primeira etapa consiste em identificar os dispositivos ativos na rede local, utilizando o Nmap.

```bash
nmap -sn 192.168.1.0/24
```

O parâmetro `-sn` realiza uma descoberta de hosts, sem executar uma varredura de portas.

Após identificar o endereço IP da máquina alvo, é realizada uma análise dos serviços disponíveis.

```bash
nmap -sV 192.168.1.x -p 21,22,23,24,80,445,3389
```

- `-sV`: identifica versões dos serviços encontrados.
- `-p`: define as portas que serão verificadas.
- `192.168.1.x`: endereço IP da máquina alvo, substituído pelo IP identificado no laboratório.

Essa etapa permite reconhecer serviços que podem ser utilizados nas simulações seguintes, como FTP, HTTP e SMB.

### 2. Simulação de Brute Force em FTP

Nesta etapa, foram criadas wordlists simples contendo nomes de usuários e senhas comuns para a simulação.

**Criação da lista de usuários:**

```bash
echo -e 'teste\nprofessor\naluno\nadmin\nmsfadmin\nuser' > prouser.txt
```

**Criação da lista de senhas:**

```bash
echo -e '123456\nsenha123\npassword\nmsfadmin\n135790\n246810' > projpass.txt
```

**Execução da simulação com Medusa:**

```bash
medusa -h 192.168.1.x -U prouser.txt -P projpass.txt -t 3
```

Parâmetros utilizados:

- `-h`: define o endereço do alvo.
- `-U`: informa o arquivo contendo os nomes de usuários.
- `-P`: informa o arquivo contendo as senhas.
- `-t 3`: limita a execução a três threads simultâneas.

O objetivo é observar como a ferramenta realiza tentativas automatizadas de autenticação e como credenciais fracas podem representar um risco para serviços expostos.

### 3. Simulação de Ataque em Formulário Web — DVWA

A aplicação DVWA foi utilizada para simular tentativas automatizadas de autenticação em um formulário web.

O acesso é realizado pelo navegador:

```text
http://192.168.1.x/dvwa/login.php/
```

**Criação da wordlist de usuários:**

```bash
echo -e 'teste\nadmin\nmsfadmin' > userweb.txt
```

**Criação da wordlist de senhas:**

```bash
echo -e '123456\nsenha123\npassword\nmsfadmin' > passweb.txt
```

**Execução da simulação com o módulo HTTP do Medusa:**

```bash
medusa -h 192.168.1.x -U userweb.txt -P passweb.txt -M http \
-m PAGE:'/dvwa/login.php/' \
-m FORM:'username=USER^&password=PASS^&Login=Login' \
-m 'FAIL=Login failed'
```

Parâmetros utilizados:

- `-M http`: seleciona o módulo HTTP.
- `PAGE`: define o caminho da página de autenticação.
- `FORM`: informa os campos do formulário que serão preenchidos.
- `USER` e `PASS`: marcadores substituídos pelos valores das wordlists.
- `FAIL`: define o texto utilizado para identificar uma tentativa de login malsucedida.

A etapa permite compreender como formulários web podem ser alvo de tentativas automatizadas e como a resposta da aplicação influencia a interpretação do resultado.

É importante considerar que mecanismos como tokens CSRF, sessões, bloqueios temporários e respostas HTTP podem interferir nos testes. Por isso, o resultado informado pela ferramenta deve ser validado diretamente na aplicação.

### 4. Enumeração de Usuários SMB

Antes da simulação de autenticação SMB, foi realizada uma etapa de enumeração de informações do serviço.

```bash
enum4linux -a 192.168.1.x | tee en4l.txt
```

- `enum4linux -a`: tenta coletar diferentes informações disponíveis no serviço SMB.
- `tee en4l.txt`: exibe o resultado no terminal e salva uma cópia no arquivo.

Essa etapa tem como finalidade observar quais informações podem ser expostas por uma configuração inadequada do serviço, incluindo possíveis dados relacionados a usuários e compartilhamentos.

### 5. Simulação de Ataque Brute Force / Password Spraying em SMB

Foram utilizadas wordlists simples para simular tentativas de autenticação no serviço SMB.

**Criação da lista de usuários:**

```bash
echo -e 'teste\nprofessor\naluno\nadmin\nmsfadmin\nuser' > prouser.txt
```

**Criação da lista de senhas:**

```bash
echo -e '123456\nsenha123\npassword\nmsfadmin\n135790\n246810' > projpass.txt
```

**Execução da simulação com Medusa:**

```bash
medusa -h 192.168.1.x -U prouser.txt -P projpass.txt -M smbnt -t 2 -T 50
```

Parâmetros utilizados:

- `-M smbnt`: seleciona o módulo de autenticação SMB NT.
- `-t 2`: define duas threads simultâneas.
- `-T 50`: define o limite de tentativas por host conforme o parâmetro da ferramenta.

O teste busca demonstrar os riscos de credenciais fracas e a possibilidade de tentativas automatizadas de autenticação em serviços SMB.

**Observação técnica:** o uso de várias combinações de usuários e senhas caracteriza uma simulação de brute force com wordlists. No password spraying clássico, uma mesma senha é testada contra vários usuários, buscando reduzir a chance de bloqueio por conta. Essa diferença deve ser considerada na interpretação do cenário.

## Validação dos Testes

Após a execução das simulações, os resultados devem ser analisados e, quando houver indicação de credenciais válidas, confirmados no serviço correspondente dentro do laboratório.

A documentação pode incluir:

- Endereço IP identificado durante o reconhecimento.
- Serviços e portas encontrados pelo Nmap.
- Comandos executados em cada etapa.
- Saídas relevantes das ferramentas.
- Capturas de tela da execução.
- Validação dos resultados na máquina alvo ou aplicação.

## Medidas de Mitigação

A realização das simulações permite identificar medidas importantes para reduzir os riscos de ataques de força bruta e password spraying.

### Recomendações

- Utilizar senhas fortes, longas e exclusivas para cada serviço.
- Evitar credenciais padrão ou facilmente previsíveis.
- Implementar políticas de bloqueio ou limitação de tentativas de login.
- Aplicar rate limiting e atrasos progressivos em autenticações web.
- Utilizar autenticação multifator sempre que possível.
- Restringir o acesso a serviços FTP e SMB por meio de firewall e segmentação de rede.
- Desabilitar serviços e protocolos desnecessários.
- Evitar a exposição de informações de usuários e compartilhamentos SMB.
- Monitorar logs de autenticação e alertar sobre tentativas repetidas ou padrões suspeitos.
- Manter sistemas e aplicações atualizados.

## Conclusão

O desafio proporcionou uma experiência prática de reconhecimento de rede, identificação de serviços e simulação de ataques de força bruta em diferentes cenários de autenticação.

A utilização do Nmap, Medusa e Enum4linux permitiu compreender como informações obtidas durante o reconhecimento podem orientar testes posteriores e como credenciais fracas ou configurações inadequadas podem comprometer a segurança de serviços.

Além da execução técnica, a atividade reforçou a importância da documentação, da validação dos resultados e da adoção de medidas preventivas para proteger sistemas contra tentativas automatizadas de autenticação.

## Estrutura do Repositório

```text
.
└── Images/
    ├── Print_ftp.png
    ├── Print_nmap.png
    ├── Print_rede_mv.png
    ├── Print_request.png
    ├── Print_smb.png
    └── Print_web.png
└── Scripts/
    ├── scripts.txt
└── Texts/
    ├── dvwaATK.txt
    ├── en4l.txt
    ├── ftpBF.txt
    ├── smbclient.txt
    ├── spraying.txt
└── Wordlists/
    ├── passpray.txt
    ├── projpass.txt
    ├── prouser.txt
    ├── prouser_smb.txt
├── README.md
```

## Referências

- [Kali Linux — Documentação oficial](https://www.kali.org/docs/)
- [Medusa — THC Hydra/Medusa Project](https://github.com/jmk-foofus/medusa)
- [Nmap — Documentação oficial](https://nmap.org/book/man.html)
- [Enum4linux — Repositório](https://github.com/CiscoCXSecurity/enum4linux)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Metasploitable 2 — Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)

---

**Projeto desenvolvido para fins educacionais, com foco em aprendizado prático de segurança ofensiva, reconhecimento de rede e análise de medidas de mitigação.**
