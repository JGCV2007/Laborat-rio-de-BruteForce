# Ambiente de Laboratório

## Topologia

```
┌─────────────────┐        Bridge (Hyper-V)        ┌──────────────────────┐
│   Kali Linux     │  <------- 172.18.64.0/20 ----> │   Metasploitable2     │
│ 172.18.72.170    │                                │   172.18.71.128       │
│   (Atacante)     │                                │ FTP / SMB / DVWA(80)  │
└─────────────────┘                                └──────────────────────┘
```

## Máquinas virtuais

| Item | Kali Linux | Metasploitable2 |
|---|---|---|
| Função | Máquina atacante | Alvo vulnerável |
| IP | `172.18.72.170` | `172.18.71.128` |
| Hipervisor | Hyper-V | Hyper-V |
| Adaptador de rede | Virtual Ethernet Adapter — modo **Bridge** | Virtual Ethernet Adapter — modo **Bridge** |

## Decisão de rede: Bridge em vez de Host-Only

O roteiro original do desafio sugeria **VirtualBox com rede interna (host-only)** para isolar completamente o tráfego do laboratório. Neste projeto, o ambiente foi montado em **Hyper-V com adaptador em modo Bridge**, o que tem uma diferença prática importante:

- **Host-only (isolado)**: as VMs só se enxergam entre si e com o host; nenhum outro dispositivo da rede local tem acesso aos serviços vulneráveis.
- **Bridge (usado aqui)**: as VMs recebem IP da mesma rede física/local (via DHCP do roteador), ficando, em tese, acessíveis a qualquer outro dispositivo dessa rede.

Para fins de **laboratório educacional em rede doméstica controlada**, o risco é baixo, mas essa diferença é relevante de registrar: em qualquer ambiente real fora de um lab, expor serviços intencionalmente vulneráveis (vsftpd antigo, Samba antigo, DVWA) em modo bridge seria uma prática a evitar — o ideal é sempre isolar esse tipo de ambiente de testes em rede host-only ou em uma VLAN dedicada.

## Verificação de conectividade

Durante a configuração, o primeiro IP anotado para o Metasploitable2 (`192.168.249.41`, provavelmente de uma configuração de rede anterior) não respondeu a ping:

```
$ ping -c 3 192.168.249.41
3 packets transmitted, 0 received, 100% packet loss
```

Após confirmar o IP atual da VM (`172.18.71.128`, mesma faixa do Kali), a conectividade foi validada:

```
$ ping -c 5 172.18.71.128
5 packets transmitted, 5 received, 0% packet loss
rtt min/avg/max/mdev = 1.038/1.525/2.138/0.406 ms
```

**Lição aprendida**: ao reconfigurar o modo de rede de uma VM (de host-only/NAT para bridge, por exemplo), sempre reconfirme o IP atual antes de seguir com os testes — o IP antigo deixa de ser válido.

## Reconhecimento de serviços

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

Serviços identificados e utilizados nos testes seguintes:
- **FTP** (vsftpd 2.3.4) → [`ftp.md`](ftp.md)
- **HTTP/DVWA** (Apache 2.2.8) → [`dvwa.md`](dvwa.md)
- **SMB** (Samba 3.X-4.X) → [`smb.md`](smb.md)
