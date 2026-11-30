# cibersecurity-desafio-phishing
desafio apresentado na dio curso de cibersegurança
# 🎣 Simulação de Ataque de Phishing com SEToolkit no Kali Linux

## 🎯 Objetivo
Laboratório prático focado na simulação de um ataque de Engenharia Social (Phishing) utilizando o **Social-Engineer Toolkit (SEToolkit)** em ambiente controlado, com foco em conscientização de segurança e análise de vulnerabilidades humanas.

> ⚠️ **Aviso Legal:** Todas as ações foram executadas em laboratório virtual isolado (Oracle VirtualBox) exclusivamente para fins educacionais e de pesquisa em segurança da informação.

---

## 🛠️ Tecnologias e Ferramentas
* **Sistema Atacante:** Kali Linux
* **Ferramenta de Ataque:** SEToolkit (Social-Engineer Toolkit)
* **Vetor Utilizado:** Web Site Attack Vectors -> Credential Harvester (Site Cloner)
* **Ambiente de Testes:** Oracle VirtualBox

---

## 🚀 Passo a Passo da Execução

### 1. Inicialização e Seleção do Vetor
Acesso ao terminal como root e configuração do menu do SEToolkit para colheita de credenciais via clonagem de página.
![Menu SEToolkit](Img/01-kali-ip.png)

### 2. Configuração do IP e Alvo
Definição do endereço IP de escuta do Kali Linux e inserção da URL do serviço simulado.
![Configuração do IP](Img/02-set-menu.png)

### 3. Acesso da Vítima à Página Falsa
Visualização da página clonada no navegador da vítima. Observe que o layout é idêntico ao original, mas a barra de navegação denuncia o endereço IP em vez do domínio oficial.
![Página Clonada](Img/03-cloned-page.png.png)

### 4. Captura de Credenciais em Tempo Real
Ao submeter os dados no formulário, as credenciais são interceptadas em texto claro no terminal do atacante.
![Credenciais Capturadas](Img/04-captured-creds.png)

---

## 🛡️ Medidas de Prevenção e Mitigação

Para evitar que usuários e organizações caiam nesse tipo de golpe:
1. **Verificação de URL/Domínio:** Conferir sempre o endereço completo na barra do navegador antes de digitar senhas;
2. **Uso Obrigatório de MFA/2FA:** A autenticação em duas etapas impede que o criminoso acesse a conta mesmo tendo a senha em mãos;
3. **Treinamento e Conscientização:** Campanhas contínuas de *Security Awareness* para transformar colaboradores em "Firewalls Humanos".

---

## 🧩 Desafios Encontrados e Soluções (Troubleshooting)

Durante a montagem do laboratório no VirtualBox, alguns obstáculos de rede e ambiente foram resolvidos:

* **Isolamento de Rede entre as VMs (NAT vs. Host-Only):** Inicialmente, o Kali Linux estava em modo **NAT** (`10.0.2.15`) e o Windows 7 em **Host-Only** (`192.168.56.101`), impedindo a comunicação.
  * *Solução:* Adição de um segundo adaptador de rede no Kali em modo **Host-Only** (`192.168.56.102`), mantendo os dois na mesma sub-rede.
* **Interface Desconectada no Windows 7:** O comando `ipconfig` retornava *"mídia desconectada"*.
  * *Solução:* Ativação da opção **Conectar Adaptador de Rede** no menu de dispositivos do VirtualBox.
* **Falha no Site Cloner / Ambiente Offline:** A clonagem direta de sites externos (como o LinkedIn) falhou por bloqueios e ausência de rota externa.
  * *Solução:* Uso da opção **Web Templates** do SEToolkit (template Google), permitindo executar o laboratório 100% offline na rede interna.
* **Imagens não carregadas na página falsa:** No Internet Explorer do Windows 7, as imagens externas apareceram quebradas por falta de acesso à internet na rede *Host-Only*, mas o formulário de login funcionou normalmente para a captura das credenciais.

---

## 📝 Conclusão e Aprendizados
* **Facilidade de Execução vs. Impacto:** O laboratório demonstrou na prática como vetores de Engenharia Social (fase de *Exploitation* no framework **PTES**) exigem poucos recursos técnicos para simular páginas legítimas.
* **Importância da Camada Humana:** Mesmo com firewalls e antivírus ativos, a captura de credenciais em texto claro ocorreu porque o usuário confiou na interface visual sem validar a URL (`http://192.168.56.102`).
* **Defesa em Profundidade:** A combinação de **conscientização do usuário** + **autenticação multifator (MFA)** é essencial para mitigar esse tipo de ataque.

---

## 📚 Referência
* Desafio proposto no bootcamp de Cibersegurança da DIO — Repositório base: [cassiano-dio/cibersecurity-desafio-phishing](https://github.com/cassiano-dio/cibersecurity-desafio-phishing)
