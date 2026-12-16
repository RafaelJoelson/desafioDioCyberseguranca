Laboratório Prático: Teste de Força Bruta em FTP com Kali Linux e Medusa

Aviso Legal e Ético: Este projeto foi desenvolvido exclusivamente para fins educacionais em um ambiente de laboratório isolado (rede local Host-Only no VirtualBox), como parte do desafio prático da DIO (Digital Innovation One). Nunca execute testes de intrusão ou força bruta contra sistemas sem autorização explícita.

1. Objetivo do Projeto

Demonstrar, de forma controlada e documentada, como funciona um ataque simulado de força bruta contra um serviço FTP utilizando o Kali Linux e a ferramenta Medusa, além de analisar os riscos envolvidos e propor medidas práticas de prevenção e mitigação.

2. Arquitetura do Ambiente

O laboratório foi configurado no Oracle VM VirtualBox utilizando uma rede interna isolada (Host-Only) para garantir que todo o tráfego permanecesse restrito às máquinas virtuais:

Máquina Atacante: Kali Linux

Máquina Alvo: Metasploitable 2 (192.168.56.101)

Rede: VirtualBox Host-Only (192.168.56.0/24)

3. Passo a Passo e Explicação dos Comandos

Abaixo está o fluxo completo executado durante a auditoria simulada, desde a verificação de conectividade até a validação do acesso.

3.1. Teste de Conectividade e Diagnóstico Inicial

Antes de iniciar a varredura de serviços, foi validada a comunicação entre o Kali Linux e a máquina alvo (192.168.56.101):

ping -c 3 192.168.56.101
telnet
ping -c 3 192.168.56.101


ping -c 3 192.168.56.101: Envia exatamente 3 pacotes ICMP Echo Request para verificar se o host alvo está ativo e acessível na rede Host-Only.

telnet: Utilizado durante o diagnóstico inicial de conectividade/rede antes de consolidar a comunicação entre as VMs.

3.2. Reconhecimento e Enumeração de Serviços (Nmap)

Com a conectividade confirmada, foi realizada uma varredura direcionada nas principais portas de interesse do desafio para identificar serviços ativos e suas versões:

nmap -sV -p 21,22,80,445,139 192.168.56.101


nmap: Ferramenta de mapeamento de rede e descoberta de serviços.

-sV: Ativa a detecção de versão dos serviços que estão escutando nas portas abertas (ex.: identificação do servidor FTP vsftpd na porta 21).

-p 21,22,80,445,139: Especifica as portas TCP a serem verificadas:

21 — FTP

22 — SSH

80 — HTTP (Web / DVWA)

139 e 445 — NetBIOS / SMB

3.3. Preparação do Diretório e Criação das Wordlists

Para realizar o teste de forma controlada e rápida, foi criada uma pasta dedicada ao cenário FTP contendo duas wordlists simples (usuários e senhas comuns/padrão):

mkdir -p ~/lab-medusa/ftp && cd ~/lab-medusa/ftp

cat << 'EOF' > users.txt
msfadmin
admin
ftp
user
test
EOF

cat << 'EOF' > passwords.txt
msfadmin
123456
password
admin
1234
EOF


mkdir -p ~/lab-medusa/ftp: Cria a estrutura de diretórios caso ainda não exista (-p).

&& cd ~/lab-medusa/ftp: Acessa o diretório recém-criado somente se o comando anterior for bem-sucedido.

cat << 'EOF' > users.txt / passwords.txt: Utiliza Here Document (EOF) para gravar diretamente nos arquivos de texto listas enxutas de possíveis credenciais para validação em laboratório.

3.4. Execução do Ataque de Força Bruta (Medusa)

Com as listas prontas, o Medusa foi utilizado para automatizar tentativas de autenticação contra o módulo FTP:

# Tentativa inicial (ajuste de endereço IP durante o teste)
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M ftp -t 4 -O ftp_medusa.log

# Execução direcionada ao IP correto da VM alvo
medusa -h 192.168.56.101 -U users.txt -P passwords.txt -M ftp -t 4 -O ftp_medusa.log


Detalhamento dos parâmetros utilizados:

-h 192.168.56.101: Define o endereço IP do host alvo. (Nota: na primeira execução foi testado o .102 e, após confirmar o IP da máquina alvo no nmap, o comando foi direcionado corretamente para .101.)

-U users.txt: Informa o arquivo contendo a lista de nomes de usuário.

-P passwords.txt: Informa o arquivo contendo a lista de senhas.

-M ftp: Seleciona o módulo de protocolo FTP para realizar a autenticação na porta 21.

-t 4: Define o número de threads (tarefas paralelas) simultâneas, equilibrando velocidade e estabilidade do alvo.

-O ftp_medusa.log: Salva o registro completo dos resultados encontrados em um arquivo de log para evidência e auditoria.

3.5. Coleta de Evidências e Validação Manual do Acesso

Após a conclusão do Medusa, o log foi inspecionado e o acesso foi confirmado manualmente usando o cliente FTP nativo:

cat ftp_medusa.log
ftp 192.168.56.101


cat ftp_medusa.log: Exibe no terminal o resultado registrado pelo Medusa, confirmando o par usuário:senha válido identificado (msfadmin:msfadmin).

ftp 192.168.56.101: Inicia uma conexão FTP manual com o servidor alvo para comprovar que as credenciais descobertas concedem acesso real ao serviço.

4. Riscos Identificados e Medidas de Mitigação

O cenário evidenciou duas fragilidades clássicas em ambientes mal configurados: uso de credenciais padrão/fracas e ausência de controle contra múltiplas tentativas de login em um protocolo sem criptografia.

Recomendações de Defesa

Eliminação de Credenciais Padrão e Política de Senhas Fortes:

Alterar imediatamente contas padrão de fábrica/sistema (como msfadmin) e exigir senhas longas, complexas e únicas.

Limitação de Tentativas (Rate Limiting) e Bloqueio Automatizado:

Utilizar ferramentas como Fail2Ban ou regras de firewall para bloquear temporariamente IPs que gerem múltiplas falhas consecutivas de autenticação.

Substituição de Protocolos Inseguros:

O FTP tradicional transmite credenciais e dados em texto claro (cleartext), permitindo interceptação na rede. Recomenda-se desativar o FTP e migrar para SFTP (via SSH) ou FTPS (FTP sobre TLS).

Princípio do Menor Privilégio e Restrição de Rede:

Restringir o acesso administrativo apenas a redes confiáveis ou VPN, desabilitando serviços desnecessários na superfície de ataque.

Monitoramento e Auditoria de Logs:

Centralizar logs de autenticação (ex.: /var/log/vsftpd.log ou /var/log/auth.log) em um SIEM para gerar alertas diante de picos anômalos de tentativas de login.