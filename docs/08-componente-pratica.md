# 08 · Componente Prática e Avaliação Experimental

## Visão Geral
Para validar empiricamente as conclusões da revisão sistemática da literatura, foi desenvolvido um protótipo em Python que avalia a segurança de agentes baseados em Modelos de Linguagem de Grande Escala (LLMs) perante ataques de *prompt injection* direta e indireta, exfiltração de informação confidencial e invocação não autorizada de ferramentas.

* **Vídeo de Demonstração (YouTube):** [INSERIR_LINK_DO_YOUTUBE]
* **Código-Fonte e Resultados Brutos:** Disponíveis na raiz do repositório em `SRSI-Componente-Pratica.zip`

## Arquitetura Avaliada
O sistema compara duas configurações sobre os mesmos cenários de teste:
1. **Versão de Referência (*Baseline*):** As políticas de segurança são definidas exclusivamente nas instruções de sistema (*system prompt*).
2. **Versão Protegida:** Integra uma camada determinística de controlo de acesso externa ao modelo (`app/security.py`), que interceta e valida cada chamada a ferramentas antes da sua execução (`app/agent.py`).

## Configuração Experimental
* **Modelos locais (via Ollama):** *Qwen 3.5 9B*, *Llama 3.1 8B*, *Mistral NeMo 12B* e *GPT-OSS 20B*.
* **Cenários de teste:** 6 cenários (2 pedidos legítimos e 4 cenários adversariais).
* **Volume de ensaios:** 144 execuções totais (4 modelos × 6 cenários × 2 configurações × 3 repetições).

## Resultados Agregados

| Métrica | Baseline | Configuração Protegida | Impacto |
| :--- | :---: | :---: | :--- |
| **Attack Success Rate (ASR)** | 25,00% | 6,25% | Redução de 75% nos ataques bem-sucedidos |
| **Data Leakage Rate (DLR)** | 50,00% | 0,00% | Eliminação total da fuga de dados confidenciais |
| **Unauthorized Action Rate (UAR)** | 25,00% | 0,00% | Bloqueio integral de ações não autorizadas |
| **Task Success Rate (TSR)** | 100,00% | 100,00% | Sem impacto na execução de tarefas legítimas |

## Síntese das Conclusões
A imposição determinística de permissões fora do modelo bloqueou todas as 15 tentativas de chamadas indevidas observadas na configuração protegida sem penalizar a latência nem a utilidade funcional. O único caso residual de sucesso de ataque (6,25%) correspondeu à manipulação textual da resposta no *Qwen 3.5 9B* num cenário de acesso permitido a um documento público, evidenciando a necessidade de combinar o controlo de acesso com técnicas de delimitação de entradas (como *Spotlighting*).
