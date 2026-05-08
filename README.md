\# Automação de Web Servers na AWS com Terraform e Docker



\## Sobre o Projeto

Este projeto demonstra o deploy automatizado de uma frota de servidores web (Apache) na AWS utilizando Terraform. A solução foca em escalabilidade e padronização, utilizando lógica condicional para controlar o número de instâncias e scripts de inicialização (User Data) para configurar os servidores automaticamente no momento do provisionamento. Todo o processo é executado dentro de um contêiner Docker para garantir que o ambiente de deploy seja idêntico em qualquer máquina.



\## Diferenciais Técnicos

\* \*\*Infraestrutura Dinâmica:\*\* Uso de operadores ternários e variáveis booleanas para controlar a criação de recursos.

\* \*\*Bootstrapping Automatizado:\*\* Instalação e configuração automática do servidor Apache via Shell Script injetado pelo Terraform.

\* \*\*Ambiente Imutável:\*\* Dockerfile configurado com versões específicas do Terraform (1.6.4) e AWS CLI para evitar conflitos de versão.



\## Tecnologias Utilizadas

\* \*\*Terraform:\*\* Orquestração de infraestrutura.

\* \*\*Docker:\*\* Padronização do ambiente de execução.

\* \*\*AWS EC2:\*\* Instâncias de computação.

\* \*\*AWS Security Groups:\*\* Regras de firewall para tráfego HTTP.

\* \*\*Bash Script:\*\* Automação de pós-instalação nos servidores.



\## Estrutura do Repositório

\* `Dockerfile`: Configura o ambiente Ubuntu com as ferramentas necessárias.

\* `main.tf`: Define o Security Group (porta 80), a lógica de contagem de instâncias e o script de inicialização do servidor.

\* `.terraform.lock.hcl`: Garante a integridade dos provedores utilizados.



\## Como Executar



\### 1. Construir a Imagem do Ambiente

```bash

docker build -t terraform-webserver-env .

