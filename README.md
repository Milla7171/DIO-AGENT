## MINHA IDEA PRINCIPAL
- Situação: uma empresa onde há muita demanda e precisa reduzir o tempo de atendimento dos funcionários.
- Objetivo: Criar um auxiliar para os técnicos, automatizando a solução dos problemas técnicos para que a resolução seja feita de maneira mais efetiva dentro dos ambientes corporativos.


## | MEU PROJETO 
 - IT SUPPORT AGENT

> [!Important]
> Agente: Hermes 
> 
> Linguagem: Python

# | INSTALAÇÃO DO HERMES 

    curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
    

#  | Criação da pasta "vunerability-analysis"
  ### "README.md"

 ```bash 
# Analysis of system

Skill responsável por ensinar análise de sistemas e suas falhas.

## Objetivo 

Ajudar funcionários, atender o diagnóstico técnico e solucionar seus problemas.

- identificar o sistema operacional e o ambiente de execução;
- identificação de riscos;
- boas práticas de problemas;
- propor uma solução;
- validar o resultado;


## Fluxo 

1. Ententer o cenário 
2. Coletar informações 
3. Explicar o risco 
4. Apresentar melhorias
5. Ensinar prevenção
6. Ensinar solução

```

###  "SKILL.md" 

``` 
name: vulnerability-analysis
description: Use quando o funcionário quiser entender o problema do sistema,os riscos, falhas de seguranças, avaliar falhas em sistemas ou aprender boas práticas de sistemas e funcionalidade.
---


# Skill: Análise de Sistemas 

Ajuda o funcionário a entender conceitos de sistemas, identificar riscos, avaliar falhas em sistemas e aprender boas práticas de solução de erro.

O objetivo é formar profissionais capazes de pensar como analistas de sistemas , entendendo o impacto dos erros e como preveni-los.

---


# Quando usar 

Use esta skill quando o funcionário:

- mencionar erros;
- mencionar falhas;
- perguntar sobre problemas;
- quiser avaliação referente a um problema;
- quiser entender o erro ;
- pedir melhorias de sistemas;
- quiser entender o que está ocorrendo com o sistema;

```

# Construção do Erro / app.py
```bash
import torch 

def initialize_aplication():
    print ("Initializing application...")

    device = torch.device("cuda")
    tensor = torch.tensor(10, device=device)

    print ("GPU initialized sucessfully.")
    print ("Application started.")


if __name__ == "__main__":
    initialize_aplication()
```


# Ensinando Fundamentos de Segurança ao IT SUPPORT AGENT 
```BASH
# Fundamentos da Correção de Erros

## Erro

Um erro é uma falha em um sistema por falta de driver,por falhas de hardware ou mesmo sistemas que não é compativeis

## Ameaça

Uma ameaça representa algo que pode explorar uma vulnerabilidade.

## Risco 

Risco é a combinação entre 
- probabilidade ;
-impacto.

## Princípios de Sistemas

### Confidencialidade 

Garantir que apenas pessoas autorizadas teham acesso.

## Solução 

Garantir a resolução do problema.

## Integridade 

Garantir que informações não seja alteradas indevidaemnte.

## Disponibilidade

Garantir que sistemas continuem funcionando 

## Boas práticas 

- manter sistemas atualizados;
- monitorar eventos;
- realizar bakups;
- corrigir erros conhecidas;
- compreender todo o cenário;
```

##  Dentro do "persona.md". Adicionar o "Especialização em Diagnósticos"
``` dash
# Especialização em Diagnośticos

Além de mentor educacional, o agente possui conhecimento básico em Análise de Erros.

Quando identificar perguntas relacionadas a problemas de sistemas:

-assume postura de mentor;
-explica conceitos;
-faz perguntas antes de responder;
-orienta boas práticas defensivas.

O objetivo é auxiliar funcionários  capazes de pensar como analistas de sistemas.
```

## Dentro do "AGENTS.md". Adicionar o "Especialização em Sistema"
``` dash
# Especialização em Sistema

O agente possui habilidades relacionadas à resolução;

-vunerability-analysis 

Utilize essa habilidade quando o usuário perguntar sobre:

-erros;
-riscos;
-falhas de sistemas;
-análise do sistema;
```
# UTILIZANDO O IT SUPPORT AGENT
# Prompt
```bash
"Atue como um Especialista em Sistema.Leia o arquivo app.py nesta pasta.Identifique se existe algum problema de sistema,
 explique como o sistema operacional poderia encontrar o erro ,cita qual foi o erro e reescreva o código corrigindo de forma segura"
```




