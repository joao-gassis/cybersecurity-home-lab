# Linha de Base do Laboratório

## Máquina virtual

- Nome: Ubuntu-Lab-Server
- Hostname: ubutulab
- Sistema: Ubuntu Server 26.04.1 LTS
- Memória: 4096 MB
- Processadores: 2
- Disco virtual: 25 GB
- Rede: NAT
- IP observado: 10.0.2.15

## Serviços

- SSH instalado e ativo
- Porta TCP 22 em escuta
- Firewall UFW ativo
- Entrada padrão: deny
- Saída padrão: allow
- SSH permitido

## Contas

- `jotta`: administrador do laboratório
- `analista`: usuário comum sem privilégios administrativos

## Objetivo

Criar uma base segura para estudos de Linux, redes, controles de acesso e cibersegurança em ambiente virtual isolado.
