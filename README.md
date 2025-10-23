# 🌐 Criando Máquinas Virtuais na Azure

![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)

Este repositório documenta a realização do desafio **"Criando Máquinas Virtuais na Azure"**, proposto pela **Digital Innovation One (DIO)**. O objetivo é consolidar os conhecimentos sobre infraestrutura em nuvem, com foco na criação e configuração de uma máquina virtual (VM) Windows no Microsoft Azure.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este desafio, foram alcançados os seguintes objetivos:

- Aplicar os conceitos aprendidos em um ambiente prático da Azure.
- Documentar processos técnicos de forma clara, estruturada e profissional.
- Utilizar o **GitHub** como ferramenta para compartilhamento de documentação técnica.
- Compreender os benefícios da computação em nuvem e os componentes de uma VM na Azure.

---

## 📚 Conteúdo Abordado

- Benefícios da nuvem (IaaS, escalabilidade, custo sob demanda).
- Criação de máquina virtual Windows via **Portal do Azure**.
- Configuração de:
  - Grupo de recursos
  - Rede virtual (VNet) e sub-rede
  - Grupo de segurança de rede (NSG)
  - Endereço IP público
- Conexão remota via **RDP (Remote Desktop Protocol)**.

---

## 🖥️ Passo a Passo: Criação da VM via Portal do Azure

1. **Acesse o [Portal do Azure](https://portal.azure.com)** com sua conta Microsoft.
2. Clique em **"Criar um recurso"** > **"Máquina virtual"**.
3. Na aba **"Básico"**:
   - **Grupo de recursos**: `rg-desafio-dio-vm` (crie um novo)
   - **Nome da VM**: `vm-desafio-dio`
   - **Região**: `Brazil South`
   - **Imagem**: `Windows Server 2022 Datacenter`
   - **Tamanho**: `Standard_B2s` (compatível com conta gratuita)
   - **Credenciais de administrador**: defina um nome de usuário e senha forte.
4. Na aba **"Rede**:
   - Permita a porta **3389 (RDP)**.
   - Aceite as configurações padrão de rede virtual e NSG.
5. Clique em **"Revisar + criar"** e, em seguida, **"Criar"**.
6. Após a implantação, acesse a VM:
   - Clique em **"Conectar"** > **"RDP"** > **"Baixar arquivo RDP"**.
   - Abra o arquivo e faça login com as credenciais definidas.

---

## 📎 Recursos Utilizados

- [Início Rápido: Criar uma VM Windows no Azure (Microsoft Learn)](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
- [Guia de Markdown do GitHub](https://docs.github.com/pt/get-started/writing-on-github)

---

## ✅ Conclusão

Este desafio proporcionou uma imersão prática nos fundamentos da computação em nuvem com Azure, reforçando conceitos como IaaS, segurança de rede e automação. A documentação clara e o uso do GitHub como portfólio técnico são habilidades essenciais para qualquer profissional de tecnologia.
