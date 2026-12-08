# Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

> **Aviso Educacional:** Este repositório tem finalidade **100% educacional** e foi desenvolvido como parte do desafio prático do **Santander Bootcamp Cibersegurança (DIO)**. Todos os experimentos foram executados exclusivamente em ambiente isolado e controlado, utilizando dados fictícios, com o objetivo de compreender o funcionamento interno de ameaças digitais e estruturar estratégias eficazes de detecção, mitigação e defesa.

---

## Objetivo do Desafio

Compreender na prática como funcionam dois vetores clássicos de ameaças — **Ransomware** (sequestro e indisponibilidade de arquivos por criptografia) e **Keylogger** (captura furtiva de entradas de teclado e exfiltração remota) — para identificar brechas técnicas e comportamentais, além de documentar contramedidas defensivas aplicáveis em ambientes corporativos e pessoais.

---

## Estrutura do Repositório

```text
laboratorio-dio/
├── .gitignore                      # Ignora chaves (.key), logs (.txt/.log), ambientes virtuais e caches
├── README.md                       # Documentação completa do estudo, fluxos e medidas de defesa
└── MALWARE/
    ├── test_files/                 # Diretório isolado com arquivos fictícios para testes
    │   ├── dados_confidenciais.txt # Arquivo simulado de dados sensíveis
    │   └── senhas.txt              # Arquivo simulado de credenciais
    ├── ransoware.py                # Simulação de geração de chave Fernet e criptografia de arquivos
    ├── descriptografar.py          # Script de restauração dos arquivos de teste usando a chave gerada
    ├── keylogger.py                # Captura local de eventos de teclado em arquivo de log
    └── keylogger_email.py          # Simulação de envio periódico via SMTP usando variáveis de ambiente
```

---

## Conceitos Estudados na Prática

### 1. Criptografia Aplicada a Arquivos (Ransomware Simulado)

- **Criptografia Simétrica (`cryptography.fernet`):** Utiliza a mesma chave criptográfica (`chave.key`) tanto para cifrar quanto para decifrar os bytes dos arquivos dentro do diretório alvo (`test_files/`).
- **Impacto da Perda da Chave:** Sem a chave simétrica gerada no momento da execução, o conteúdo cifrado torna-se matematicamente irrecuperável sem força bruta inviável — demonstrando por que backups íntegros são indispensáveis.
- **Processo Inverso (`descriptografar.py`):** Lê a chave armazenada, percorre os arquivos cifrados e reescreve seu conteúdo original, validando o ciclo completo de impacto e recuperação controlada.

### 2. Captura de Eventos de Teclado (Keylogger Simulado)

- **Monitoramento de Eventos (`pynput.keyboard`):** Registra um listener no sistema operacional que intercepta teclas pressionadas (`on_press`), distinguindo caracteres imprimíveis (`key.char`) de teclas especiais (`space`, `enter`, `backspace`, `esc`) e filtrando teclas modificadoras (`Shift`, `Ctrl`, `Alt`).
- **Execução Furtiva (`.pyw` / Segundo Plano):** Em sistemas Windows, a extensão `.pyw` permite executar scripts Python sem abrir janela de terminal visível ao usuário, ilustrando como processos maliciosos tentam passar despercebidos.

### 3. Exfiltração Remota e Higiene de Credenciais

- **Envio Periódico (`smtplib` + `threading.Timer`):** Demonstra como dados acumulados em memória podem ser empacotados em mensagens MIME e enviados automaticamente em intervalos regulares (60 segundos) para um servidor externo.
- **Segurança de Segredos:** Nenhuma credencial real ou senha de aplicativo foi armazenada no repositório; o script utiliza `os.getenv()` para ler configurações do ambiente em tempo de execução.

---

## Reflexão sobre Defesa e Proteção

Compreender a mecânica ofensiva permite estruturar defesas em profundidade:

### Antivírus de Próxima Geração (NGAV) e EDR
Além de assinaturas conhecidas, soluções modernas monitoram comportamentos anômalos, como processos não confiáveis realizando leitura e escrita rápida em lote sobre diretórios de documentos ou registrando hooks globais de teclado.

### Firewall e Monitoramento de Rede (SOC / SIEM)
Bloqueio e inspeção de conexões de saída não autorizadas (*egress filtering*), gerando alertas quando processos comuns iniciam sessões SMTP externas (portas 587/465) ou tráfego periódico para destinos desconhecidos.

### Sandboxing e Isolamento de Ambientes
Execução e análise de binários ou scripts suspeitos em máquinas virtuais isoladas (sem compartilhamento de pastas ou rede com o host) antes de qualquer contato com ambientes de produção.

### Backups Seguros (Regra 3-2-1) e Princípio do Menor Privilégio
- Manter pelo menos **3 cópias** dos dados em **2 mídias distintas**, sendo **1 offline ou imutável**, neutraliza o poder de extorsão de um ransomware.
- Restringir usuários ao menor privilégio necessário impede que scripts executados no contexto do usuário alterem arquivos críticos do sistema ou persistam na inicialização.

### Conscientização e Engenharia Social
A maioria das infecções inicia por phishing, anexos maliciosos ou downloads de fontes não verificadas. Treinamento contínuo, autenticação multifator (MFA) e atualização constante do sistema operacional reduzem drasticamente a superfície de ataque.

---

## Aprendizados Pessoais

- **Visibilidade e Telemetria:** Mesmo scripts curtos em Python conseguem cifrar diretórios inteiros ou capturar entradas de teclado em segundos, reforçando a importância de monitoramento contínuo de processos e logs.
- **Boas Práticas de Código e Repositório:** O uso rigoroso de `.gitignore`, caminhos relativos e variáveis de ambiente evita o vazamento acidental de chaves, logs e credenciais durante o desenvolvimento.

---

## Referências

- Documentação Oficial do Python
- Cryptography — Fernet (Symmetric Encryption)
- pynput — Controlling and Monitoring Input Devices
- smtplib — SMTP Protocol Client
- GitHub Docs — Quickstart & Markdown
