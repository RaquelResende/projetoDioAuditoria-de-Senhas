# Laboratório de Auditoria de Senhas com Kali Linux e Medusa


## 1. Objetivo

Construir um laboratório isolado para compreender como senhas fracas e ausência de controles de autenticação podem expor serviços. O estudo aborda FTP, autenticação web (DVWA) e SMB, utilizando Kali Linux, Nmap e Medusa.

**Escopo autorizado:** todos os testes descritos neste repositório devem ser executados exclusivamente nas máquinas virtuais próprias, configuradas em uma rede Host-only. Não utilize os comandos contra sistemas, contas, endereços ou serviços de terceiros.

## 2. Topologia do laboratório

| Máquina | Função | Uso |
|---|---|---|
| Kali Linux | Estação de auditoria | Nmap, Medusa e navegador |
| Metasploitable 2 | Alvo vulnerável intencional | FTP e SMB, conforme serviços disponíveis |
| DVWA | Aplicação web vulnerável | Exercícios de autenticação web |

A DVWA pode ser instalada na própria VM Metasploitable, em outra VM local ou em contêiner isolado. Não exponha o laboratório à internet.

### Rede

Configure as placas de rede das VMs como **Host-only** no VirtualBox. Não use modo Bridge. Se precisar baixar atualizações, faça isso separadamente e desligue a interface adicional antes dos testes.

Registre os endereços IP atribuídos:

- Kali: `PREENCHER_IP_KALI`
- Metasploitable: `PREENCHER_IP_ALVO`
- DVWA: `http://PREENCHER_IP_DVWA/DVWA` (ajuste o caminho conforme a instalação)

## 3. Ferramentas

- **VirtualBox:** virtualização das máquinas.
- **Kali Linux:** distribuição utilizada como estação de auditoria.
- **Metasploitable 2:** sistema deliberadamente vulnerável para treinamento.
- **Nmap:** descoberta de hosts e identificação de serviços.
- **Medusa:** ferramenta de auditoria de autenticação que testa credenciais em serviços compatíveis.
- **DVWA:** aplicação web deliberadamente vulnerável para aprendizado.

## 4. Preparação e reconhecimento

No Kali, confirme a disponibilidade das ferramentas:

```bash
nmap --version
medusa -h
ip -br address
```

Descubra o endereço do alvo no console da VM Metasploitable ou consulte a tabela DHCP do VirtualBox. Em seguida, verifique somente o host do laboratório:

```bash
ping -c 4 PREENCHER_IP_ALVO
nmap -sV -oN evidencias/reconhecimento-servicos.txt PREENCHER_IP_ALVO
```

Anote quais portas realmente aparecem abertas. Não presuma que FTP ou SMB estejam ativos: confirme o resultado do Nmap.

## 5. Wordlist didática

O arquivo `wordlists/usuarios-lab.txt` e `wordlists/senhas-lab.txt` contém valores fictícios e poucos itens, apenas para demonstrar a estrutura de uma lista. Em laboratório, crie contas de teste próprias e não use senhas reais.

## 6. Testes controlados

### 6.1 FTP — auditoria de senha

1. Confirme no resultado do Nmap que a porta FTP está aberta.
2. Crie uma conta de laboratório com senha fraca e outra com senha forte, se o ambiente permitir.
3. Execute o teste somente contra o IP privado da VM vulnerável e com as listas pequenas deste repositório.
4. Registre se houve autenticação bem-sucedida, sem publicar credenciais válidas no README.

Exemplo de formato para a execução (substitua os marcadores pelo IP e usuário de teste criados por você):

```bash
medusa -h PREENCHER_IP_ALVO -u USUARIO_DE_TESTE -P wordlists/senhas-lab.txt -M ftp
```

Consulte `medusa -M ftp -q` ou `medusa -d` para verificar opções e módulos disponíveis na versão instalada. O comando acima é um exemplo de auditoria exclusivamente local; não amplie a lista nem execute contra hosts externos.

### 6.2 DVWA — formulário web

1. Abra a DVWA pelo navegador do Kali usando o endereço privado configurado.
2. Entre com a conta de laboratório definida na instalação.
3. Ajuste o nível de segurança pelo painel da DVWA conforme a atividade didática.
4. Observe o comportamento do formulário e as respostas para credenciais incorretas.
5. Para a automação, use apenas uma conta descartável criada no DVWA, uma lista mínima e o mecanismo de teste indicado na aula/documentação da versão instalada. Registre os parâmetros do formulário (método, rota, nomes dos campos e token CSRF, se houver) antes de configurar qualquer ferramenta.

A integração HTTP varia conforme o formulário, o nível de segurança e a versão do DVWA. Por isso, não existe um comando Medusa universal que funcione para toda instalação. Não copie parâmetros de outro site. Se o formulário tiver proteção CSRF, sessões ou bloqueio de tentativas, documente como isso altera o teste.

### 6.3 SMB — password spraying

Password spraying significa testar uma senha de teste por vez contra uma pequena relação de contas autorizadas, em vez de testar muitas senhas para uma única conta. Isso ajuda a estudar o risco de senhas comuns e o valor de políticas de bloqueio e monitoramento.

1. Confirme no Nmap se SMB está disponível (por exemplo, portas 139/445).
2. Use apenas contas descartáveis criadas no laboratório.
3. Enumere somente usuários de teste do ambiente, quando permitido pela configuração.
4. Registre o método de enumeração, a senha de teste (não a senha em si) e o resultado.

Exemplo de teste de uma senha controlada contra um usuário específico:

```bash
medusa -h PREENCHER_IP_ALVO -u USUARIO_DE_TESTE -p SENHA_DE_TESTE -M smbnt
```

O nome do módulo e os parâmetros podem variar por versão. Confirme com `medusa -d` e a ajuda do módulo. Para um exercício de password spraying, repita de forma manual e limitada para cada conta de teste autorizada, respeitando intervalos e sem automatizar listas extensas.

## 7. Registro dos resultados

Preencha a tabela abaixo após executar os testes. Não invente resultados: se um serviço não estiver disponível, registre como “não executado” e explique o motivo.

| Cenário | Serviço disponível? | Teste realizado? | Resultado observado | Evidência |
|---|---|---|---|---|
| FTP | PREENCHER | PREENCHER | PREENCHER | `images/` |
| DVWA | PREENCHER | PREENCHER | PREENCHER | `images/` |
| SMB | PREENCHER | PREENCHER | PREENCHER | `images/` |

### Modelo de anotação

- Data:
- IP privado do alvo:
- Serviço/porta:
- Ferramenta e versão:
- Objetivo do teste:
- Resultado (sem expor senha):
- O que aprendi:
- Limitações/erros encontrados:

## 8. Recomendações de mitigação

- **Senhas:** exigir senhas longas e únicas; bloquear senhas comuns ou já comprometidas.
- **MFA:** habilitar autenticação multifator sempre que possível.
- **Limitação de tentativas:** aplicar rate limiting, atrasos progressivos e bloqueio temporário proporcional.
- **Monitoramento:** registrar falhas de autenticação, alertar sobre padrões distribuídos e revisar logs.
- **FTP:** evitar FTP simples, que não protege credenciais em trânsito; preferir SFTP ou FTPS conforme a necessidade.
- **SMB:** desabilitar SMBv1, restringir acesso por firewall, aplicar atualizações e limitar compartilhamentos/permissões.
- **Aplicações web:** usar proteção CSRF, gerenciamento seguro de sessão, validação no servidor e controles contra automação abusiva.
- **Privilégio mínimo:** não utilizar contas administrativas para testes rotineiros.
- **Segmentação:** manter serviços vulneráveis isolados e sem exposição pública.

## 9. Conclusão

O laboratório demonstra que a segurança da autenticação depende de mais do que uma senha: políticas de senha, MFA, limitação de tentativas, monitoramento, protocolos seguros e segmentação trabalham em conjunto. A auditoria controlada permite identificar fragilidades sem afetar sistemas de terceiros.

**Conclusão pessoal (complete após os testes):**  
`PREENCHER: o que funcionou, quais dificuldades surgiram e quais medidas considero prioritárias.`

## 10. Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa — documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Metasploitable 2 — Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA — projeto oficial](https://github.com/digininja/DVWA)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-and-formatting-on-github)

---
Projeto educacional desenvolvido para fins de estudo em ambiente local, isolado e autorizado.
