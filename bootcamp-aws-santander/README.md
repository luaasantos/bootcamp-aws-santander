# ☁️ Bootcamp AWS Santander

Criado por: **Luana Santos**  
Criado em: *08/09/2025*  
Última atualização: *13/09/2025*  

---

## 📌 Índice
- [Introdução à AWS](#introdução-à-aws)
- [Infraestrutura Global](#infraestrutura-global)
- [Modelo de Negócio AWS](#modelo-de-negócio-aws)
- [Modelos de AWS](#modelos-de-aws)
- [Modelos de Computação em Nuvem](#modelos-de-computação-em-nuvem)
- [Regiões](#regiões)
- [Serviços Gerenciados](#serviços-gerenciados)
- [Práticas de Segurança](#práticas-de-segurança)
- [Gerenciamento de Identidade (IAM)](#gerenciamento-de-identidade-iam)
- [Formas de Acesso](#formas-de-acesso)
- [Hands-on: Automação com Usuários e Grupos](#hands-on-automação-com-usuários-e-grupos)
- [Instâncias EC2](#instâncias-ec2)
- [Otimização de Recursos](#otimização-de-recursos)
- [Armazenamento na Nuvem](#armazenamento-na-nuvem)
- [Gerenciamento de AMIs](#gerenciamento-de-instâncias-ec2---ami)
- [Snapshots EBS](#snapshots-ebs)

---

## 🚀 Introdução à AWS

- Criada em 2006, inicialmente para atender as necessidades internas da Amazon.  
- Hoje, a **Amazon Web Services (AWS)** é a principal infraestrutura de serviços em nuvem do mundo.  
- Oferece mais de **200 serviços** em escala global: containers, banco de dados, machine learning, CDN, entre outros.  

---

## 🌍 Infraestrutura Global

1. **Regions** – regiões físicas que possuem *Availability Zones*.  
2. **Availability Zones (AZs)** – data centers independentes fisicamente, mas conectados logicamente.  

> 💡 Como arquiteta AWS, é essencial conhecer as *Regions* e onde cada serviço está disponível.

---

## 💲 Modelo de Negócio AWS

1. **Pagamento por uso (OPEX)** – não é necessário grande investimento inicial.  
   - *Pricing flexível*: o cliente paga apenas pelo que consome.  
2. **Grande variedade de serviços** – IoT, Machine Learning, Big Data etc.  

---

## 🏗️ Modelos de AWS

1. **Privada** – maior custo, mais segurança e controle total.  
2. **Pública** – menor custo, alta escalabilidade, mas com riscos de privacidade.  
3. **Híbrida** – combinação dos dois modelos.  

---

## 💻 Modelos de Computação em Nuvem

1. **SaaS** – Software como serviço (ex.: Gmail, Netflix, Spotify).  
2. **PaaS** – Plataforma como serviço (ex.: deploy de aplicações).  
3. **IaaS** – Infraestrutura como serviço (ex.: servidores, rede, segurança).  

> 💡 **USE → CONSTRUA → MIGRE**

---

## 🌎 Regiões

Pontos a considerar ao escolher uma *Region*:  

1. **Compliance** – requisitos legais e regulatórios.  
2. **Latência** – distância dos clientes pode impactar desempenho.  
3. **Custo** – varia de região para região.  
4. **Serviços** – nem todos estão disponíveis em todas as regiões.  

---

## ⚙️ Serviços Gerenciados

- Alta escalabilidade.  
- Robustez.  
- Suporte a alta demanda.  

---

## 🔐 Práticas de Segurança

1. Criar conta **root** e manter segura (não usar no dia a dia).  
2. Não compartilhar credenciais.  
3. Monitorar e-mails com custos.  
4. Usar autenticação **MFA**.  
5. Segregar acessos entre usuários e grupos.  

> 💡 Formas de criar recursos na AWS: **Console Web**, **AWS SDK**, **CloudShell**.  

---

## 👤 Gerenciamento de Identidade (IAM)

- **IAM** – Define usuários, grupos, permissões e políticas de acesso.  
- **Root** – Conta com super privilégios (usar apenas quando necessário).  

---

## 🔑 Formas de Acesso

1. **AWS CLI** – interface de linha de comando.  
2. **CloudShell** – terminal interativo baseado em Python.  
3. **Console AWS** – interface gráfica via navegador.  

---

## 🛠️ Hands-on: Automação com Usuários e Grupos

Atividade feita com **Git Bash**, utilizando o **AWS CLI** para:  
-  Ler o arquivo [usuarios.csv](./usuarios_atividade.csv).  
- Importar usuários para grupos.  
- Configurar permissões de acesso.  

---

## 💻 Instâncias EC2

- **EC2 (Elastic Compute Cloud)** – Máquinas virtuais da AWS.  
- Composição: CPU, memória, disco, rede e sistema operacional.  

> 💡 É possível ter uma única VM isolada ou múltiplas VMs compartilhando recursos.  
> 💡 Escolher a instância correta é essencial para otimizar custos e atender sua aplicação.  

**Famílias de instâncias** – identificadas por letras (tipo) + números (tamanho).  

![Instâncias](./images/ec2-families.png)

---

## 📈 Otimização de Recursos

1. **Escala vertical** – aumentar/reduzir recursos da instância.  
2. **Escala horizontal** – adicionar novas instâncias ou discos.  
3. **On Demand** – paga apenas quando utiliza.  
4. **Reservadas** – desconto por contrato anual.  
5. **Spot** – mais baratas, mas podem ser encerradas a qualquer momento.  

---

## ☁️ Armazenamento na Nuvem

### 🔹 Amazon EBS
- Armazenamento em blocos.  
- Anexado a instâncias EC2.  
- Expansão rápida e replicação entre *Regions*.  

### 🔹 Amazon S3
- Armazenamento de objetos.  
- Alta durabilidade (99,999999999%).  
- Classes de storage para otimizar custos.  
- Pode acionar funções Lambda em eventos.  

Exemplo de uso em hospital:  
- Exames até 90 dias → armazenados no S3.  
- Após 90 dias → migrados para **Glacier**.  

![S3](./images/s3-architecture.png)

---

## 📀 Gerenciamento de Instâncias EC2 - AMI

- **AMI (Amazon Machine Image)** – permite criar cópias e réplicas de instâncias EC2.  
- AMIs podem ser **públicas** ou **privadas**.  
- Facilita replicação entre ambientes (dev, teste, produção).  

---

## 📸 Snapshots EBS

- Backups pontuais de volumes EBS.  
- Armazenados no **S3**.  
- Podem ser automáticos (políticas de backup).  
- Custos variam por região.  

> 💡 Diferença:  
> - **AMI** → backup completo de uma instância.  
> - **Snapshot** → cópia pontual de um volume.  

---

### 🖼️ Diagramas

- Arquitetura desenhada durante o treinamento:  
  ![Arquitetura EBS](./images/arquitetura-aws-ebs-rds.png)

  ![Arquitetura S3](./images/arquitetura-aws-s3.png)