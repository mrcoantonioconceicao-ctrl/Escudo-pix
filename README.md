# Escudo Pix — protótipo de conceito antifraude para Pix

Protótipo visual e simulador, em React + TypeScript, de como poderia funcionar um motor antifraude para transações Pix. O projeto nasceu como estudo de domínio: bloqueio cautelar, Mecanismo Especial de Devolução (MED), contas laranja, LGPD e as regras do Banco Central que cercam o tema.

> **Status honesto:** isto é uma maquete/simulador de conceito, não um sistema em produção. Não há backend Rust, Neo4j, GraphRAG ou integração real com Bacen/DICT/SPI neste repositório, e nenhum número de latência/SLA aqui foi medido em produção. Os dados do grafo e os scores exibidos são simulados (mock), para demonstrar a ideia e a interface.

## O que existe de verdade

- Interface em React 19 + TypeScript + Tailwind CSS, com visualização de pipeline de avaliação e de grafo de risco com dados simulados.
- Simulação das etapas de uma avaliação antifraude (sanitização/LGPD, análise de grafo, score de risco, regras regulatórias) para fins de demonstração.
- Análise assistida por IA via `@google/genai` (Gemini), usada no protótipo para gerar explicações sobre os cenários simulados.
- Estudo documentado do domínio: bloqueio cautelar por fundada suspeita, janela do MED, padrões de contas laranja e cuidados de LGPD.

## O que ainda não existe (roadmap, não funcionalidade)

- Motor de avaliação real (a ideia original era Rust/Tokio; hoje o código Rust aparece apenas como texto de exemplo na interface).
- Banco de grafos real (Neo4j/Cypher) e servidor MCP — hoje o grafo é um conjunto fixo de dados de demonstração.
- Integração com instituições financeiras, DICT/SPI ou qualquer sistema do Bacen.
- Autenticação, testes automatizados, CI e limites de custo/chamadas nos endpoints que chamam o Gemini — necessários antes de qualquer exposição pública.
- Medição real de latência: qualquer meta tipo "sub-8ms" é objetivo de estudo, não resultado comprovado.

## Como rodar localmente

Pré-requisitos: Node.js 20+ e npm.

```bash
git clone https://github.com/mrcoantonioconceicao-ctrl/Escudo-pix.git
cd Escudo-pix
npm install
npm run dev
```

A interface sobe em `http://localhost:3000`. Para a análise com Gemini, configure sua chave em um arquivo `.env` local (nunca versione a chave):

```env
GEMINI_API_KEY=sua_chave_aqui
```

## Tecnologias

React 19, TypeScript, Vite, Tailwind CSS, Lucide Icons, Motion, Express (dev), `@google/genai`.

## Por que este projeto existe

Sou desenvolvedor júnior/trainee em formação (ADS no SENAC a partir de fevereiro de 2027), construindo com IA como ferramenta no processo. Este repositório mostra meu estudo de um domínio real — fraude no Pix — e minha capacidade de transformar esse estudo em uma interface demonstrável. O que ele não mostra, ainda, é um motor antifraude funcionando; prefiro deixar isso claro a inflar o README.
