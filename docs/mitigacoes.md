# Recomendações de Mitigação

Com base nas vulnerabilidades exploradas neste laboratório, seguem recomendações técnicas organizadas por vetor de ataque.

## 1. Credenciais fracas e padrão (comum aos 3 vetores)

A causa raiz dos três ataques bem-sucedidos foi a mesma: **senhas fracas, previsíveis ou padrão de fábrica** (`msfadmin:msfadmin`, `admin:password`).

- Eliminar credenciais padrão em qualquer sistema antes de colocá-lo em produção
- Impor política de senha forte (comprimento mínimo, complexidade, verificação contra listas de senhas vazadas conhecidas — ex. Have I Been Pwned API)
- Adotar gerenciadores de senha e, sempre que possível, autenticação sem senha (chaves SSH, certificados) ou multifator (MFA/2FA)

## 2. FTP (vsftpd)

- **Bloqueio de conta por tentativas falhas**: `pam_tally2` ou `fail2ban` monitorando `/var/log/vsftpd.log` e banindo IPs após N tentativas falhas em um intervalo de tempo
- **Atualizar a versão**: `vsftpd 2.3.4` é afetada pelo backdoor CVE-2011-2523 — atualizar para versão corrigida é prioridade além da questão de senha
- **Preferir SFTP/FTPS** no lugar de FTP puro, que trafega credenciais em texto claro (sujeito também a sniffing de rede)
- Desativar login anônimo e contas de sistema não utilizadas para esse serviço

## 3. Formulário Web (DVWA / aplicações web em geral)

No nível Low testado, a ausência total de proteção (sem CSRF token, sem CAPTCHA, sem rate limiting) tornou o ataque trivial. Para uma aplicação real:

- **Rate limiting** por IP e por conta (ex.: máximo de 5 tentativas por minuto)
- **Bloqueio progressivo/temporário de conta** após tentativas falhas consecutivas
- **CAPTCHA** após algumas tentativas falhas, para dificultar automação
- **MFA** no login, eliminando o risco mesmo que a senha seja comprometida
- **Monitoramento e alertas** de padrões de tentativas de login anômalos (múltiplas tentativas em curto intervalo, de usuários diferentes a partir do mesmo IP — indicativo de password spraying)
- Mensagens de erro genéricas (não revelar se o usuário existe ou não, para dificultar enumeração de contas)

## 4. SMB (Samba)

- **Desativar SMBv1**, protocolo legado com múltiplas vulnerabilidades conhecidas (ex. EternalBlue) — usar apenas SMBv2/v3
- **Remover/restringir shares desnecessários ou anônimos** (como o `tmp` e `IPC$` expostos neste teste)
- **Política de bloqueio de conta** (`pam_tally2`, ou `smb.conf` com `lockout` configurado) após tentativas falhas
- **Segmentação de rede**: SMB não deveria estar exposto a redes não confiáveis; restringir por firewall a hosts/sub-redes específicas
- **Auditoria de enumeração**: enum4linux e ferramentas similares exploram configurações padrão do Samba que permitem enumeração anônima (null sessions) — restringir essas consultas (`restrict anonymous` equivalente no Samba)

## 5. Mitigação geral de rede (observação deste laboratório)

Embora isso não seja uma vulnerabilidade do alvo em si, vale reforçar a lição do próprio desenho do laboratório: **ambientes de teste com serviços intencionalmente vulneráveis nunca devem ser expostos em modo bridge/rede compartilhada**. O ideal é sempre isolar esse tipo de ambiente em rede host-only, VLAN dedicada ou segmento de rede sem rota para a rede de produção/doméstica.
