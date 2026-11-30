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
