# Fundamentos de Cibersegurança

Este arquivo reúne conceitos essenciais de Segurança da Informação e Desenvolvimento Seguro (AppSec), servindo como base de conhecimento para análises de vulnerabilidades.

## 1. Vulnerabilidade, Ameaça e Risco

### Vulnerabilidade
É uma falha em um sistema, aplicação, processo ou configuração que pode comprometer sua segurança.

Exemplo: uma aplicação que monta consultas SQL concatenando diretamente dados fornecidos pelo usuário.

### Ameaça
É uma situação, ação ou agente capaz de explorar uma vulnerabilidade e causar danos.

### Risco
Representa a possibilidade de uma ameaça explorar uma vulnerabilidade e gerar consequências negativas.

A avaliação de risco deve considerar:
- O impacto potencial;
- A probabilidade de ocorrência;
- O contexto do ambiente;
- Os ativos envolvidos.

## 2. Tríade CIA — Confidencialidade, Integridade e Disponibilidade

### Confidencialidade
Garante que informações sejam acessadas somente por pessoas ou sistemas autorizados.

### Integridade
Garante que os dados permaneçam corretos e não sejam modificados indevidamente.

### Disponibilidade
Garante que sistemas e informações estejam acessíveis quando necessário.

Uma vulnerabilidade pode afetar um ou mais desses pilares.

## 3. Autenticação e Autorização

### Autenticação (AuthN)
Processo de verificar a identidade de um usuário.

### Autorização (AuthZ)
Processo de verificar quais recursos e ações um usuário pode acessar.

Uma aplicação deve verificar a autorização no servidor, mesmo quando o usuário já está autenticado.

## 4. SQL Injection

SQL Injection ocorre quando dados fornecidos pelo usuário são interpretados como parte de uma consulta SQL.

### Causa comum
A concatenação direta de entradas do usuário na construção de consultas SQL.

### Prevenção
- Utilizar consultas parametrizadas ou Prepared Statements;
- Evitar concatenar entradas diretamente em comandos SQL;
- Aplicar validação de dados;
- Utilizar contas de banco de dados com privilégios mínimos.

A validação de entradas é complementar e não substitui a parametrização das consultas.

## 5. Controle de Acesso

Falhas de controle de acesso permitem que usuários realizem ações ou acessem recursos que não deveriam.

### IDOR
Ocorre quando uma aplicação permite acessar um objeto utilizando um identificador sem verificar se o usuário tem autorização para acessá-lo.

### Prevenção
- Verificar permissões no servidor em cada requisição;
- Aplicar o princípio do menor privilégio;
- Negar acesso por padrão;
- Não confiar somente em identificadores difíceis de adivinhar.

## 6. Proteção de Credenciais e Dados

- Não armazenar senhas, tokens ou chaves de API diretamente no código.
- Utilizar variáveis de ambiente ou mecanismos apropriados de gerenciamento de segredos.
- Não publicar credenciais em repositórios.
- Armazenar senhas utilizando algoritmos de hashing próprios para senhas, como Argon2 ou bcrypt, com salt.
- Não registrar informações sensíveis em logs.

## 7. Segurança de Comunicação e Sessões

- Utilizar HTTPS com TLS para proteger dados em trânsito.
- Configurar cookies de sessão com atributos apropriados, como HttpOnly, Secure e SameSite.
- Validar sessões e permissões no servidor.
- Encerrar sessões de forma segura após logout.
- Evitar exposição de tokens e identificadores de sessão.

## 8. Cross-Site Scripting (XSS)

XSS ocorre quando conteúdo não confiável é interpretado como código executável pelo navegador.

### Prevenção
- Aplicar escape de saída adequado ao contexto;
- Evitar inserir conteúdo não confiável diretamente no HTML;
- Validar e tratar entradas;
- Utilizar políticas de segurança de conteúdo quando apropriado.

## 9. Configurações Seguras

Boas práticas incluem:

- Desabilitar serviços e funcionalidades desnecessárias;
- Manter dependências atualizadas;
- Evitar configurações padrão inseguras;
- Não expor informações internas em mensagens de erro;
- Restringir permissões de arquivos e serviços;
- Aplicar o princípio do menor privilégio.

## 10. Gestão de Erros e Logs

### Gestão de erros
Mensagens apresentadas ao usuário não devem revelar caminhos internos, consultas SQL, credenciais ou detalhes da infraestrutura.

### Logs
Devem registrar eventos relevantes para auditoria e investigação, sem armazenar dados sensíveis desnecessários.

## 11. Boas Práticas de Desenvolvimento Seguro

- Aplicar Security by Design desde o início do desenvolvimento;
- Validar entradas e tratar saídas corretamente;
- Utilizar bibliotecas confiáveis e atualizadas;
- Revisar código antes de colocá-lo em produção;
- Realizar testes de segurança em ambientes autorizados;
- Corrigir vulnerabilidades de acordo com sua severidade;
- Validar se as correções realmente mitigaram os problemas.

## 12. Referências

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- CWE: https://cwe.mitre.org/
- MITRE ATT&CK: https://attack.mitre.org/