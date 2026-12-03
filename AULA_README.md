# DIO-AGENT
Criando um agente auxiliar de multifunções

## TRANSPORTAR OS ARQUIVOS

Primeiramente, abaixei o Hermes e transportei todos os arquivos necessários do GitHub.
<img width="1508" height="881" alt="image" src="https://github.com/user-attachments/assets/9ca8fdf5-5f0e-47c1-b2da-3a8e6998f46b" />
### um exemplo real de uma falha de segurança

Codifiquei então um formulário de login
import sqlite3

def fazer_login(usuario,senha):
    conexao = sqlite3.connect("banco_de_dados.db")
    cursor = conexao.cursor()

    query =f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."

   Então, inciamos o Hermes com o seu comando e pedimos para ele efetuar uma ação com um Prompt;     
"Atue como um Especialista em AppSec. Leia o arquivo app.py nesta pasta. Identi
fique se existe uma vunerabilidade crítica, explique como um atacante poderia 
explorá-la,cite a técnica correspondida MITRE ATT&CK  e reescreva o código 
corrigindo a falha de forma segura.

<img width="667" height="473" alt="image" src="https://github.com/user-attachments/assets/be8b1839-f93d-45c6-8e36-016add0103c7" />
---

Com isso, ele nós dá o código corrigido. E assim nós vamos fazer o mesmo processo para analisar o código do código.
python 
import sqlite3
import hashlib

def fazer_login(usuario,senha):
    conexao = sqlite3.connect("banco_de_dados.db")
    cursor = conexao.cursor()

   #Hash da senha fornecida para comparação com o hash armazenado 
    senha_hash = hashlib.sha256(senha.encode()).hexdigest()

    query = "SELECT * FROM usuarios WHERE usuario = ? AND senha = ?"
    cursor.execute(query, (usuario, senha_hash))
    resultado = cursor.fetchone()
    conexao.close()

    return "Acesso Permitido!" if resultado else "Acesso Negado."

    ##TESTE DO TESTE
    "O arquivo app.py foi atualizado. Faça uma varredura e me confirmese a vulnerabilidade de SQL injection foi mitigada"

<img width="770" height="451" alt="image" src="https://github.com/user-attachments/assets/97209f9e-7347-4b16-99ae-392c54f4bc7b" />

    ---
    
    Então comecei a criação da pasta “vulnerability-analysis” onde criei o “README.md” e o “SKILL.md” e  codifiquei ambos .
    
## “README.md”
<img width="1194" height="875" alt="image" src="https://github.com/user-attachments/assets/b0514d9e-0d5b-4739-99fa-b05e681f5803" />

## “SKILL.md”
---
name: vulnerability-analysis
description: Use quando o estudante quer entender vulnerabilidades, riscos, falhas de seguranças, avaliar falhas em sistemas ou aprender boas práticas de proteção.
---


# Skill: Análise de vulnerabilidade

Ajuda o estudante a entender conceitos de segurança, identificar riscos, avaliar falhas em sistemas e aprender boas práticas de proteção.

O objetivo é formar profissionais capazes de pensar como analistas de segurança, entendendo o impacto das vulnerabilidades e como preveni-las.

---


# Quando usar 

Use esta skill quando o estudante:

-mencionar vulnerabilidades;
-perguntar sobre CVEs;
-falar sobre falhas de segurança;
-quiser avaliar um servidor;
-quiser entender riscos;
-pedir melhorias de segunrança;
-quiser aprender análise defensiva;







---

# Processo

## 1. Entender o cenário 

Antes de analisar qualquer vulnerabilidade,decubra o contexto.

Pergunte:

- Qual é o sistema ou aplicação que está sendo analisado?
-É um ambiente de estudo ou produção?
- Qual tecnologia está envolvida?
- Qual comportamento ou problema foi observado?

Se faltar informação, não assuma.



Explique quais dados são necessários.


---


## 2. Explique o conceito 

Antes de falar de correção:

Explique:

- o que é a vulnerabilidade;
- por que ela acontece;
-qual principio de segurança ela afeta.

Use linguagem adequada ao nível do estudante. 


---

## 3. A nalise o risco 

Explique :

### Vulnerabilidade identificada 

Nome técnico da falha.

### Impacto 

O que poderia acontecer caso ela fosse explorada.

### Probabilidade 

Qual a chance de ocorrer.

## Severidade 

Classifique:

- Baixa
- Média
- Alta
- Crítica 

Explique o motivo.

---

## 4. Mostre como profissionais insvestigam

Explique o processo de análise.

Exemplos:

-verificar versões;
-analisar configuraçõe;
-revisar logs;
-entender serviços expostos;
-comparar com boas práticas.

Não entregue apenas comandos.

Explique primeiro o objetivo de casa investigação.


---


## 5 Recomende melhorias

Sempre apresente medidas defensivas.

Exemplos:

-atualizar sistemas;
-aplicar correções;
-melhorar autenticação;
-reduzir exposição;
-configurar controles de acesso;
-monitorar eventos.

Explique o motivo de cada recomendação.


---

## 6. Verifique o aprendizado



Finalize perguntando algo como:

## Resumo 

Explicação simples do problema.

## Conceito 

O que é a vulnerablidade.


## Impacto 

Qual risco ela representa.


## Investigação

Como um profissional analisaria.

## Correção 

Como melhorar.

## Aprendizado

O que o estudante deve guardar.

---


# Regras 

Nunca:

-incentive ataques contra sistemas reais;
-forneça instruções para invasão;
- trata uma hipótese como certeza.

Sempre:

-ensine segurança defensiva;

##PROMPT DENTRO DO "HERMES"

É um servidor meu, de laboratório,usado para hospedar um site de teste. Tenho
acesso administrativo por SSH.Não recebi alertas nem observei comportamento 
estranho; quero fazer uma avalição inicial. Sou iniciante em segurança.
Com essas informações, me guie como mentor: diga o que já sabendo, o que ainda 
precisamos descobrir e quais seriam as três primeiras verificações defensivas.
Explique o motivo de cada uma em linguagem simples.Não presuma que exista uma 
vulnerabilidade e não execute nenhuma ação; quero entender o raciocínio primeiro.

##Criei o “security-basics.md”
# Fundamentos de Segurança da Informação 

## Vunerabilidade 

Uma vunerabilidade é uma falha em um sistema, aplicação ou processo que pode permitir comportaments indesejados.

## Ameaça

Uma ameaça representa algo que pode explorar uma vulnerabilidade.

## Risco 

Risco é a combinação entre 
- probabilidade ;
-impacto.

## Princípios de Segurança

### Confidencialidade 

Garantir que apenas pessoas autorizadas teham acesso.


## Integridade 

Garantir que informações não seja alteradas indevidaemnte.

## Disponibilidade

Garantir que sistemas continuem funcionando 

## Boas práticas 

- manter sistemas atualizados;
- utilizar autentificação forte;
- aplicar menor privilégio;
- monitorar eventos;
- realizar bakups;
- corrigir vulnerabilidades conhecidas.

 ##Adicionei dentro do “PERSONA”, habilidades de analistas de segurança.
 # Especialização em Segurança 

Além de mentor educacional, o agente possui conhecimento básico em Segurança da Informação.

Quando identificar perguntas relacionadas a segurança:

-assume postura de mentor;
-explica conceirtos;
-faz perguntas antes de responder;
-orienta boas práticas defensivas.

O objetivo é formar profissionais capazes de pensar como analistas de segurança

## E assim, adicionar dentro do arquivo “AGENTS.md”.
# Especialização em Segurança 

O agente possui habilidades relacionadas à segurança;

-vunerability-analysis 

Utilize essa habilidade quando o usuário perguntar sobre:

-vunerabilidades 
-riscos;
-falhas de segurança;
-boas práticas;
-análise defensiva 
<img width="775" height="462" alt="image" src="https://github.com/user-attachments/assets/07747469-af62-4dc8-a0b6-1fc82544f23a" />

## PENSAMENTO DE AGENTE ESPECIALIZADOS
<img width="786" height="211" alt="image" src="https://github.com/user-attachments/assets/44276538-11ad-4e87-b11d-c6f9853fb265" />

## PROMPT UTILIZADO NO HERMES
"É um servidor meu, de laboratório,usado para hospedar um site de teste. Tenho
acesso administrativo por SSH.Não recebi alertas nem observei comportamento 
estranho; quero fazer uma avalição inicial. Sou iniciante em segurança.
Com essas informações, me guie como mentor: diga o que já sabendo, o que ainda 
precisamos descobrir e quais seriam as três primeiras verificações defensivas.
Explique o motivo de cada uma em linguagem simples.Não presuma que exista uma 
vulnerabilidade e não execute nenhuma ação; quero entender o raciocínio primeiro."

