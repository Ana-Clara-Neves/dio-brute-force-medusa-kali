# 🛡️ Simulando um Ataque de Brute Force com Medusa e Kali Linux

> **Aviso Legal:** Todo o conteúdo e os comandos documentados neste repositório foram elaborados exclusivamente para fins educacionais em ambiente controlado de laboratório (máquinas virtuais isoladas). Nunca execute testes de invasão sem autorização prévia e explícita.

Este repositório apresenta a documentação prática do desafio da **DIO**, demonstrando como configurar um laboratório vulnerável e realizar simulações de ataques de força bruta (*brute force*) e *password spraying* utilizando o **Kali Linux** e a ferramenta **Medusa** contra o **Metasploitable 2** e o **DVWA**.

---

## 🎯 Objetivos do Laboratório

- Configurar um ambiente de rede isolado (*Host-Only*) no VirtualBox com **Kali Linux** e **Metasploitable 2**.
- Realizar reconhecimento de serviços ativos com **Nmap**.
- Executar ataque de força bruta no serviço **FTP**.
- Automatizar tentativas de login em formulário web (**DVWA**).
- Realizar enumeração de usuários e *password spraying* no serviço **SMB**.
- Documentar medidas de mitigação e boas práticas defensivas.

---

## 🖥️ Configuração do Ambiente

- **Hypervisor:** Oracle VM VirtualBox
- **Rede:** Adaptador exclusivo de anfitrião (*Host-Only*)
- **Máquina Atacante (Kali Linux):** `192.168.56.101` *(IP ilustrativo de rede Host-Only)*
- **Máquina Alvo (Metasploitable 2):** `192.168.56.102` *(IP ilustrativo de rede Host-Only)*

> **Nota:** Os endereços IP acima são exemplos ilustrativos de uma rede *Host-Only* no VirtualBox. Caso replique o laboratório, utilize `ip a` ou `hostname -I` no terminal das VMs para verificar seus IPs reais.

### Reconhecimento inicial com Nmap
```bash
nmap -sV -p 21,80,139,445 192.168.56.102
