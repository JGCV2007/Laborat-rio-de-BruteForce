# Lab de Força Bruta — Kali Linux + Medusa/Hydra vs. Metasploitable2 & DVWA

Projeto prático de simulação de ataques de força bruta em ambiente controlado, com documentação completa de metodologia, comandos, resultados e recomendações de mitigação.

> ⚠️ **Aviso legal/ético**: todos os testes aqui documentados foram executados em um laboratório pessoal, isolado, usando máquinas virtuais intencionalmente vulneráveis (Metasploitable2 e DVWA) criadas para fins educacionais. Nunca execute essas técnicas contra sistemas sem autorização explícita — isso é crime (Lei 12.737/2012 e 14.155/2021 no Brasil, e legislações equivalentes em outros países).

## 🎯 Objetivo

Exercitar na prática:
- Reconhecimento de serviços expostos (Nmap)
- Ataques de força bruta em FTP
- Automação de ataques em formulário web (DVWA)
- Password spraying com enumeração prévia de usuários em SMB
- Documentação técnica e recomendações de mitigação (blue team mindset)

## 🖥️ Ambiente de teste

| Máquina | IP | Papel |
|---|---|---|
| Kali Linux | `172.18.72.170` | Atacante |
| Metasploitable2 | `172.18.71.128` | Alvo vulnerável (FTP, SMB) + DVWA (HTTP) |

- **Hipervisor**: Hyper-V
- **Modo de rede**: Bridge (Hyper-V Virtual Ethernet Adapter) — ambas as VMs na mesma sub-rede `172.18.64.0/20`, compartilhada com a rede local
- **Nota de desenho**: o roteiro original do desafio sugeria VirtualBox com rede interna (host-only), o que isolaria completamente o tráfego do laboratório da rede física. Aqui optei por Hyper-V em modo Bridge; funcionalmente o laboratório funciona igual, mas em bridge os serviços vulneráveis ficam acessíveis a qualquer host na mesma rede local — em um cenário real (fora de um lab), isso seria um risco adicional a evitar.

Veja detalhes completos em [`docs/ambiente.md`](docs/ambiente.md).

## 🔎 Reconhecimento (Nmap)

```bash
nmap -sV -p 21,80,445,139 172.18.71.128
```

```
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 2.3.4
80/tcp  open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
Service Info: OS: Unix
```

> `vsftpd 2.3.4` é uma versão com uma vulnerabilidade de backdoor publicamente conhecida (CVE-2011-2523) — além do ataque de força bruta documentado aqui, essa versão específica também é vulnerável a exploração direta.

## 🧪 Testes realizados

| # | Alvo | Ferramenta | Resultado |
|---|---|---|---|
| 1 | FTP (porta 21) | Medusa | ✅ `msfadmin:msfadmin` |
| 2 | DVWA — login.php (nível Low) | Hydra | ✅ `admin:password` |
| 3 | SMB (porta 445) — enumeração + spray | enum4linux + Medusa | ✅ `msfadmin:msfadmin` (acesso admin) |

Detalhes completos de cada teste, incluindo wordlists, comandos e saída integral:
- [`docs/ftp.md`](docs/ftp.md)
- [`docs/dvwa.md`](docs/dvwa.md)
- [`docs/smb.md`](docs/smb.md)

## 🛡️ Mitigações

Resumo das recomendações — detalhes técnicos em [`docs/mitigacoes.md`](docs/mitigacoes.md):

- Políticas de bloqueio de conta após N tentativas (fail2ban, pam_tally2)
- Eliminar/trocar credenciais padrão e senhas fracas
- Autenticação multifator (MFA) onde aplicável
- Rate limiting e CAPTCHA em formulários web
- Atualização de versões vulneráveis (ex.: vsftpd 2.3.4)
- Segmentação de rede e desativação de serviços/shares desnecessários (ex.: SMBv1, shares anônimas)
- Monitoramento e alertas de tentativas de login repetidas (SIEM/logs)

## 📁 Estrutura do repositório

```
.
├── README.md
├── docs/
│   ├── ambiente.md
│   ├── ftp.md
│   ├── dvwa.md
│   ├── smb.md
│   └── mitigacoes.md
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── evidencias/
    └── (prints/logs, se houver)
```

## 🧰 Ferramentas utilizadas

- [Kali Linux](https://www.kali.org/)
- [Metasploitable2](https://sourceforge.net/projects/metasploitable/)
- [DVWA](https://github.com/digininja/DVWA)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [THC-Hydra](https://github.com/vanhauser-thc/thc-hydra)
- [enum4linux](https://github.com/CiscoCXSecurity/enum4linux)
- [Nmap](https://nmap.org/)
- [smbclient](https://www.samba.org/)

## ✍️ Autor

Projeto desenvolvido por **Jean**, estudante de Ciência da Computação, em trilha de estudos para cibersegurança.
