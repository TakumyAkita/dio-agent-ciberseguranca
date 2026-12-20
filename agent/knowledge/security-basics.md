# Fundamentos de Cibersegurança (Base de Conhecimento)

Este arquivo serve como referência técnica para análises de vulnerabilidades e revisões de código/infraestrutura.

## 1. Conceitos Essenciais

- **Vulnerabilidade:** Fraqueza, falha de implementação ou configuração incorreta em um sistema, código ou processo que pode ser explorada (ex.: consulta SQL montada por concatenação de strings).
- **Ameaça:** Agente, evento ou circunstância com potencial de explorar uma vulnerabilidade e causar dano (ex.: atacante malicioso, bot de varredura automática, erro humano).
- **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade multiplicada pelo impacto causado ao negócio ou sistema.

## 2. Tríade CIA

Toda análise deve identificar quais pilares são afetados:

- **Confidencialidade:** Garantia de que dados sejam acessados apenas por pessoas ou sistemas autorizados (ex.: vazamento de senhas ou tokens quebra a confidencialidade).
- **Integridade:** Garantia de que os dados e sistemas não sejam alterados de forma indevida ou não autorizada (ex.: um atacante modificar o saldo de uma conta ou adulterar um registro no banco).
- **Disponibilidade:** Garantia de que o serviço e os dados estejam acessíveis quando necessários (ex.: um ataque de negação de serviço derrubar o servidor).

## 3. Régua de Severidade (Impacto × Probabilidade)

| Severidade | Critério | Exemplo |
| :--- | :--- | :--- |
| **Crítica** | Exploração fácil/remota sem autenticação e alto impacto (ex.: acesso total, vazamento em massa). | SQL Injection em rota pública de login; chave privada exposta. |
| **Alta** | Impacto significativo, podendo exigir alguma pré-condição ou acesso parcial. | Execução de comando após login; SSH com senha fraca exposto à internet. |
| **Média** | Impacto moderado ou difícil exploração, geralmente exige combinação de fatores. | Ausência de cabeçalhos de segurança HTTP; mensagens de erro detalhadas demais. |
| **Baixa** | Impacto mínimo, mais relacionado a boas práticas e higiene de segurança. | Versão de servidor exposta no header sem falha conhecida associada. |

## 4. Boas Práticas Defensivas

- **Validação e sanitização de entrada:** Nunca confiar em dados vindos do usuário.
- **Consultas parametrizadas (Prepared Statements):** Obrigatórias para evitar injeção de SQL.
- **Menor privilégio:** Usuários, serviços e processos devem ter apenas as permissões mínimas necessárias.
- **Defesa em profundidade:** Não depender de uma única camada de proteção (ex.: usar firewall + chave SSH + fail2ban).
- **Logs e monitoramento:** Registrar eventos críticos (tentativas de login, erros de acesso) sem expor dados sensíveis nos logs.
- **Escopo ético:** Testes e comandos devem ser aplicados exclusivamente em códigos, ambientes e servidores próprios ou autorizados (laboratório).
