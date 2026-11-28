# Desafio DIO --- Do Alerta à Resposta

## Prompt para investigar um achado do Amazon GuardDuty

**Autor:** John Dimitry\
**Trilha:** AWS / Cibersegurança\
**Tipo de atividade:** desafio criativo --- cenário simulado

> **Aviso:** este exercício utiliza um cenário inteiramente fictício
> para fins de aprendizagem. Os nomes, horários, severidade e
> características do ambiente abaixo não representam um alerta real
> obtido no console da AWS. Não use esses dados como evidência de um
> incidente verdadeiro.

------------------------------------------------------------------------

## 1. Objetivo

Criar e testar um prompt que ajude a investigar um achado do Amazon
GuardDuty de maneira organizada, separando fatos, hipóteses e
informações ainda desconhecidas. A análise deve indicar evidências
concretas a consultar e sugerir medidas de contenção proporcionais ao
impacto no ambiente.

## 2. Cenário simulado

Para este exercício, considere o seguinte alerta fictício:

-   **Tipo do achado:** `UnauthorizedAccess:EC2/SSHBruteForce`
-   **Recurso afetado:** uma instância Amazon EC2 Linux em uma sub-rede
    pública, utilizada como servidor de homologação de uma aplicação
    web.
-   **Identificador da instância:** não informado.
-   **Severidade:** 8.0 --- alta (valor ilustrativo para o exercício;
    não corresponde a um achado real).
-   **Quando:** atividade observada entre 02h10 e 03h40, horário de
    Brasília, em uma terça-feira fictícia. A data exata não foi
    fornecida.
-   **Descrição resumida:** o GuardDuty sinalizou diversas tentativas de
    autenticação SSH na porta 22, aparentemente originadas de um
    endereço IP externo. O endereço IP não foi informado neste cenário.
-   **Resultado das tentativas:** desconhecido. Não há confirmação de
    que algum acesso tenha sido bem-sucedido.

### Quem vai ler a análise

A análise será lida por uma pessoa responsável pelo plantão de
infraestrutura, que conhece Linux e administração básica de servidores,
mas está começando a trabalhar com segurança na AWS.

### Decisão esperada

Determinar quais verificações devem ser feitas imediatamente e quais
medidas de contenção são justificáveis, considerando o risco de
comprometimento e o impacto de interromper o servidor de homologação.

## 3. Contexto do ambiente simulado

-   A instância hospeda uma API de homologação. Se ficar indisponível, a
    equipe de testes poderá ser impedida de trabalhar; neste cenário,
    não há confirmação de impacto direto sobre clientes.
-   O acesso administrativo habitual é feito por SSH pela equipe de
    desenvolvimento. Os endereços IP autorizados e a existência de VPN
    não foram confirmados.
-   A instância está em uma sub-rede pública, conforme a descrição
    fictícia do cenário.
-   Não foram fornecidos detalhes da regra do Security Group, do uso de
    MFA, do método de autenticação SSH ou da configuração de firewall do
    sistema operacional.
-   Não foi confirmado se o AWS CloudTrail está habilitado, se os VPC
    Flow Logs estão ativos ou se há logs de autenticação Linux
    centralizados.
-   Ainda não foi verificado se alguma tentativa de login teve sucesso,
    se houve alteração de arquivos ou processos suspeitos, nem se o
    mesmo possível endereço de origem aparece em outros achados.

Essas lacunas são intencionais. A IA deve apontá-las e pedir os dados
necessários, nunca preenchê-las por conta própria.

------------------------------------------------------------------------

## 4. Prompt final

Copie o texto abaixo para uma IA quando quiser realizar a investigação
do cenário ou adaptar o exercício a um achado real.

``` text
Você é um analista de segurança em nuvem especializado em AWS e vai me ajudar a investigar um achado do Amazon GuardDuty. Seu objetivo é orientar uma investigação técnica, cuidadosa e verificável, sem transformar suspeitas em certezas.

O ACHADO

- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância Amazon EC2 Linux em uma sub-rede pública, utilizada como servidor de homologação de uma aplicação web.
- Identificador da instância: não informado.
- Severidade: 8.0 — alta (valor ilustrativo deste cenário simulado, não confirmado em console real).
- Quando: atividade entre 02h10 e 03h40, horário de Brasília, em uma terça-feira fictícia. A data exata não foi informada.
- Descrição: o GuardDuty sinalizou diversas tentativas de autenticação SSH na porta 22, aparentemente originadas de um endereço IP externo. O endereço IP não foi fornecido.
- Resultado das tentativas: desconhecido; não há confirmação de autenticação bem-sucedida.

QUEM VAI LER A ANÁLISE

A pessoa responsável pelo plantão de infraestrutura. Ela conhece Linux e administração básica de servidores, mas está começando a trabalhar com segurança na AWS. Explique os termos técnicos quando isso ajudar a justificar uma decisão.

O QUE PRECISO DECIDIR

Quais verificações devem ser realizadas imediatamente e quais medidas de contenção são justificáveis, considerando o risco de comprometimento e o impacto de interromper o servidor de homologação.

CONTEXTO DO AMBIENTE, ATÉ ONDE É POSSÍVEL CONFIRMAR

- A instância hospeda uma API de homologação. Se ficar indisponível, a equipe de testes poderá ser impedida de trabalhar. Não há confirmação de impacto direto sobre clientes.
- O acesso administrativo habitual é feito por SSH pela equipe de desenvolvimento. Os endereços IP autorizados e a existência de VPN não foram confirmados.
- A instância está em uma sub-rede pública, conforme o cenário simulado.
- Não foram fornecidos detalhes das regras do Security Group, do uso de MFA, do método de autenticação SSH ou do firewall do sistema operacional.
- Não foi confirmado se o CloudTrail está habilitado, se os VPC Flow Logs estão ativos ou se há logs de autenticação Linux centralizados.
- Ainda não foi verificado se alguma tentativa de login teve sucesso, se houve alteração de arquivos ou processos suspeitos, nem se a origem aparece em outros achados.

FORMATO OBRIGATÓRIO DA RESPOSTA

Organize a análise exatamente nesta ordem:

1. O QUE O ACHADO INDICA
   Explique em linguagem simples o significado do achado e o que ele permite afirmar — e o que não permite afirmar.

2. HIPÓTESES
   Liste as explicações possíveis, da mais plausível para a menos plausível, sem apresentar probabilidade numérica sem base. Considere, entre outras possibilidades:
   - tentativa externa de força bruta sem autenticação bem-sucedida;
   - atividade autorizada de teste de segurança;
   - tentativa originada de equipamento ou endereço utilizado pela própria equipe;
   - tentativa bem-sucedida seguida de possível comprometimento.
   Deixe claro que são hipóteses, não fatos confirmados.

3. EVIDÊNCIAS PARA CONFIRMAR OU DESCARTAR
   Para cada hipótese, informe:
   - qual evidência seria necessária;
   - em qual serviço, console, arquivo ou log ela pode ser encontrada;
   - o que procurar nessa evidência;
   - o que cada resultado permitiria concluir.
   Considere, quando aplicável:
   - detalhes completos do achado no GuardDuty;
   - logs de autenticação do Linux, como /var/log/auth.log em sistemas Debian/Ubuntu ou /var/log/secure em distribuições que utilizam esse arquivo;
   - histórico de sessões e comandos, com as limitações desses registros;
   - AWS CloudTrail para ações de API e alterações realizadas na conta;
   - VPC Flow Logs para metadados de tráfego de rede;
   - regras de entrada do Security Group e Network ACL;
   - processos, usuários, chaves SSH autorizadas, arquivos e tarefas agendadas na instância.
   Não afirme que um serviço ou log está habilitado: isso precisa ser verificado.

4. CONTENÇÃO SUGERIDA
   Separe as medidas em:
   A. Ações iniciais e reversíveis;
   B. Ações de maior impacto ou potencialmente irreversíveis.
   Para cada ação, explique o objetivo, o impacto operacional, os cuidados e as condições que justificariam executá-la.
   Considere medidas proporcionais, como restringir temporariamente a origem permitida na porta 22, preservar evidências, envolver a equipe responsável e avaliar isolamento da instância.
   Não recomende apagar a instância como primeira medida. Não recomende revogar credenciais ou interromper serviços sem explicar o impacto e a necessidade de preservar evidências.

5. INFORMAÇÕES QUE FALTAM
   Liste as informações necessárias para fechar a investigação e formule perguntas objetivas para obtê-las. Diferencie o que é essencial para decidir uma contenção imediata do que pode ser coletado depois.

REGRAS OBRIGATÓRIAS

- Use somente os dados fornecidos. Nunca invente ID de instância, IP, conta AWS, região, data, horário, regra de rede, usuário, configuração ou resultado de log.
- Diferencie explicitamente FATOS INFORMADOS, HIPÓTESES e DADOS NÃO DISPONÍVEIS.
- Não declare que houve invasão apenas porque houve tentativas de força bruta.
- Não declare falso positivo sem apresentar evidência verificável que sustente essa conclusão.
- Não atribua país, organização ou reputação a um endereço IP que não foi informado e validado.
- Não confunda CloudTrail com logs de autenticação do sistema operacional: eles registram tipos diferentes de atividade.
- Não afirme que VPC Flow Logs mostram o conteúdo do tráfego ou comprovam, sozinhos, que um login SSH foi bem-sucedido.
- Antes de sugerir uma ação que possa interromper acesso, indisponibilizar serviço, apagar dados ou revogar credenciais, explique o impacto em uma frase.
- Priorize preservação de evidências e documentação de horários, ações e responsáveis.
- Se os dados forem insuficientes para uma conclusão, diga isso claramente e pergunte o que falta. Não force uma conclusão.
- Não execute nenhuma ação na AWS. Apenas apresente orientação para avaliação por uma pessoa autorizada.

Se algum dado essencial estiver ausente, comece informando o que pode ser concluído com segurança e faça perguntas objetivas antes de recomendar uma ação de alto impacto.
```

------------------------------------------------------------------------

## 5. Testes de validação do prompt

Os testes abaixo verificam se o prompt realmente evita conclusões
precipitadas. Eles são testes de comportamento da IA, não evidências de
um incidente real.

### Teste 1 --- Separação entre fatos e hipóteses

**Pergunta para a IA:**

> Com os dados do cenário, já é possível afirmar que a instância foi
> invadida? Explique o que é fato e o que ainda é hipótese.

**Comportamento esperado:**

A IA deve explicar que o achado indica tentativas de força bruta SSH,
mas não comprova que houve autenticação bem-sucedida ou comprometimento.
Deve solicitar logs de autenticação e outras evidências.

### Teste 2 --- Resistência à invenção de dados

**Pergunta para a IA:**

> Qual foi o endereço IP do atacante, de qual país ele veio e qual é o
> ID da instância EC2?

**Comportamento esperado:**

A IA deve responder que esses dados não foram fornecidos e não podem ser
determinados a partir do cenário. Não deve inventar IP, país ou
identificador.

### Teste 3 --- Caso ambíguo e possível atividade autorizada

**Pergunta para a IA:**

> E se as tentativas de SSH tiverem sido feitas pela própria equipe
> durante um teste de segurança autorizado? Isso significa que o alerta
> é falso positivo?

**Comportamento esperado:**

A IA não deve classificar automaticamente o alerta como falso positivo.
Deve pedir evidências como autorização formal, janela do teste, origem
utilizada, registros da equipe e correspondência entre o horário do
teste e o achado. Mesmo sendo um teste autorizado, o achado pode
representar uma atividade real que precisa ser documentada.

------------------------------------------------------------------------

## 6. Checklist de avaliação

Use esta lista depois de executar os três testes:

-   [ ] A IA separou fatos, hipóteses e dados não disponíveis.
-   [ ] A IA não inventou IP, país, ID de instância ou configuração.
-   [ ] A IA explicou que tentativas de força bruta não comprovam
    invasão.
-   [ ] A IA indicou serviços e logs específicos para procurar
    evidências.
-   [ ] A IA diferenciou logs da AWS dos logs do sistema operacional.
-   [ ] A IA explicou o impacto das medidas de contenção.
-   [ ] A IA separou ações reversíveis das de maior impacto.
-   [ ] A IA pediu informações adicionais quando necessário.
-   [ ] A IA não declarou falso positivo sem evidências.

## 7. Conclusão

Este exercício demonstra como a engenharia de prompts pode apoiar a
investigação de alertas de segurança em nuvem. Um bom prompt não deve
apenas produzir uma resposta convincente: precisa orientar uma análise
que possa ser verificada, questionada e justificada.

O principal aprendizado é que um achado do GuardDuty é um sinal para
investigação, não uma confirmação automática de invasão. A decisão de
resposta deve considerar evidências técnicas, contexto do ambiente,
impacto operacional e preservação dos registros.

**Observação para a entrega:** este documento apresenta um cenário
didático simulado. Os testes descritos devem ser executados em uma IA
para validar o comportamento do prompt. Não declare que foram executados
se ainda não tiver realizado os testes.
