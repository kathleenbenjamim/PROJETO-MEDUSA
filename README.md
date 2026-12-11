# PROJETO-MEDUSA
# Projeto Medusa — Auditoria de Segurança

## Sobre o projeto

Este projeto faz parte de um desafio prático da DIO, com foco no estudo de ataques de força bruta e auditoria de autenticação utilizando Kali Linux e Medusa.

O objetivo é compreender como funcionam as tentativas de autenticação em diferentes serviços, identificar possíveis vulnerabilidades e estudar medidas de proteção.

## Objetivos de aprendizagem

- Compreender ataques de força bruta.
- Utilizar Kali Linux e Medusa.
- Criar wordlists com usuários e senhas fictícios.
- Estudar testes de autenticação em FTP, HTTP e SMB.
- Identificar riscos relacionados a senhas fracas.
- Conhecer técnicas de mitigação.
- Documentar atividades práticas de cibersegurança.

## Ferramentas utilizadas

- Kali Linux
- Oracle VirtualBox
- Medusa
- GitHub

## Estrutura do projeto

```text
projeto-medusa/
│
├── README.md
│
├── wordlists/
│   ├── users.txt
│   └── pass.txt
│
├── images/
│   ├── kali-linux.png
│   ├── criacao-wordlists.png
│   ├── teste-web.png
│   ├── teste-ftp.png
│   └── teste-smb.png
│
└── documentacao/
    └── mitigacoes.md
```

## Atividades desenvolvidas

### 1. Preparação do ambiente

Configuração do Kali Linux em máquina virtual utilizando Oracle VirtualBox.

### 2. Criação de wordlists

Criação de arquivos fictícios para simulação de combinações de usuários e senhas.

- `users.txt`: lista de usuários.
- `pass.txt`: lista de senhas.

### 3. Testes de autenticação

Estudo da ferramenta Medusa e dos mecanismos de autenticação dos serviços:

- HTTP (Web)
- FTP
- SMB

Os resultados serão documentados conforme os testes forem realizados em ambiente controlado e autorizado.

### 4. Medidas de mitigação

Estudo de medidas para reduzir riscos de ataques de força bruta, como:

- Utilização de senhas fortes.
- Autenticação multifator.
- Limitação de tentativas de login.
- Monitoramento de acessos suspeitos.
- Bloqueio temporário de autenticação.

## Evidências

As capturas de tela das atividades serão organizadas na pasta `images/`.

## Conclusão

Este projeto tem como finalidade desenvolver conhecimentos práticos em segurança da informação, auditoria de autenticação, utilização de ferramentas Linux e documentação técnica.

Todos os testes serão realizados em ambientes próprios ou com autorização.

## Autora

Projeto desenvolvido como parte dos estudos em Segurança e Defesa Cibernética.
