# projeto-dio2026-Metasploitable e DVWA
Bootcamp Cloud Security – DIO / 2026
1. Entendendo o projeto
O objetivo principal é demonstrar como senhas fracas podem comprometer serviços de uma máquina.

2. O que vamos testar?
Teremos três cenários principais:
Cenário	Serviço	Objetivo
1	FTP	Entender tentativas repetidas de autenticação
2	DVWA	Estudar autenticação em formulários web
3	SMB	Entender enumeração de usuários e password spraying
Diferença importante:
- Brute Force: tenta várias senhas para uma conta ou várias combinações de usuário e senha.
- Password Spraying: tenta uma ou poucas senhas comuns em várias contas, evitando concentrar muitas tentativas em um único usuário.
A ferramenta Medusa automatiza essas tentativas em serviços compatíveis.
3. Plano de execução
Vamos dividir o desafio em etapas. Não precisamos fazer tudo de uma vez.
1. Etapa 1 — Preparação do laboratório
   - Verificar Kali Linux.
   - Verificar Metasploitable 2.
   - Configurar rede Host-Only.
   - Identificar os endereços IP.
   - Testar comunicação entre as máquinas.
2. Etapa 2 — Reconhecimento com Nmap
   - Identificar a máquina alvo.
   - Descobrir portas abertas.
   - Identificar serviços e versões.
   - Identificar FTP e SMB.
3. Etapa 3 — Auditoria FTP
   - Entender o funcionamento do FTP.
   - Identificar o serviço.
   - Preparar uma pequena lista de usuários e senhas fictícias.
   - Realizar o teste controlado com Medusa.
   - Interpretar os resultados.
4. Etapa 4 — Auditoria Web com DVWA
   - Entender formulários de autenticação.
   - Conhecer requisições HTTP.
   - Identificar os parâmetros enviados pelo formulário.
   - Testar a autenticação automatizada.
   - Analisar falsos positivos.
5. Etapa 5 — Auditoria SMB
   - Entender o protocolo SMB.
   - Identificar usuários de teste.
   - Compreender password spraying.
   - Avaliar os riscos de senhas fracas.
